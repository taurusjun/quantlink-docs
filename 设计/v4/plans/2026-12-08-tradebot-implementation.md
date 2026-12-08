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

### M0 骨架可启动（无策略逻辑）

产出：`TradeBotApp`、`BotConfig`、`ConfigRepository`、`AccessClient` 接线、`OrderRouter`、`StrategyRegistry`、空 `Strategy`。

验收：

- 进程启动 → 注册成功 → 打印 `fasttrade.access.session_started`；
- `OrderRouter` 注册/查询单测；未知 ID → orphan 计数；
- 单策略异常不影响另一策略（用两个 fake 策略验证）。

### M1 订单生命周期与账本

产出：`Order`/`OrderBook`/`LegFillLedger`/`Position`、`OrsResponseAdapter`、`LegLedger` 契约方法。

验收（010 §12）：1、2、3、4、5、20、26、33、34、35。

- 同 `eventId` 重复成交只入账一次；
- 成交先于 ACK 隐式 ACK；
- 撤单拒绝回退 + 退避窗口；
- `eventId == null` 的成交拒绝入账。

### M2 报价

产出：`SpreadState`、`QuotePolicy`、`calculateDepthPrice`、库存偏斜、`quantAhead` 种子与 invisible-book 改善。

验收：6、8、9、10、11、12、27、28、31、38、39。

- 任一腿 tick 触发周期；`ewma` 只由 leg A 更新；
- 三档独立报价、`supportingOrders` 用 `>`；
- 深度不足时用最后一档 ± `fadeTicks`；
- `useInvisibleBook` 关闭时价格不改善（默认）。

### M3 对冲与风控

产出：`HedgePolicy`（四路径）、`RiskPolicy`、流控、拒绝计数、收盘检查、`onTimer`。

验收：13、14、15、16、25、30、39。

- 周期末无条件 `Hedge()`（未被禁用/零价早退时）；
- 阈值与 10ms 二选一；`hedgeRepeat` 周期末清零；
- `SPREAD_AWAY` 不补敞口；`END_OF_DAY` 停报价留敞口；
- 流控期不新增对冲且不发平仓单。

### M4 停止与交接

产出：`Phase`/`StopStage`、`StateSnapshotStore`、`SnapshotMeta`、`DailyInitProvider`、`--resign`/`--restore-from-db`。

验收：17、18、19、20、21、22、23、32、36、37、40、41、42、43、44。

- 写入协议七步；`meta` 最后提交；
- 启动矩阵五种情形；`dirty` 生命周期；
- `pnl/px` 复刻 `GetRealPnl`；
- 两个配置门禁（`STAT_DURATION_SMALL`、交易所白名单）。

**前置**：P6（agent 三处解析器 round-trip）必须在 M4 联调前完成。

### M5 多策略与旁路

产出：`StrategyFactory` 注册、`FactOutbox`、`BotHealth`、日志事件表施工。

验收：

- 加第二个 fake 策略只改配置 + 工厂；
- `FactOutbox` 满时丢弃并计数，交易继续；
- 日志事件符合 `logging/non-order-log-design.md` §8.1。

### M6 190 E2E

产出：SimVenue 两腿链路、回放脚本。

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
