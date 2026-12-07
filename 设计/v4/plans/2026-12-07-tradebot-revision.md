# 2026-12-07 TradeBot 设计修订计划

- 状态：进行中
- 依据：2026-12-07 独立评审（基准 `company/tb_origin/tbsrc`，1450 行版本），7 项阻断
- 已定决策：交接（9）、`2day`（10）、开平语义（11）、费率（12）

## 1. 已完成（本轮）

| 决策 | 落点 | 内容 |
|---|---|---|
| 9 | `010` §9 重写 | 文件是下一轮输入；`persist` 必须成功；`daily_init.<sid>.meta`（`forTradingDay`/`seq`/`sha256`/`consumedFor`）；启动校验矩阵；DB 退为审计（`auditAsync` + `auditBehind` + `AUDIT_PENDING`）；tbadmin 回灌可检测 |
| 10 | `010` §9.3 | `2day != 0` fail closed；确认语义后再改"相加并归一化" |
| 11 | `010` §5.3、§7.1；`009` §7；骨架 §18 | `Offset` 仅审计意图；ORS 用自身持仓推导开平；`FLAT` = 净仓打到 0 + 前后校验；`RISK`/`END_OF_DAY` 默认不主动平仓/对冲；`LEG2_REJECT` 只平 leg A |
| 12 | `010` §4.1、§5.5 | `FeeSchedule` 拆为买/卖 × 比例/每手 + `perYield`；`pnl` 口径写死 |

## 2. 待修订：第一档（设计错误，必须先于实现）

| ID | 问题 | 权威依据 | 改法 |
|---|---|---|---|
| R1 | 对冲触发写成五条合取 | `PairwiseArbStrategy.cpp:777-792` | 事件触发后"`exposure >= hedgeThreshold`"**或**"`exposure != 0 && 距上次 >= minInterval`"二选一；`hedgeThreshold` 默认 0 |
| R2 | `hedgeRepeat` 重置与首单价错误 | `:407`（每周期清零）、`:805/:824`（前置自增）、`:1024`（`HandleSquareON` 置 1） | 每报价周期末清零、发单前自增；首单价格 `bid0 - 1*slop*tick` |
| R3 | 缺"周期开始先撤未成交主动单" | `:228-241` | 每个报价周期先撤两腿未成交的 `HEDGE`/`FLAT` 单，再撤 quote、报价 |
| R4 | 停止后无反向平仓回路 | `:476-567`（`ORSCallBackDeactive`、waiting-stop） | `STOPPED` 后收到成交：若 `|netQty| > 0` 发反向单；停止阶段固定 1 档 `slop`（不乘 repeat） |
| R5 | 报价触发源未定义 | `main.cpp:378-382`、`CommonClient.cpp:757,772,781`、`ExecutionStrategy.cpp:957` | 任一腿 tick 触发报价周期；`spread`/EWMA/收盘检查只由 leg A tick 更新——写成不变量 |

## 3. 待修订：第二档（平台能力，转工作项）

| ID | 工作项 | 现状 | 验收 |
|---|---|---|---|
| P1 | SDK 跳过畸形行情帧并计数 | `MarketDataEvent` 构造抛异常，`pollLoop` 的 `catch` 在循环外，线程直接退出 | 构造 `validBids > 20` 的帧：进程存活、计数 +1、策略收到 `onError`；190 测试 |
| P2 | 出站发送不阻塞 poll 线程 | `submitNewOrder` 同步、`synchronized`、超时上限 6s | 背压下发送线程与回调线程分离；`submit` 返回 `NotSent` 有明确预算；190 压测 |
| P3 | ORS 发布 `SessionEvent` | 全仓只有 `sendSession` 定义，无调用者 | ORS 在 `READY`/断开时发布；或删除 READY gate 改为 register 成功即启动（二选一定） |
| P4 | `orderId` 当日续号 | `OrderIdAllocator` 每次从 0 开始，SDK 按 `clientId` 过滤回报 | 同日重启不重复分配；或启动时换 `clientId` 并确认 ORS 无在途单；orphan 可撤 |
| P5 | `CancelRejected` 的 reason | `OrsResponseEvent` 只有 `errorCode` | 设计改为按 `errorCode` 映射文本，字段改名 `errorMessage` |
| P6 | `daily_init` 往返验证 | `tbadmin_agent` 解析器是否接受完整 header 未验证 | 190/agent 环境双向 round-trip（`010` §14-1） |

## 4. 顺序

```text
R1..R5  改 010（一天内可完成，纯文档）
  ↓
P1/P2   改 SDK（阻塞能力，建议先做，因为 R 类测试需要稳定 poll 线程）
  ↓
P3/P4   改 ORS/SDK（启动与 orderId 语义）
  ↓
P5/P6   收尾 + 190 测试
  ↓
按骨架 §16 实现 TradeBot
```

## 5. 未决

- `2day` 的真实语义（需 `tbadmin_agent`/原 owner 确认），确认后把 `010` §9.3 从 fail closed 升级为"相加并归一化"。
- `tbadmin_agent` 是否允许增加"回灌前比对 meta"的保护（公司代码，暂不改，用 `AUDIT_PENDING` + runbook 约束）。
- `FeeSchedule` 的 4 个费率来源（交易所/公司配置表字段名）需与 `quantlink-data` 或 ORS 配置对齐。
