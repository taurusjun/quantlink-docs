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

## 2. 已完成（R1–R5，2026-12-08）

| ID | 问题 | 权威依据 | 落点与改法 |
|---|---|---|---|
| R1 | 对冲触发写成五条合取 | `PairwiseArbStrategy.cpp:741-795` | `010` §6.2 改为三段结构：流控门（1s）→ 事件 check（leg A 全成 / 任意成交 / leg B 撤单确认）→ 阈值或 10ms 二选一；阈值默认 0 |
| R2 | `hedgeRepeat` 重置与首单价错误 | `:407`、`:805/:824`、`:1024` | `010` §6.2：每周期末清零、发单前自增，首笔 `1*slop`；`HandleSquareON` 后首笔 2 档（记录为权威行为） |
| R3 | 缺"周期开始先撤未成交主动单" | `:228-241` | `010` §6.1 增加"周期顺序"三步：撤主动单 → 撤过期 quote → 逐档报价；`I12` 不变量 |
| R4 | 停止后无反向平仓回路 | `:476-511`、`:529-567` | `010` §7.1：`STOPPED` 后成交 → 修正账本/快照 → `|netQty|>0` 发反向单（固定 1 档 slop）；被拒则 `FAILED` |
| R5 | 报价触发源未定义 | `main.cpp:378-382`、`CommonClient.cpp:757-786` | `010` §6.1：任一腿 tick 触发报价周期；`spread`/EWMA/收盘检查只由 leg A tick 更新；`I11` 不变量 |

对应测试已补进 `010` §12（26–30）。

## 3. 待执行：平台能力（P1–P6）

| ID | 工作项 | 现状 | 验收 |
|---|---|---|---|
| P1 | SDK 跳过畸形行情帧并计数 | **已完成**：`MalformedFrameGuard` 只包住 decode，listener 异常仍向上抛；连续 100 帧升级为停止 SDK + `onError`；`malformedFrameCount()` 可读 | 190：SDK 全量 18 测试通过（1 skipped = live），新增 5 守卫用例 + 1 畸形帧用例 |
| P2 | 出站发送不阻塞 poll 线程 | **已完成**：`submit*` 改为单次尝试 + 背压入队（`OutboundQueue`/`OutboundDrainer`），排空在 poll 迭代内、单次批上限 8；`Sent` 语义不变，新增 `Queued`；队列满返回 `NotSent` | 190：SDK 25 测试通过（含 7 个队列/排空用例） |
| P3 | ORS 发布 `SessionEvent` | 全仓只有 `sendSession` 定义，无调用者 | ORS 在 `READY`/断开时发布；或删除 READY gate 改为 register 成功即启动（二选一定） |
| P4 | 同日重启的订单归属 | **已完成**（对比权威后改方案）：SDK 增加 `ACCOUNT`/`CLIENT_ID` 两种过滤，默认 `ACCOUNT`（对齐权威 live 配置，旧单成交可见）；`(clientId, count)` 落盘支持续号；未知 orderId 进 orphan | 190：SDK 34 测试通过（新增 `ResponseFiltersTest`、`OrderIdStateStoreTest`） |
| P5 | `errorMessage` 来源 | **已完成**：SDK 内置 `ErrorCodes.describe()`（344 条 = 权威 ORS/RMS 64 + CTP 厂商 280）；wire 无文本字段，与权威一致 | 190：SDK 39 测试通过 |
| P6 | `daily_init` 往返验证 | `tbadmin_agent` 解析器是否接受完整 header 未验证 | 190/agent 环境双向 round-trip（`010` §14-1） |

## 4. 顺序

```text
R1..R5  已完成（2026-12-08，纯文档）
  ↓
P1/P2   改 SDK（阻塞能力；R 类行为的集成验证依赖稳定 poll 线程）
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

## 6. 第三轮评审后的修订（2026-12-08）

第二轮独立评审（`design-review-3`）指出 R1–R5 中 **R3 方向错误、R2/R4 描述夸大**，并新发现 11 处偏差。已核实并修订：

| ID | 问题 | 权威依据 | 落点 |
|---|---|---|---|
| R6 | 漏了稳态主路径：`SendOrder` 尾部**无条件** `Hedge()` | `:407-408` | `010` §6.2 改为四条路径，路径 1 = 周期末无条件对冲（不经流控/check/阈值/10ms） |
| R7 | "周期开头撤主动单"是**空操作**：`SendCancelOrder` 对 CROSS 直接 `return false` | `ExecutionStrategy.cpp:1767-1770` | `010` §6.1/§I12/测试 28 改为"撤单意图 + 实际无效 + 新系统不撤 IOC" |
| R8 | `NORMAL` 停止默认被误降级为"不补敞口" | `:1036-1049`、`:529-567` | `010` §7.1 改为 `CANCEL -> HEDGE-to-zero -> SNAPSHOT` |
| R9 | 流控门被当成真实 1 秒窗口 | `include/PairwiseArbStrategy.h:109`（`int` 截断）、`:628` | `010` §6.2 标明权威缺陷；新系统按 1s 语义实现并标注为修正 |
| R10 | 早退/check 混淆 | `:756-775` | `010` §6.2：leg A 全成是 check 之前的早退；check = 任意 TRADE_CONFIRM 或 leg B CANCEL_CONFIRM |
| R11 | 收盘 3 分钟路径写错（"准备对冲"） | `:982-1019` | `010` §6.3 改为"撤单 → 停报价留敞口 → 10 次后强制收尾 + 告警" |
| R12 | `pnl` 列口径错 | `ExtraStrategy.cpp:627-636`（空仓返回 0） | `010` §9.3 改为复刻 `GetRealPnl()` |
| R13 | `perYield` 被当成费率开关 | `:2003-2016`、`:2130-2133`（BondPrice/符号翻转） | `010` §5.5：`perYield=true` 启动失败，不在本设计范围 |
| R14 | `STOPPED` 反向单描述混入推断 | `:476-511`（按单笔 Quantity、不记账、不写快照） | `010` §7.1 拆分"权威口径"与"设计新增" |
| R15 | 启动即对冲无校验 | `:407-408` | `010` §9.2 增加 `BOOTSTRAPPING` 敞口校验 |
| R16 | 撤单判据状态集错 | `:258`、`:269` | `010` §6.1 改为 {NEW_CONFIRM, MODIFY_CONFIRM, MODIFY_REJECT} |

**S1–S5 已完成（2026-12-08 第二轮）**

| ID | 项 | 落点 |
|---|---|---|
| S1 | `CANCELREQ_PAUSE` 撤单退避 | `010` §6.6：`Order.cancelBackoffUntil`，同一单撤单被拒后窗口内不重发；§6.4 重发前必须检查 |
| S2 | 撤单拒绝按全成补记 | `010` §6.6：`fillOnCancelReject` 开关，`quantity==0` 时按**剩余量**补记（权威用订单总量，此处刻意修正以满足 I1） |
| S3 | RMS 限额拒绝折半 | `010` §6.7：6 个限额错误码 → `rmsQtyCap` 首次 `|netQty|`、再次折半、截断下单量，进入 `EXITING(RISK)` 并平仓 |
| S4 | `Resume` / `ReloadThresholds` | `010` §6.5：`STOPPED` 不再是终态；`Resume` 不重读 `daily_init`，把 meta `dirty` 置真；§9.5 增加 dirty 校验 |
| S5 | agent 格式约束 + 回灌 runbook | `010` §9.7（列数相等、尾随换行、`range(len(vec1))` 越界）；§14-1 要求两个解析器分别测；给出 `--resign` / `--restore-from-db` 两个手工入口 |

测试补到 40 条（33–36 覆盖 S1–S4）。S5 的 agent 侧验证仍需在 190/agent 环境做。

## 7. 第三轮评审后的修订（2026-12-08，S 系列）

第三轮评审专审 S1–S5，指出 20 处不精确与 3 处连带冲突。已修：

| ID | 问题 | 落点 |
|---|---|---|
| R17 | `cancelReqPause` 单位写成"秒"（实为毫秒） | `010` §6.6 |
| R18 | 退避写成权威行为（实为单槽位，本设计按单记录是偏离） | `010` §6.6 标注偏离 + 三条守卫 |
| R19 | 补记缺 `CancelRejected.quantity` 与确定性 `eventId` | `010` §8.1、§5.4 例外 |
| R20 | `rmsQtyCap` 写成"截断所有下单量"（实为仅 `FLAT`），且无 `0` 哨兵/复位说明 | `010` §6.7 |
| R21 | `RISK` 行把两条路径的差别写成"是否平仓" | `010` §7.1 |
| R22 | `FLAT` 的 `qty == |netQty|` 硬校验与 cap 截断冲突 | `010` §7.1 改为 `qty <= |netQty|` |
| R23 | `Resume` 未处理 `m_aggFlat`/`rmsQty`/`rejectCount`/退避槽位 | `010` §6.5 残量表 |
| R24 | `dirty` 无落盘/清除规则，`consumedFor` 无取值定义 | `010` §9.4/§9.5 |
| R25 | agent 解析器引用错位（`admin.py` 不存在、行号错） | `010` §9.7 三处解析器表、§14-1 |
| R26 | runbook 用 mtime 判新旧（回灌把 mtime 刷成现在，必然误判） | `010` §9.7 改为 hash 判据 + 空 `posdetail` 禁止 restore |
| R27 | "交易日"未定义（夜盘跨零点） | `010` §9.4 |

测试补到 40 条并按第三轮意见加强（33 三单交错、34 幂等、35 cap 范围、36 dirty 生命周期）。

## 8. 第四轮：全面评审后的修订（2026-12-08）

全面评审（`design-review-5`，逐节覆盖）给出 9 项阻断 + 40 项非阻断。已修：

| ID | 问题 | 落点 |
|---|---|---|
| B1 | 009/010 两套 `ExecutionEvent`（010 有 `quantity`、`Fill` 形状不同） | 010 §8.1 改为"以 009 为准、逐字段一致"；009 §9 补 `quantity`、`errorMessage` |
| B2 | 启动等 READY 但 ORS 不发布 `SessionEvent`；线程模型写成自建 poll | 009 §3.1/§12、骨架 §16：改为"注册成功即启动"+ 回调在 `ors-sdk-poll` 线程 |
| B3 | `pnl`/`px` 需要买卖双侧均价，`Position` 只有 `avgPrice` | 010 §5.5 增 `buyPrice/sellPrice/buyQty/sellQty/realizedAtFlat`；`DailySnapshot` 增四列；§9.3 公式按 `GetRealPnl` |
| B4 | §5.3 硬校验与 §7.1 冲突；`cancel(id)` 构造不出 `OrsCancelRequest` | §5.3 改为 `qty <= |netQty|`；009 §8 改 `cancel(OrderRef)` |
| B5 | `hedgeThreshold` 当裸数量 | §4.1/§6.2：`hedgeThresholdQty = hedgeThresholdLots * max(size,bidSize,askSize)` |
| B6 | `OrderRouter.release` 没有安全时机 | 骨架 §8.3 删除 release（当日不释放） |
| B7 | 把 RISK 平仓归因到 `CheckSquareoff`，但 PairArb 覆写 `MDCallBack` 后不可达 | §6.7/§7.1 改为"修正权威的不可达路径"，写明权威实际只置标志 |
| B8 | `HEDGING` 写成"只发 leg B"，与 §6.1 冲突 | §7 改为**标记型子状态**，仍继续报价 |
| B9 | 策略层校验 `validBids` 不可达（SDK 构造即抛） | §5.1 改为"结构校验归 SDK（P1），策略只做语义校验" |
| N1/N2/N3 | 空操作归因错、漏 `-1` 阈值门、测试 26 与早退冲突 | §6.1、测试 26 |
| N8/N9 | "`SetThresholds` 只在构造调用"错；`aggFlat` 影响说错 | §6.5 |
| N13/N14 | `LEG2_REJECT` 未标偏离；反向单价写成"对手腿" | §7.1 |
| N16 | `.prev` 无法用当天 hash 校验 | §9.5：`.prev` 仅人工取证 |
| N17/N40/N41/N42/N44/N45 | 迁移例外、I4 符号、`FLAT` 带腿、orphan 去重、`TimerEvent`、§14 证据口径 | 各节 |
| N18/N19 | SQL 键不全；`tbadmin` 行号与仓库名错 | §9.6/§9.7 |
| N20/N21/N22 | 测试 16/24/26 与正文冲突 | §12 |
| N23 | "崩溃恢复不在设计"与"检测并拒绝启动"矛盾 | §13 |
| N24 | `onStart(DailySnapshot, SessionState)` 与 009 不一致 | §4.2 |
| N28 | 工厂是否读文件未定义 | 骨架 §8.4：工厂只装配 |
| N29/N30/N31/N32 | 不存在的 `onPosition`、orphan 口径不一、线程模型 | 骨架 §15/§16、009 §3.1 |
| N35 | 未列出的 `ResponseType` 处置未定义 | §8.1：记录+告警+忽略，不 `FAILED` |
| N36 | `clientId*1e6+count` 溢出 uint32 | 骨架 §10：每 client 配额 967,296 |
| N37 | `reason` 不是 SDK 字段 | 009 §9/010 §8.1：`errorMessage` 由 `errorCode` 映射 |

**仍待办（下一轮）**

| ID | 项 | 为什么留着 |
|---|---|---|
| ~~D1~~ | ~~`quantAhead` 逐笔语义与 `updateType`~~ | **已结论**：公司 ORS 恒 `'O'`（`main.cpp:74-77` 设一次、`MdSpi` 不改）、新 ORS 恒 0；`m_lastTradedQuantity` 两套都恒 0。CTP 是快照源，只能差分推断。已落 `010` §6.1.2 |
| ~~D2~~ | ~~未实现 PnL 简化、峰值口径~~ | **已完成**：`010` §5.5 改为权威模型（未实现含平仓成本、费用分 `feeThisTrade`/`totalFee` 两层、已实现分本周期与跨周期）；§5.6 按 `UpdateNetPnl` 定峰值与回撤；测试 41–43 |
| D3 | `mark()`/`updateQueue()` 的前后条件（N25） | 等 D1 定了才有意义 |
| D4 | 费率来源（N26） | 依赖公司配置表字段名 |
| D5 | `FactOutbox`/`Clock`/`OrderView`/三个 Policy 的签名（G1/G3） | 实施计划里补，不影响行为定义 |
| D6 | fake venue 契约（N47） | 随 E2E 一起做 |
| D7 | agent 三处解析器实测（S5） | 需 190/agent 环境 |

## 9. 既有集成测试失败的根因（2026-12-08）

`fasttrade:access-sdk` 的 `registersAndDeliversSdkEventsToListener` 在 190 上一直是红的（stash 掉 P2 后同样失败，确认与 P2 无关）。用探针定位：

```text
sessions=1 responses=0 accounts=1 market=1 errors=1
error: malformed response frame dropped（onResponse）
```

根因：`ContractCodec.decodeResponse` 直接 `UUID.fromString(decoder.eventId())`。测试 stub 的 `sendResponse` 没设 `eventId`，编码后是空串 → `UUID.fromString("")` 抛异常。加 P1 之前这会**杀掉 poll 线程**；加 P1 之后变成**丢弃整帧回报**——两种都不可接受。

修复：

| 层 | 改动 |
|---|---|
| SDK | 空串 → `null`，不抛异常；非空但格式错仍然抛（真脏数据） |
| SDK 测试 | 新增 `emptyEventIdDecodesToNullInsteadOfFailing` |
| fasttrade 测试 | stub 的 `sendResponse` 设置 `eventId`，与真实 ORS 一致 |
| 设计 | `010` §5.4 明确 `eventId == null` 时成交必须 fail closed，不得兜底 |

190 结果：SDK 26 测试通过；`access-sdk` 7 测试通过（此前 1 红）。

## 10. P4 与权威的对比结论（2026-12-08）

| 维度 | 权威 | 我们（修订前） |
|---|---|---|
| orderId 构成 | `clientId * 1e6 + 进程内计数`（`connector.h:362-372`） | 相同 |
| clientId 来源 | 持久化 SHM ClientStore，每次注册自增（`shmmanager.h:512-516`） | ORS high-water 文件，每次注册自增 |
| 重启后旧单回报 | live 配置用 `TICKERS_ON_ONE_ACCOUNT_FILTER`（按账户），**能收到** | SDK 硬编码按 clientId 过滤，**收不到** |
| 启动对订单对账 | 公司 ORS 只查 instrument/position/account，**不查订单** | 相同（无查询接口） |
| 未知订单 | 策略 `m_ordMap` 查不到 → 静默 | 设计为 orphan + 告警 |

结论：权威没有解决这个问题，只是让旧单"可见但不管"；我们的过滤模式比它严格，反而把"可见"也丢了。修订后默认 `ACCOUNT`，与权威对齐；续号是权威没有、我们额外补的。

## 11. D2 与权威的对比（2026-12-08）

| 维度 | 权威 `CalculatePNL`（`ExecutionStrategy.cpp:2126-2145`） | 修订前 | 修订后 |
|---|---|---|---|
| 未实现 | `netQty * ((bid - buyPrice - bid*sellExchTx)*mult - sellExchContractTx)`（多头），即**含平仓成本** | `q*(mark-avg)*mult`，无成本项 | 照抄权威 |
| 本周期已实现 | `qty*(sellPrice-buyPrice)*mult` 加进未实现 | 混进 `realized` | 照抄 |
| 费用 | 两层：`m_transValue`（本笔，减在未实现）与 `m_transTotalValue`（累计，减在 net） | 单层 `fees` | 照抄 |
| 已实现归宿 | 只在净仓归零时结算进 `m_realisedPNL` | 每笔减仓即累加 | 照抄 |
| 峰值 | 策略级 `m_maxPNL` 由 `UpdateNetPnl` 在 `pairNet` 上更新 | 同方向，但顺序未写死 | 明确"先算后比" |
| 回撤 | `max - net`（正），阈值只告警 | 同 | 补"只告警"与腿级符号差异 |

结论：简化版在**陡峭盘口**和**部分平仓**两种情形下会高估 PnL；`max_pnl` 因而偏高，次日回撤基准失真。

## 12. 剩余项与权威的逐项对比（2026-12-08）

| 项 | 权威对应物 | 结论 | 处置 |
|---|---|---|---|
| **D3** `quantAhead` 逐笔细节 | 三段：初始化（`:1581` 下单时取档位可见量，**活**）、动态更新（`SetQuantAhead:700-766`，**CTP 上死**）、价格改善（`GetAskPrice_first:1180`，**活**，`useInvisibleBook` 默认关） | 不是全死：初始化与改善是活路径，只有滚动更新是死代码 | `010` §6.1.2 拆成"必做（静态种子 + 改善）/ 可选（滚动更新，默认关）" |
| **D4** `mark()`/`updateQueue()` | 重算 PnL 只有两个入口：成交（`ProcessTrade:2095`）与 **leg A tick**（`PairwiseArb::MDCallBack:863-864` 把同一更新喂给两腿 `ExtraStrategy:504-510`，且只在**该腿自身**最优价变化时）；leg B 自己的 tick **不触发** | 时序比『每腿每 tick』更稀疏：leg B 的 PnL 只在 leg A tick 或成交时刷新 | `010` §4.3 已写明触发源与这一易错点 |
| **D5** 费率配置来源 | `LoadTCost2` 读**硬编码** `/home/hft/tbdata/fee.csv`，按 `Tokens[1]==instrument` 匹配，列 `[2..5]`，缺失 `exit(1)`（`:2460-2495`，配置解析末尾调用）；另有 `LoadTCost`（`../data/ExchTransCharges`）**从未被调用** | 只有一份活实现，我之前把两份混着写 | `010` §5.5 已按 `LoadTCost2` 写死格式与列序，并标注另一份是死代码 |
| **D6** `FactOutbox`/`Clock`/`OrderView`/三个 Policy | `FactOutbox` **有对等物**：`tbadmin::memlog` 的 SHM 环（`ExecutionStrategy.cpp:145-170`，`mlog->enqueue(SlotData)`，按 `MemLogType` 分型，tbadmin 消费）；`Clock`≈`Watch::GetCurrentTime`；`OrderView`≈`OrderStats`；Policy 为内联代码 | 上次写『无对等物』是错的：memlog 就是 Fact 通道的前身，且同样**有损** | 见下表，按此修正 |
| **D7** fake venue 契约 | 权威用**进程内** `ExchSim`（`m_interactionMode==SIMULATION → m_exchSim->SendRequest`），同步、确定 | 我们是独立 SimVenue 走 Aeron，异步 | E2E 断言必须异步感知；单测优先用进程内 fake transport，不假装确定时延 |
| **P3** `SessionEvent` 生产者 | 权威**没有客户端会话门禁**：TradeBot 直接写 SHM，ORS 未就绪时用 `E_ORS_NOT_CONFIRMED`/`E_ORS_UNKNOWN_TRADING_SESSION` 拒单（`errorcodes.h:19-27`） | 我们的 READY gate 是新增；已改为"注册成功即启动" | P3 降级为**可选增强**（仅用于断开/降级检测），不是对齐权威的必要项 |
| **P6** agent 三处解析器 | 权威自己读 `LoadMatrix2`（`PairwiseArbStrategy.cpp:170-202`）：单空格切分，**按数据行的 TokenCount 遍历**，数据行短于 header 会漏键、长于 header 会越界读 `mx_header` | 三个消费者约束一致：单空格、列数相等、尾随换行 | 写入侧已按最严约束实现；三处 round-trip 仍需 190/agent 实测 |

### D6 的语义映射

| 我们的抽象 | 权威对应 | 说明 |
|---|---|---|
| `FactOutbox` | `tbadmin::memlog`（SHM 槽位环，`MemLogType::POSITION/...`，tbadmin 消费） | 权威本身就是**有损**旁路：SHM 环满即覆盖；我们的『队列满可丢』与之等价，另外多了显式计数 |
| `Clock` | `Watch::GetUniqueInstance()->GetCurrentTime()` | 同一时钟源（纳秒） |
| `OrderView` | `OrderStats`（`m_ordMap`/`m_totalOrderMap`） | 只读视图，权威可变，我们包级私有 |
| `QuotePolicy`/`HedgePolicy`/`RiskPolicy` | 策略内联代码（`SendOrder`/`ShouldHedge`/`Flat`） | 纯判断，不持有状态 |

**结论**：D3/D4/D5 已按权威落文档；D6 是自研分层、无对等物；D7 与权威的**同步 in-process 模拟**不同，测试策略要相应调整；P3 不再是必要项；P6 只剩环境实测。

## 13. 权威方法覆盖矩阵（2026-12-08）

新增 `权威/003-method-coverage.md`（原 `005-authority-method-coverage.md`），逐方法列出 `PairwiseArbStrategy`（39）与 `ExecutionStrategy`（48）的状态：

```text
PairArb : ported 31 / monitor 2 / dead 6
ExecutionStrategy : ported 11 / implicit 8 / monitor 5 / unreachable 5 / out-of-scope 15 / unexamined 4
```

用途：

1. 以后问"某行为对齐了吗"直接查表，不再靠抽样重读 4000 行；
2. `unreachable` 的 5 个方法写进实现评审（`CheckSquareoff`、基类 `MDCallBack`/`ORSCallBack`/`HandleSquareoff`、`SetQuantAhead`），防止实现者按基类语义补错；
3. `dead` 的 6 个方法明确不移植；
4. `unexamined` 的 4 个（`SetCheckCancelQuantity`/`Reset`/`GetInstrumentStats`/`GetTradeTime`）作为下一轮定向确认清单。

## 14. 覆盖矩阵补全后的两个新发现（2026-12-08）

补完 4 个 `unexamined`（`SetCheckCancelQuantity` / `Reset` / `GetInstrumentStats` / `GetTradeTime`）后：

| 方法 | 结论 | 处置 |
|---|---|---|
| `Reset` | 无调用（只对 Indicator 调用） | `dead`，不移植 |
| `GetTradeTime` | PairArb 用于 waiting-stop 的 `m_lastTradeTime`（`:547`） | `ported`（§6.2 时钟规则） |
| `GetInstrumentStats` | **未覆盖的行为**：`STAT_DURATION_SMALL>0` 时按成交量 EWMA 切 `*_HIGH` 报价档（`:544-585`）；默认 0 | `010` §4.1 加门禁：`>0` → 启动失败 |
| `SetCheckCancelQuantity` | **语义限制**：INE/FORTS/KRX/SFE/SGX 的撤单确认可带部分数量（`:1921-1930`） | `010` §13 声明白名单只有 SHFE/DCE/CZCE/CFFEX；其它交易所启动失败 |

两个都按"未覆盖即 fail closed"处理，避免配置一开就静默偏离。若要支持，分别需要：高量报价档（新设计）、部分撤单状态（改 `OrderState`，目前 `CANCELED` 是终态）。
