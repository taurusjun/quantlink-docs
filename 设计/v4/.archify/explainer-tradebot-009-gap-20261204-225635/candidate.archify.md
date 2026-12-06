# 009 PairArb 架构对照：真正缺什么 {#tb009-pairarb-arch}

从架构设计看，009 真正缺的不是 PairArb 的价差公式、报价阈值或 hedge 策略，而是几个**状态归属和生命周期契约**。PairArb 的业务细节应放在 `PairSpreadModel`、`PairSignalPolicy`、`PairExecutionPlanner`、`PairRiskPolicy` 和 `LegState A/B`，不应该由 009 定义。

- 009 已经有 Strategy、OrderIntent、Dependency、StrategyRisk、FactOutbox 这些边界。
- 真正需要补的是 PnL owner、订单取消状态、停止顺序和启动契约。
- `Dependency` 跟权威一样：PairArb 自己处理 parent/child，运行时不做通用执行器。
- 价差模型、报价阈值、hedge 策略、监控字段、配置字段属于 PairArb 实现。

@answer scope="009 PairArb 架构 · 仅对照 tb_origin PairwiseArbStrategy"
@meta locale=zh-CN

## 009 的架构增量 {#added}

| 009 项 | tb_origin 对应 | 性质 |
| --- | --- | --- |
| `StrategyDecision` | 策略直接发单 | 纯新增 |
| `OrderIntent` | 直接调 `SendBidOrder` / `SendAskOrder` | 纯新增 |
| `groupId` / `legId` | `m_ordMap1/2` 和策略内分支 | 纯新增 |
| `Dependency` | 没有通用机制；PairArb 自己处理 parent/child | 审计描述 |
| `OrderPurpose` | `TypeOfOrder` 只有订单类型 | 纯新增 |
| `FillLedger` | `m_ordMap` / `OrderStats` | 结构化新增 |
| `StrategyRisk` | 风控写在 `PairwiseArbStrategy` 内部 | 纯新增 |
| `StrategyContext` | 全局 `m_simConfig` 当前指针 | 显式化 |
| `FactOutbox` | `memlog` | 显式化 |
| `eventSequence` / `decisionId` | 无 | 纯新增 |
| `PairArbStrategy` 五个子组件 | 一个 `PairwiseArbStrategy` 大类 | 架构拆分 |

## 009 缺、权威已有 {#real-gaps}

| 架构项 | tb_origin 已有做法 | 009 现状 | 最小修法 |
| --- | --- | --- | --- |
| PnL owner | 每条腿的 `ExecutionStrategy` 维护 `m_realisedPNL` / `m_unrealisedPNL` / `m_netPNL`；`ProcessTrade` 更新买卖均价，`CalculatePNL` 算净 PnL、max 和 drawdown；PairArb 用 `UpdateNetPnl` 汇总两腿 | 说隔离 PnL，但 `StrategyRuntime` 没有 PnL 组件 | 加 `PnlLedger`，或明确 `PositionBook` 持有 `avgPrice` / realized / unrealized |
| 订单取消状态 | `OrderStatus` 有 `CANCEL_ORDER` / `CANCEL_CONFIRM` / `CANCEL_REJECT`；`SendCancelOrder` 先置 `CANCEL_ORDER`，确认后清 open qty，拒绝后回到 `NEW_CONFIRM` 并记录撤单拒绝和暂停 | 生命周期没有 `CANCEL_PENDING`、撤单确认、撤单拒绝 | 补 `CANCEL_PENDING -> CANCELED / CANCEL_REJECTED` 和撤单重试间隔 |
| 停止生命周期 | `HandleSquareoff` 先看 `Exposure` 和挂单；不为零进入 `m_wating_stop`，撤所有挂单；收到撤单确认/成交后继续补 hedge，敞口归零后 `HandleSquareoffNow` 保存 `daily_init` 并停策略 | 只有 `STOPPING` 状态，没有撤单/平仓/等待顺序 | 定义 stop 状态机和超时处理 |
| daily_init 启动契约 | `PairwiseArbStrategy` 构造时必须读 `daily_init.<strategyID>`；文件为空或缺 `avgPx/ytd1/2day/ytd2/px1/px2/max_pnl/pnl` 直接 `exit(-1)`；停止时 `SaveMatrix2` 写回 | 说“从 daily_init 导入（如果有）” | 明确必填；把字段定义放在 PairArb 配置/序列化适配器 |

## 已决定：Dependency 跟权威一样 {#dependency}

@callout id=dependency-authority level=note title="PairArb 自己执行，009 不做通用 executor"
`Dependency` 只记录 parent/child 关系，供审计和查询；`StrategyRuntime` 不持有、不释放子单。

权威的流程是：

```text
ORSCallBackNomal 按 OrderID 找 leg1/leg2
  -> leg1 成交
  -> ShouldHedge / Exposure
  -> Hedge 发 leg2
  -> leg2 被拒/撤单
  -> ShouldFlat / Flat 平 leg1
```

所以 009 只需要：

- `Dependency` 字段保留，作为审计描述。
- PairArb 在 `onExecutionReport` 里自己决定何时发 leg2。
- `StrategyDecision` 只返回策略此刻想发的订单，不返回“等待父单成交”的挂起子单。
- `StrategyRuntime` 不实现 parent/child 等待队列。

## 需要决策的接口 {#decisions}

| 决策 | 选项 | 影响 |
| --- | --- | --- |
| 改单还是 cancel+replace | `OrderIntent` 增加 modify；或只允许撤单后重发 | 决定 `OrderManager` 是否需要改单状态和 `ProcessModifyConfirm/Reject` |
| `eventSequence` 的来源 | 由 AccessClient 生成；或使用 session/stream 序号 | 决定跨重启、跨 session 的成交幂等是否可靠 |
| `daily_init` 的保存 | Local Agent 持久化；或停止时按旧格式保存 | 决定是否保留旧文件兼容；009 不应直接写文件 |

## 不属于 009 架构缺口 {#not-gaps}

| PairArb 内容 | 应该放在哪里 | 原因 |
| --- | --- | --- |
| `avgSpreadRatio` / `currSpreadRatio` / `expectedRatio` | `PairSpreadModel` | 价差模型是策略逻辑 |
| `SetThresholds` / `m_thold_first/second` | `PairSignalPolicy` / PairArb 配置 | 报价阈值和数量是策略参数 |
| `ShouldHedge` / `Hedge` / `SendHedgeOrder` | `PairExecutionPlanner` | hedge 流程是策略执行逻辑 |
| `Exposure` / `IsLeg1FullTraded` / `m_agg_repeat` | PairArb 实现 | 敞口和追单是策略内部状态 |
| `m_hedge_thres_qty` / `MAX_DRAWN_DOWN` / `REJECT_LIMIT` | `PairRiskPolicy` | 风控阈值是策略配置 |
| `daily_init` 的具体字段 | PairArb 配置/序列化适配器 | 009 只需定义启动契约，不需要列字段 |
| `SaveMatrix2` | Local Agent / 持久化适配器 | 009 不做同步文件写入 |
| `is_valid_mkdata` / 行情过期 | PairArb 数据质量检查 | 009 已有 `StrategyRisk` 扩展点 |
| `SendMonitorStratPNL/Pos/...` | PairArb 遥测字段 | 009 只需要通用事件接口 |
| `control/model/StrategyConfig` 解析 | 配置适配器 | 009 的 `ConfigRepository` 是边界，不是解析器 |
| `m_pnl` 的计算公式 | PairArb / PnL 组件 | 009 负责 PnL owner，不负责具体公式 |

## 建议顺序 {#order}

| 顺序 | 先补什么 | 原因 |
| --- | --- | --- |
| P0 | PnL owner、撤单状态、停止顺序、`daily_init` 启动契约 | 这些是状态正确性和生命周期问题 |
| P1 | 改单决策、`eventSequence` 来源 | 这些决定 PairArb 能否安全执行两腿流程 |
| P2 | PairArb 价差、阈值、hedge、风控、监控 | 这些属于策略设计，不应塞进 009 |

## 证据 {#evidence}

```text
009-tradebot-strategy-runtime-design.md
  §1-§2       StrategyRuntime 结构和 PnL 目标
  §8          OrderIntent / Dependency
  §9          订单生命周期
  §11         StrategyRisk
  §12         Runtime 状态
  §14         内存状态与 daily_init
  §16         审计字段

tb_origin
  Strategies/include/PairwiseArbStrategy.h
    - ShouldHedge / Hedge / Exposure / IsLeg1FullTraded
    - HandleSquareoff / HandleSquareoffNow
  Strategies/PairwiseArbStrategy.cpp
    - 24-30     daily_init 缺失或缺字段直接退出
    - 44-105    daily_init 字段和每腿均价/PnL
    - 512-639   ORSCallBackNomal / ShouldHedge / ShouldFlat
    - 641-835   Exposure / Flat / Hedge
    - 950-960   CancelAllUnTradeOrders
    - 1036-1066 HandleSquareoff / HandleSquareoffNow
    - 1095-1150 SaveMatrix2
    - 1422-1450 UpdateNetPnl
  Strategies/include/ExecutionStrategy.h
    - 171-173   PnL 字段
  Strategies/include/ExecutionStrategyStructs.h
    - 17-30     OrderStatus 的 CANCEL / MODIFY 状态
  Strategies/ExecutionStrategy.cpp
    - 1747-1783 SendCancelOrder
    - 1861-1968 ProcessCancelReject / ProcessCancelConfirm
    - 1985-2180 ProcessTrade / CalculatePNL
```
