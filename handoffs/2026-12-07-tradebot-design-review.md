# 2026-12-07 TradeBot 设计评审与修订

## 任务

用独立 agent 评审已定稿的 TradeBot 设计，强制两条：与权威实现相比的缺失/不一致/新增是否合适；与 ORS SDK 字段和架构是否对接一致。评审后按用户决策修订文档。

## 分支 / 提交

```text
quantlink-docs: main
quantlink-fasttrade: dev
```

## 文档

```text
Spec:
  设计/v4/010-pairarb-strategy-java-design.md        # 主修订对象
  设计/v4/009-tradebot-strategy-architecture.md
Plan:
  设计/v4/plans/2026-12-07-tradebot-revision.md
设计:
  quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md
```

## 写作用域

```text
quantlink-docs/设计/v4/010-pairarb-strategy-java-design.md   §5.3 §4.1 §5.5 §7.1 §8.2 §9 §12 §13 §14
quantlink-docs/设计/v4/009-tradebot-strategy-architecture.md §7 §15
quantlink-docs/设计/v4/README.md
quantlink-docs/设计/v4/plans/2026-12-07-tradebot-revision.md  # 新增
quantlink-docs/STATUS.md
quantlink-docs/DECISIONS.md
quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md  §14 §16 §18 §20
```

## 已完成

- 评审 agent（`design-review-2`）以 `company/tb_origin/tbsrc`（2026-04，1450 行）为唯一基准完成评审；我自己抽查 11 条结论，全部与源码一致。
- 评审结论：7 项阻断（对冲模型、停止后敞口、执行期阻塞、READY 无生产者、orderId 生命周期、`daily_init` 交接、畸形行情帧）。
- 用户决策 4 项并落到文档：
  1. 文件是下一轮输入，且必须是本次更新写出的文件 → `010` §9 重写：`persist` 只做文件 + sidecar meta，DB 退为 `auditAsync` 审计；启动按 `forTradingDay`/`sha256`/`consumedFor` 校验，不匹配 fail closed。
  2. `2day != 0` fail closed。
  3. `Offset` 仅审计意图、开平由公司 ORS 决定；`FLAT` = 净仓打到 0 + 前后校验；`RISK`/`END_OF_DAY` 默认不主动平仓/对冲。
  4. 费率改为 4 口径 + `perYield`，`pnl = realized - fees`。
- `009` §7/§15、骨架 §14/§16/§18/§20 同步；DECISIONS 新增一条记录这 4 项决策。
- R1–R5 已按权威修订 `010`：§6.1 增加"任一腿 tick 触发 / 周期三步（撤主动单→撤 quote→报价）"与不变量 I11/I12；§6.2 对冲改为"流控门 → 事件 check → 阈值或 10ms 二选一"，`hedgeRepeat` 改为周期末清零 + 前置自增；§7.1 `STOPPED` 后成交补反向平仓（1 档 slop）；§12 测试补到 34 条。
- 新增 revision plan：R1–R5（对冲模型与停止路径，纯文档）、P1–P6（SDK/ORS 平台能力）。

## 测试证据

```text
本轮仅文档改动，未改代码、未跑测试。
评审证据来自只读源码核对，抽查项：
  PairwiseArbStrategy.cpp:777-792 / :398-412 / :798-830 / :1018-1030 / :1090-1145 / :25-60
  OrsClient.java:232 / OrsConfig.java:24 / MarketDataEvent.java:38-43
  orsChina src/ORSServer.cpp:488-540
  tbadmin_agent admin.cpp:3396,1722 / py/hft_manager.py:138
```

## 第二轮评审（2026-12-08）

- `design-review-3` 复审 R1–R5：R1/R5 方向成立，R2 行号全对，**R3 错误**（"周期开头撤主动单"对 CROSS 是空操作）、R2/R4 夸大；新发现 11 处偏差。
- 已核实并修订 R6–R16：四条对冲路径（`SendOrder` 尾部无条件 `Hedge()` 是主路径）、IOC 不可撤、`NORMAL` 停止补敞口到 0、流控门 int 截断缺陷、收盘 3 分钟路径、`pnl` 复刻 `GetRealPnl`、`perYield` 排除、启动敞口校验、撤单状态集。
- S1–S5 也已补齐（2026-12-08）：§6.6 撤单退避（`cancelBackoffUntil`）+ 撤单拒绝按剩余量补记（`fillOnCancelReject`）；§6.7 RMS 限额 6 个错误码 → `rmsQtyCap` 折半并平仓；§6.5 `Resume`/`ReloadThresholds`，`STOPPED` 不再是终态，`Resume` 置 meta `dirty`；§9.7 回灌 runbook + 三个格式约束；测试补到 40 条。
- 第三轮评审（`design-review-4`，专审 S 系列）指出 20 处不精确 + 3 处连带冲突，已核实并修 R17–R27：退避单位毫秒、按单退避标为偏离、补记加 `quantity` 与确定性 `eventId`、cap 只截 `FLAT`、`RISK` 行重写、`FLAT` 软校验、`Resume` 残量表、`dirty` 生命周期、"交易日"定义、agent 三处解析器、runbook 改 hash 判据。
- 第四轮全面评审（`design-review-5`，逐节覆盖）给出 9 项阻断 + 40 项非阻断。已修 B1–B9（契约同步、双侧均价、阈值单位、HEDGE 标记化、线程模型、RISK 归因、`.prev` 语义、SDK 结构校验）与 22 项非阻断；剩余 D1–D7 见 revision plan §8。
- 仍未做：P1–P6 平台能力；S5 的 agent 侧解析验证（三处解析器分别测）；D1–D7。

## 未决问题

- `2day` 的真实语义未确认（需 `tbadmin_agent`/原 owner），确认后把 §9.3 从 fail closed 升级为"相加并归一化"。
- 4 个费率的配置来源未定（交易所/公司配置表字段名）。
- `tbadmin_agent` 能否增加"回灌前比对 meta"的保护尚未确认；当前用 `AUDIT_PENDING` + runbook 约束。
- P1–P6 尚未执行（R1–R5 已完成）。

## 下一步

1. ~~执行 R1–R5~~ 已完成（2026-12-08）。
2. 执行 P1/P2（SDK 跳过畸形帧、出站不阻塞），因为 R 类行为的集成验证需要稳定 poll 线程。
3. P3/P4（`SessionEvent` 生产者、`orderId` 续号）。
4. P5/P6 收尾 + 190 测试，然后按骨架 §16 实现。

## 阻塞

- 原因：P1/P2 是平台能力缺口，不改 SDK 则 R 类行为无法在集成环境验证。
- 解除条件：SDK 两项落地并在 190 通过测试。
- 需要谁：SDK/ORS 实现方 + 设计负责人。
