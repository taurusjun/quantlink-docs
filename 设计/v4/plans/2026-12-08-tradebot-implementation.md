# 2026-12-08 TradeBot 实施计划

- 状态：DRAFT，待批准
- 依据：`009`（策略架构）、`010`（PairArb 设计，测试 1–44）、`ref/005`（权威方法覆盖矩阵）
- 目标：在 `quantlink-fasttrade` 新建 `tradebot` 模块，交付"骨架 + PairArb 单策略"，两腿链路在 SimVenue 上跑通

## 1. 范围

```text
做：
  一个 TradeBotApp（组合根 + 事件循环 + 路由）
  Strategy SPI + StrategyFactory + StrategyRegistry
  PairArbStrategy（leg A 报价、leg B 对冲、停止、交接）
  ExecutionCommandGateway → 现有 access-sdk
  StateSnapshotStore / DailyInitProvider（文件 + meta + DB 审计）
  FactOutbox（结构化事实，接 quantlink-java-logging）

不做：
  MarketMaker / 第二个策略（只保证接口可加）
  INE 等"部分撤单"交易所（配置即 fail closed）
  STAT_DURATION_SMALL > 0 的高量报价档（配置即 fail closed）
  多账户、控制面 UI、崩溃恢复
```

## 2. 前置条件

| 项 | 状态 |
|---|---|
| SDK P1（畸形帧）P2（出站队列）P4（账户过滤 + 续号）P5（错误码表） | 已完成，190 验证 |
| 结构化日志（SDK + access） | 已完成 |
| `eventId` 契约与测试 | 已完成 |
| `tbadmin_agent` 三处解析器实测（P6） | **未完成**，M4 的前置 |
| 190 SimVenue 环境 | 已有 simvenue 0.2.5 |

## 3. 模块与包结构

```text
quantlink-fasttrade/
├─ access-sdk/                     现有，不改
└─ tradebot/                       新增
   ├─ build.gradle.kts
   └─ src/main/java/com/quantlink/fasttrade/tradebot/
      ├─ app/          TradeBotApp、BotConfig、ConfigRepository、StrategyRegistry、StrategyFactory
      ├─ routing/      MarketDataRouter、OrderRouter
      ├─ execution/    OrsExecutionCommandGateway、OrderRef、OrsResponseAdapter
      ├─ strategy/     Strategy、StrategyStartContext、StrategyHealth、TimerEvent、ControlEvent
      ├─ pairarb/      PairArbStrategy、PairArbConfig、ConfigLoader、InstrumentSpec、FeeSchedule
      │  ├─ leg/       Leg、LegLedger、Order、OrderBook、LegFillLedger、Position、PnlBook
      │  ├─ policy/    QuotePolicy、HedgePolicy、RiskPolicy、SpreadState
      │  └─ snapshot/  DailySnapshot、DailyInitProvider、StateSnapshotStore、SnapshotMeta、SnapshotResult
      ├─ facts/        FactOutbox、OrderEventSink
      └─ health/       BotHealth
```

依赖方向：`app → {routing, execution, strategy, facts}`；`pairarb → strategy`；`pairarb` 不依赖 `app`。

## 4. 类清单（按矩阵映射）

| 类 | 职责 | 权威方法（矩阵行） | 设计 |
|---|---|---|---|
| `TradeBotApp` | 组合根、事件分发、健康聚合、异常隔离 | — | 009 §3.1 |
| `MarketDataRouter` | `symbol → Strategy[]` | — | 009 §3.3 |
| `OrderRouter` | `clientOrderId → StrategyId`，当日不释放 | `m_orderIDStrategyMap` | 009 §3.4 |
| `OrsExecutionCommandGateway` | `submit/cancel`，分配 ID、注册路由、返回 `SendResult` | `SendNewOrder`/`Cancel` | 009 §8 |
| `OrsResponseAdapter` | `OrsResponseEvent → ExecutionEvent`（含 `errorMessage`） | `ORSCallBack` 分派 | 009 §9 |
| `PairArbStrategy` | 状态机、事件编排、停止收敛 | `SendOrder`/`ORSCallBack*`/`MDCallBack` | 010 §1–§3 |
| `LegLedger` | 单腿原子记账 | `ProcessTrade`/`ProcessCancel*` | 010 §4.3 |
| `Order`/`OrderBook` | 订单状态机与查询 | `OrderStats`/`m_ordMap` | 010 §5.3 |
| `Position`/`PnlBook` | 双侧均价、仓位、PnL | `CalculatePNL`/`GetRealPnl` | 010 §5.5 |
| `SpreadState` | `current/ewma/externalOffset` | `avgSpreadRatio` | 010 §5.2 |
| `QuotePolicy` | 三档报价/撤单/库存偏斜 | `SendOrder` 报价段 | 010 §6.1/§6.1.1 |
| `HedgePolicy` | 四路径对冲 | `ShouldHedge`/`Hedge` | 010 §6.2 |
| `RiskPolicy` | 纯判断 ALLOW/PAUSE/EXIT/FAIL | `ShouldFlat`/`IsFlowControl` | 010 §6.3 |
| `StateSnapshotStore`/`DailyInitProvider` | 文件 + meta + DB 审计 | `SaveMatrix2`/`LoadMatrix2` | 010 §9 |
| `FactOutbox` | 结构化事实（可丢） | `memlog` | 010 §14 / 009 §11 |
| `BotHealth` | 聚合各策略 health | `SendMonitorStratStatus` | 009 §12 |

## 5. 里程碑

每步都要"可运行 + 有测试"，不并行堆代码。

### M0 骨架可启动（无策略逻辑）— **已完成（2026-12-08）**

产出：`TradeBotApp`、`BotConfig`、`ConfigRepository`、`AccessLink`/`OrsAccessLink`、`OrderRouter`、`MarketDataRouter`、`StrategyRegistry`、`Strategy` SPI 与领域事件类型。

实际交付：`quantlink-fasttrade/tradebot` 模块，21 个测试（`OrderRouterTest` 4、`StrategyRegistryTest` 3、`ConfigRepositoryTest` 5、`TradeBotAppTest` 9），190 全绿；全仓 30 个测试通过。

说明：CLI 入口（`TradeBotMain`）随 M1 的首个真实工厂一起落——M0 阶段没有可实例化的策略，单独立一个只会注册空工厂。

验收：

- 进程启动 → 注册成功 → 打印 `fasttrade.access.session_started`；
- `OrderRouter` 注册/查询单测；未知 ID → orphan 计数；
- 单策略异常不影响另一策略（用两个 fake 策略验证）。

### M1 订单生命周期与账本 — **已完成（2026-12-08）**

产出：`leg/Order`（状态机）、`OrderBook`、`LegFillLedger`（按 `eventId` 幂等）、`Position`（权威 PnL 口径）、`InstrumentSpec`、`LegLedger`（单腿原子更新）、`DeterministicIds`（撤单拒绝补记的 UUIDv5）。

实际交付：16 个测试（`LegLedgerTest` 9、`PositionTest` 7），190 全绿；全仓 46 个测试通过。

说明：事件适配仍留在 `TradeBotApp.adapt`（M0 已落，职责内聚），未单独抽 `OrsResponseAdapter`；如需按层拆分可在 M2 一并做。

验收（010 §12）：1、2、3、4、5、20、26、33、34、35。

- 同 `eventId` 重复成交只入账一次；
- 成交先于 ACK 隐式 ACK；
- 撤单拒绝回退 + 退避窗口；
- `eventId == null` 的成交拒绝入账。

### M2 报价 — **已完成（2026-12-08）**

产出（`tradebot/quotearb/`）：`SpreadState`（ALPHA EWMA + 外部偏移 + away 守卫）、`QuoteParams`、`Thresholds`、`InventorySkew`、`DepthPrice`（`calculate_vwap_px` 语义）、`QuotePlanner`（撤旧 → 逐档 → 仓位/数量上限 → invisible-book 改善，纯决策返回 `QuoteIntent`）、`QueuePosition`（种子 + 可选滚动更新）。

实际交付：24 个测试（`SpreadStateTest` 4、`DepthPriceTest` 3、`InventorySkewTest` 4、`QuotePlannerTest` 7、`QueuePositionTest` 6），190 全绿；`tradebot` 63、全仓 72。

验收：6、8、9、10、11、12、27、28、31、38、39。

- 任一腿 tick 触发周期；`ewma` 只由 leg A 更新；
- 三档独立报价、`supportingOrders` 用 `>`；
- 深度不足时用最后一档 ± `fadeTicks`；
- `useInvisibleBook` 关闭时价格不改善（默认）。

### M3 对冲与风控 — **已完成（2026-12-08）**

产出（`tradebot/hedge`、`tradebot/risk`）：`Exposure`、`HedgeParams`（阈值 = lots × max(size,bidSize,askSize)）、`HedgePlanner`（周期末主路径 + 回调路径 + 早退 + 流控门 + IOC 语义）、`StoppedFillPlan`（停止后成交的反向单）、`RiskPolicy`（纯判定）、`RiskVerdict`、`LegBReject`、`FlowControl`（1 秒语义，标注为对权威 int 截断缺陷的修正）、`RmsCap`（仅 FLAT 截断、折半取整、下限一手）、`CloseSchedule`（3 分钟撤单 / 1 分钟退出）、`StopPlan`（各停止原因的默认动作）、`StopReason`。

实际交付：30 个测试（`HedgePlannerTest` 9、`RiskPolicyTest` 6、`StopPlanTest` 5、`RmsCapTest` 4、`CloseScheduleTest` 2、`FlowControlTest` 2、`StoppedFillPlanTest` 2），190 全绿；`tradebot` 93。

验收：13、14、15、16、25、30、39。

- 周期末无条件 `Hedge()`（未被禁用/零价早退时）；
- 阈值与 10ms 二选一；`hedgeRepeat` 周期末清零；
- `SPREAD_AWAY` 不补敞口；`END_OF_DAY` 停报价留敞口；
- 流控期不新增对冲且不发平仓单。

### M4 停止与交接 — **纯逻辑部分已完成（2026-12-08）**

产出（`tradebot/snapshot`）：`DailySnapshot`、`DailyInitFormat`（11 列 header、单空格、`2day=0`、`pnl = carry + 两腿 GetRealPnl`）、`SnapshotMeta`、`SnapshotResult`、`StateSnapshotStore`（tmp+fsync → 回读校验 → `.prev` → 原子替换 → meta；`markDirty`/`resign`/`markConsumed`/`audit` 标记）、`InitFailure`（8 种原因）、`DailyInitProvider`（启动六种拒绝条件）、`AuditChannel` 接口。

实际交付：17 个测试（`DailyInitFormatTest` 4、`StateSnapshotStoreTest` 5、`DailyInitProviderTest` 8），190 全绿；`tradebot` 120。

**未完成（等 P6/部署）**：`--restore-from-db` 的 DB 通道实现、`Phase` 停止收敛编排（策略侧）、`tbadmin_agent` 三处解析器实测。这些是 M4 的收尾门禁，不阻塞纯逻辑验收。

验收：17、18、19、20、21、22、23、32、36、37、40、41、42、43、44。

- 写入协议七步；`meta` 最后提交；
- 启动矩阵五种情形；`dirty` 生命周期；
- `pnl/px` 复刻 `GetRealPnl`；
- 两个配置门禁（`STAT_DURATION_SMALL`、交易所白名单）。

**前置**：P6（agent 三处解析器 round-trip）必须在 M4 联调前完成。

### M5 多策略与旁路 — **已完成（2026-12-08）**

产出（`tradebot/facts`、`tradebot/health`）：`Fact`、`FactOutbox`（有界、非阻塞、满即丢并计数）、`BotHealth`（策略健康 + orphan/dropped/fact 计数 + `degraded()`）。

接线：`TradeBotApp` 在策略失败、orphan 回报、缺 `eventId` 的成交三处 `emit` 事实；`onTimer` 把事实排空到共享日志信封（事件名 `fasttrade.fact`）；`botHealth()` 暴露聚合视图。

实际交付：10 个测试（`FactOutboxTest` 3、`BotHealthTest` 4、`MultiStrategyTest` 3），190 全绿；`tradebot` 103。

验收：

- 加第二个 fake 策略只改配置 + 工厂；
- `FactOutbox` 满时丢弃并计数，交易继续；
- 日志事件符合 `logging/non-order-log-design.md` §8.1。

### M6 190 E2E — **部分完成（2026-12-08）**

产出：`TradeBotMain`（`--config`/`--check`/`--resign`/`--trading-day`/`--stop-timeout-seconds`）、`application` 插件（`installDist` 出可执行 distribution）、`scripts/e2e-190.sh`、`scripts/tradebot.properties.example`。

已在 190 验证：

```text
./gradlew :tradebot:installDist            -> OK
tradebot --config ... --check              -> config ok: bot=fasttrade-190 strategies=1 symbols=2
```

**未验证**：真实 ORS + SimVenue 的两腿链路、三条异常路径（重复 eventId / orphan / 背压）。这些需要在 190 上部署 ORS 与 SimVenue 后跑 `scripts/e2e-190.sh`——脚本已把步骤、断言和超时写死，缺的是环境而不是代码。

验收：

- leg A 报价 → 成交 → leg B 对冲 → 敞口归零；
- 停止 → 快照 → 次日启动 → 读回一致；
- 重复 `eventId`、orphan、队列满三条异常路径；
- 全部在 190 执行，记录命令与结果。

## 6. 测试分层

| 层 | 范围 | 位置 |
|---|---|---|
| 单测 | 账本、PnL、状态机、spread、深度价、meta | `tradebot/src/test` |
| 组件测 | gateway + OrderRouter + adapter（fake transport） | 同上 |
| 集成 | 进程内 fake venue（不依赖 Aeron 时序） | `tradebot/src/test` |
| E2E | 190 + SimVenue（异步，断言带超时） | `deploy` 脚本 + 190 |

010 §12 的 44 条全部要落成具体用例，缺一条不算完成。

## 6.1 测试层与里程碑映射

测试分四层，每层有明确的运行位置：

**所有测试只在 190 执行**（`AGENTS.md` 硬规则第 8 条）：本地只编辑与 rsync，跑测试一律 ssh 到 190 的干净副本，避免本地 macOS 工具链差异与"本地绿、190 红"。

| 层 | 说明 | 运行 | 依赖 |
|---|---|---|---|
| U 单元 | 纯逻辑，注入 `Clock`，无 I/O | **190** 的 JUnit | 无 |
| C 组件 | gateway + router + adapter + fake transport | 190 | 无 Aeron |
| I 集成 | 进程内 fake venue（同步、确定） | 190 | 无 Aeron |
| E E2E | 190 + ORS + SimVenue + contract | 190 | 完整发布 |

010 §12 的 44 条逐条归属：

| 里程碑 | 覆盖的验收号 | 层 |
|---|---|---|
| M0 ✅ | 44（配置门禁）、路由/orphan 基础、异常隔离 | U + C |
| M1 ✅ | 1、2、3、4、5、6、7、24、32、33、34、37、41、42、43 | U（PnL/账本）+ C（事件适配） |
| M2 ✅ | 8、9、10、11、12、29、38、39、40 | U（spread/深度价/偏斜/报价决策）+ I（报价循环） |
| M3 ✅ | 13、14、15、16、25、26、27、28、30、31、35 | U（四路径判定）+ I（两腿链路） |
| M4 ◐ | 17、18、19、20、21、22、23、36（纯逻辑部分已完成；DB 通道与 agent 实测待补） | U（写入协议/矩阵）+ I（断电点模拟） |
| M5 ✅ | 多策略隔离、FactOutbox 丢包计数、健康聚合 | C + I |
| M6 ◐ | 见 §6.2 的 E1–E6（可执行文件与脚本已就绪，真实链路待环境） | E |

规则：

- 每条验收至少有一个**自动化用例**，命名带验收号（如 `case21_restartSameDayIsRefused`），便于对照；
- 每个里程碑完成时，记录"190 + 命令 + 测试数 + 结果"三件套；本地结果不作为证据；
- U/C/I 每层在对应 M 完成时必须全绿，否则该 M 不算完成；
- 44 条全部有用例是 M6 的准入条件。

## 6.2 E2E 场景（M6，190）

| # | 场景 | 断言 |
|---|---|---|
| E1 | 两腿主链路：leg A 挂单 → 成交 → leg B 对冲 → 敞口归零 | 敞口回到 0；两侧成交各 1 笔；`pairNet` 与手算一致；回到 `QUOTING` |
| E2 | 停止交接：`SIGTERM` → 撤单 → 快照 → 次日启动 | 订单全部终态后才有快照；次日读回的净仓/均价/EWMA/carry/峰值一致；`meta.sha256` 匹配 |
| E3 | 幂等：SimVenue 重发同一 `eventId` 的成交 | 只入账一次；`duplicateFillCount` +1；仓位不变 |
| E4 | 归属：伪造一条旧 clientId 的回报 | 按 `ACCOUNT` 模式进入 orphan；`orphanFillCount` +1；仓位不变 |
| E5 | 背压：阻塞 ORS 请求流，连续下单 | `submit` 返回 `QUEUED` 不阻塞回调；行情仍在推进；队列满时 `REJECTED` + 计数 |
| E6 | 同日重启：停止后重启（新 clientId） | 旧单回报以 orphan 出现；启动被 `consumedFor` 拦住，需人工确认 |

运行方式：

```text
./gradlew :tradebot:test            # U + C + I（190）
scripts/e2e-190.sh                  # E1–E6（190，拉起 ORS + SimVenue）
```

E2E 断言必须带超时与重试——权威是进程内 `ExchSim` 同步模拟，我们是 Aeron 异步，不能假设事件到达顺序。

## 7. 风险

| 风险 | 处理 |
|---|---|
| 回调线程阻塞 | 发单已异步（P2）；快照写盘只在停止阶段；禁止在回调里做 DB/文件 IO 之外的重活 |
| `eventId` 缺失 | 成交 fail closed（010 §5.4） |
| 未覆盖行为 | `STAT_DURATION_SMALL>0`、非白名单交易所在启动时失败 |
| 权威死代码被误移植 | 以 `ref/005` 为准，`dead` 行不实现 |
| P6 未验证 | M4 前必须完成 agent round-trip，否则交接不可信 |
| 模拟时序与权威不同 | 权威是进程内 `ExchSim`；我们的 E2E 是 Aeron 异步，断言必须带超时与重试 |

## 8. 工作量

按"可独立验收的单元"估算（相对，不是工期承诺）：

```text
M0  骨架          小
M1  账本          中
M2  报价          中（三档 + 偏斜 + 深度价）
M3  对冲与风控    中（四路径 + 计时器）
M4  停止与交接    大（文件协议 + meta + DB）
M5  多策略与旁路  小
M6  190 E2E       中（环境与脚本）
```

建议顺序：M0 → M1 → M2 → M3 → M5（旁路尽早，便于观察）→ M4 → M6。

## 9. 完成定义

- 骨架：配置里加第二个策略不需要改 `TradeBotApp`/`AccessClient`/`OrderRouter`；
- PairArb：两腿成交、对冲、停止、交接全链路可跑；
- 测试：010 §12 的 44 条全覆盖，190 记录在案；
- 文档：矩阵 `ref/005` 中本设计覆盖的行逐条有实现位置（类名）。

## 15. 编排层清单（2026-12-08）

M0–M5 交付的是可独立测试的部件；`PairArbStrategy` 把它们接到 `Strategy` SPI 上。

| 文件 | 职责 |
|---|---|
| `pairarb/PairArbConfig` | 从 `BotConfig.StrategyConfig` 解析全部参数 |
| `pairarb/PairArbStrategy` | 报价周期、成交入账、对冲、风控判定、停止收敛、快照 |
| `pairarb/PairArbStrategyFactory` | `pairwise-arb` 类型 |
| `execution/OrderGateway` | 窄下单端口（`AccessLink` 实现它） |
| `strategy/StrategyStartContext.Ports` | gateway + facts + clock + snapshots |
| `leg/Position.restore` / `LegLedger.restore` | 从 `daily_init` 恢复净仓与价格 |

实测：4 个编排测试（报价、成交触发对冲、停止后写快照、Resume 置 dirty），`tradebot` 124 测试全绿。

**实现中发现并修正的设计偏差**：深度价必须取 **leg B** 的盘口（权威 `vwap_bid/vwap_ask` 用 `m_secondinstru`，`:1314-1339`），`010` §6.1 原文没写清"哪条腿"，按 leg A 实现会让买卖两侧永远不同时成立。
