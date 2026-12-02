# TradeBot StrategyRuntime 目标架构（v4）

- 状态：DRAFT / target design，未实现
- 日期：2026-12-02
- 目的：定义 `TradeBot + N 个策略` 的可扩展目标结构
- 输入参考：
  - `tb_origin` 的实际多策略运行形态
  - `quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md`
  - `quantlink-venue-contract` 的 ORS/SDK 边界
- 不是：当前已实现能力、最终部署方案、具体代码计划

## 1. 结论

最终形态：

```text
TradeBotApp
  accountLabel              // TB 执行标签，不是 CTP 账户
  AccessClient              // ORS 连接 / clientId / OrderID
  MarketDataRouter
  OrderRouter
  StrategyRuntime × N
    Strategy
    OrderManager
    FillLedger
    PositionBook
    StrategyRisk
    StrategyState
```

不是：

```text
TradeBot
  -> AccountRuntime
       -> 账户持仓 / 资金 / 保证金 / PnL / 风险 / 对账
       -> N 个 StrategyRuntime
```

也不是：

```text
N 个 TradeBot 进程
每个策略各自一个 AccessClient
每个策略各自一套订单/行情基础设施
```

核心原则：

```text
共享 ORS 执行连接；
隔离策略级订单、成交、仓位、PnL、风险；
共享接口，不共享决策。
```

`AccountRuntime`、`ExecutionSession`、`BotSupervisor` 都不需要。

## 2. 边界

### 2.1 ORS

ORS 负责：

```text
CTP 登录
CTP 账户
账户级订单 map
订单状态权威
RMS
账户/持仓 venue fact
```

CTP 账户级风控在 ORS RMS，不在 TradeBot。

### 2.2 TradeBotApp

`TradeBotApp` 是进程组合根和生命周期所有者：

```text
加载配置
创建 AccessClient
创建 StrategyRuntime[N]
启动/停止
session READY gate
实例 lease
健康聚合
```

它不处理订单、成交、仓位、策略决策。

### 2.3 AccessClient

`AccessClient` 负责 ORS 执行边界：

```text
ORS 连接
ClientRegister / clientId
OrderID 分配
发单 / 撤单
收回报
```

它不知道策略，不持有策略状态。

`AccessClient` 使用自己的 ORS 注册配置完成：

```text
ClientRegister
OrsRequest.AccountID
```

`accountLabel` 只用于 TradeBot 归属/日志，不参与 ORS 注册；它不是 CTP 账户。CTP BrokerID / InvestorID / Password / 前置地址仍然只在 ORS。

### 2.4 OrderRouter

`OrderRouter` 只做回报路由：

```text
clientOrderId -> strategyId
```

它不是账户订单权威，也不是订单账本。

### 2.5 StrategyRuntime

每个策略一个 `StrategyRuntime`：

```text
Strategy
OrderManager
FillLedger
PositionBook
StrategyRisk
StrategyState
StrategyHealth
```

`StrategyRuntime` 是策略订单/成交/仓位的唯一写者。

### 2.6 Strategy

`Strategy` 只做决策：

```text
输入：行情、自己的 PositionBook/OrderView、配置
输出：StrategyDecision / OrderIntent
```

它不接触：

```text
AccessClient
ORS 连接
CTP 账户
账户持仓
账户资金
账户风险
其他策略状态
```

## 3. 目标结构

```text
TradeBotApp
  ├─ accountLabel
  ├─ AccessClient
  ├─ MarketDataRouter
  ├─ OrderRouter
  ├─ AuditSink
  └─ StrategyRuntime × N
       ├─ Strategy
       ├─ OrderManager
       ├─ FillLedger
       ├─ PositionBook
       ├─ StrategyRisk
       ├─ StrategyState
       └─ StrategyHealth
```

`StrategyRuntime` 默认不是线程，也不是进程。  
它是策略的状态/执行单元，运行在共享事件循环中。

只有后续出现明确的 CPU 或故障隔离需求时，才把 `StrategyRuntime` 映射到独立 executor 或独立进程。

## 4. 共享与隔离

| 能力 | 共享 | 每策略独立 |
|---|---|---|
| ORS/Aeron 连接 | `AccessClient` | 无 |
| 行情入口 | `MarketDataRouter` | 策略自己的行情视图/指标 |
| 订单发送 | `AccessClient` | 无 |
| 订单路由 | `OrderRouter` | 无 |
| 订单状态 | 共享实现类 | `OrderManager` 实例 |
| 成交账本 | 共享实现类 | `FillLedger` 实例 |
| 策略仓位 | 共享实现类 | `PositionBook` 实例 |
| 决策 | `Strategy` 接口 | 策略实现 |
| 风控 | 共享实现类 | `StrategyRisk` 实例 |
| 审计 | `AuditSink` | 事件按 `strategyId` 隔离 |
| 配置 | 配置仓储 | 每个策略一份不可变配置 |
| 状态 | 状态仓储接口 | 每个策略一份状态/快照 |

关键：

```text
共享的是 ORS 连接和执行基础设施；
不是所有策略共用同一份可变订单/仓位账本。
```

## 5. 与 tb_origin 的映射

`tb_origin` 已经证明了一个进程可以跑多个策略：

```text
main.cpp
  m_strategyCount
  SimConfig[strategyCount]
  SimConfig[i].m_execStrategy

CommonClient
  一个 Connector
  行情/订单/ORS 回调

ExecutionStrategy
  m_ordMap
  m_netpos
  m_netPNL

main.cpp::ORScallback
  m_orderIDStrategyMap[orderID] -> strategy
```

映射到目标架构：

| tb_origin | 目标架构 |
|---|---|
| `CommonClient` / `Connector` | `AccessClient` |
| `m_strategyCount` / `SimConfig[]` | `StrategyRuntime[]` |
| `SimConfig[i].m_execStrategy` | `StrategyRuntime.strategy` |
| `m_orderIDStrategyMap` | `OrderRouter` |
| 每个策略的 `m_ordMap` | 每个策略的 `OrderManager` |
| 每个策略的 `m_netpos` | 每个策略的 `PositionBook` |
| `daily_init.<strategyID>` | `StrategyStateRepository` / 快照（仅持仓/均价/PNL，不含 open order） |
| `ACCOUNT=OWN` | `accountLabel` |
| 全局 `m_simConfig` 当前指针 | 显式 `StrategyContext` |
| 全局 `useArbStrategy` | 策略配置/策略类型 |
| 单回调线程顺序执行 | 共享事件循环，策略运行时隔离状态 |

重要：`tb_origin` **没有 open order 重启恢复**。`PairwiseArbStrategy` 只从 `daily_init.<strategyID>` 恢复持仓、均价和 PnL；`m_ordMap` 是内存状态，重启后为空；公司 ORS 也没有调用 `ReqQryOrder` 做启动订单查询。新设计里的 order recovery 是新能力，不能写成“沿用 tb_origin”。

`tb_origin` 的全局当前指针不能进入新目标架构：

```text
m_simConfig
m_orderIDStrategyMap
useArbStrategy
```

要替换成显式传入的：

```text
strategyId
StrategyContext
OrderRouter 的 clientOrderId -> strategyId
```

## 6. Strategy 接口

```java
interface Strategy {
    StrategyId id();

    void onStart(StrategyContext ctx);

    StrategyDecision onMarketData(MarketDataEvent event);

    StrategyDecision onExecutionReport(ExecutionReport report);

    StrategyDecision onTimer(TimerEvent event);

    StrategyDecision onControl(ControlEvent event);

    StrategyHealth health();
}
```

`Strategy` 不直接接触：

```text
AccessClient
OrderRouter
accountLabel
CTP 账户
账户持仓/资金/风险
```

它只返回策略决策：

```java
record StrategyDecision(
    StrategyState nextState,
    List<OrderIntent> orders,
    List<AuditEvent> audit
) {}
```

`StrategyRuntime` 负责：

```text
应用状态
执行 OrderIntent
维护 OrderManager/FillLedger/PositionBook
处理幂等
触发 StrategyRisk
写审计
```

## 7. StrategyContext

```java
record StrategyContext(
    StrategyId strategyId,
    StrategyConfig config,
    MarketView market,
    PositionBook position,
    OrderViewBook orders,
    Clock clock,
    AuditPort audit
) {}
```

策略只能通过 `StrategyContext` 读取自己的视图。

不允许：

```text
读取全局当前策略
读取其他策略的订单/仓位
读取 CTP 账户信息
直接修改账户仓位
```

## 8. OrderIntent 和 ExecutionPlan

`OrderIntent` 是共享语言，不包含策略私有逻辑：

```java
record OrderIntent(
    StrategyId strategyId,
    InstrumentId instrument,
    String groupId,
    LegId legId,
    OrderPurpose purpose,
    Side side,
    Offset offset,
    OrderType type,
    double price,
    long qty,
    TimeInForce timeInForce,
    Dependency dependency,
    String decisionId,
    String reason
) {}
```

`OrderIntent` 不包含 `accountId` / `accountLabel` / `clientOrderId`。  
ORS 账户键由 `AccessClient` 用自身配置填充；`accountLabel` 不进入订单，策略不感知。  
`clientOrderId` 由 `OrderManager` 在提交时向 `AccessClient` 申请，策略不生成执行 ID。

`OrderPurpose` 示例：

```text
QUOTE
QUOTE_LEG1
HEDGE_LEG2
REDUCE
EXIT
FLATTEN
CANCEL
```

`Dependency` 示例：

```text
INDEPENDENT
AFTER_PARENT_FILL
AFTER_PARENT_REJECT
HEDGE_ONLY
```

PairArb 的例子：

```text
QUOTE_LEG1  INDEPENDENT
HEDGE_LEG2  AFTER_PARENT_FILL
```

MarketMaker 的例子：

```text
QUOTE_BID   INDEPENDENT
QUOTE_ASK   INDEPENDENT
```

执行层只需要理解：

```text
strategyId
groupId
clientOrderId
dependency
purpose
```

不需要理解：

```text
pair spread
做市库存
策略信号
```

## 9. 订单生命周期

`OrderManager` 是每策略实例：

```text
OrderIntent
  -> PENDING_SUBMIT
  -> ACKED
  -> PARTIALLY_FILLED
  -> FILLED / CANCELED / REJECTED
```

每个策略拥有：

```text
OrderView
FillLedger
PositionBook
```

`FillLedger` 必须幂等：

```text
eventSequence
clientOrderId
legId
fillQty
fillPrice
exchangeTradeId（如果有）
```

当前 CTP `OrsResponse` 没有可靠 `tradeId`，所以使用 SDK/Aeron envelope 的单调事件序号作为首选幂等键。

发单顺序：

```text
1. OrderManager 向 AccessClient 申请 clientOrderId
2. 持久化 PENDING（包含 clientOrderId）
3. 通过 AccessClient 发送（OrsRequest.orderId = clientOrderId）
4. 收到 ACK/FILL/REJECT 后更新
```

这样崩溃后至少能按已持久化的 `clientOrderId` 撤单/恢复。

## 10. 订单路由

```text
clientOrderId (= OrsRequest.orderId)
  -> OrderRouter
  -> StrategyRuntime
  -> OrderManager
  -> OrderView / FillLedger / PositionBook
```

`OrderRouter` 至少维护：

```text
clientOrderId -> strategyId
```

PairArb 在 `StrategyRuntime` 内部再维护：

```text
clientOrderId -> legId
clientOrderId -> hedgeGroupId
```

MarketMaker 则：

```text
clientOrderId -> quote side / instrument
```

## 11. 风控顺序

```text
StrategyDecision
  -> StrategyRisk
  -> AccessClient / OrderGateway
  -> ORS RMS
```

### StrategyRisk

```text
策略最大仓位
策略最大挂单数
Pair 净敞口/腿不平衡
对冲超时
数据过期
```

### ORS RMS

```text
账户可用资金
账户总暴露
账户订单速率
账户级最大亏损
```

TradeBot 不复制 `AccountRisk`。

ORS RMS 拒绝时，`OrderReject` 回到对应 `StrategyRuntime`，由策略决定暂停、撤单或退出。

## 12. 状态机分层

不要把所有状态混成一个枚举。

### Runtime 状态

```text
CREATED
  -> STARTING
  -> READY
  -> RUNNING
  -> STOPPING
  -> STOPPED
  -> FAILED
```

### 策略业务状态

PairArb：

```text
WARMUP
  -> QUOTING
  -> HEDGING
  -> HOLDING
  -> EXITING
  -> STOPPED
```

MarketMaker：

```text
WARMUP
  -> QUOTING
  -> PAUSED
  -> STOPPED
```

### 订单状态

```text
PENDING_SUBMIT
  -> ACKED
  -> PARTIALLY_FILLED
  -> FILLED / CANCELED / REJECTED
```

三层状态通过事件关联，但不能互相代替。

## 13. 一进程一 ORS，N 个策略

默认部署：

```text
一个 TradeBot 进程
一个 ORS 实例
一个 AccessClient
N 个 StrategyRuntime
单线程事件循环
```

`accountLabel` 是进程级执行标签，不是 CTP 账户。

多账户：

```text
多个 ORS 实例
  -> 多个 TradeBot 进程
```

不支持同进程多账户，也不做跨账户聚合。

同一个 ORS 实例只能有一个 TradeBot 订单写入者。

如果策略数量或 CPU 增长：

```text
按 ORS 实例拆进程
或按策略族拆进程
```

不能：

```text
同一 ORS 实例多个进程各自维护订单/仓位权威
```

## 14. 持久化与恢复

去掉账户对账后，策略状态必须自己持久化。

PostgreSQL 表建议：

```text
bot_lease(bot_id, owner, expires_at)
strategy_state(bot_id, strategy_id, state_version, state_json, updated_at)
strategy_position(bot_id, strategy_id, instrument, qty, last_fill_seq, updated_at)
order_state(bot_id, strategy_id, client_order_id, status,
            side, price, qty, filled_qty, purpose, group_id, leg_id,
            created_at, updated_at)
fill_ledger(bot_id, strategy_id, event_seq, client_order_id,
            instrument, side, qty, price, fill_time)
```

没有 `account_key`，没有账户级 counter。

`clientOrderId` 由 AccessClient 分配，在 bot/ORS 内唯一；它就是 `OrsRequest.orderId`。

启动：

```text
1. 加载配置
2. 获取 bot lease
3. 创建 AccessClient
4. 从 PostgreSQL 恢复 strategy_state / strategy_position / order_state / fill_ledger
5. 等待 session READY
6. 撤销 persisted open orders
7. 如果 ORS/SDK 提供 client-scoped order recovery，补齐停机期间的订单终态/成交；否则 fail closed
8. 策略状态自洽后 arm
9. 启动策略 tick
```

没有：

```text
PositionSnapshot baseline
sum(strategy positions) == account net
账户持仓对账
```

恢复规则：

```text
有持久化状态：恢复 PositionBook + open orders
无持久化状态：要求显式 initialPosition，否则 fail closed
有 open order 但无法恢复终态/成交：fail closed，只允许撤单/人工处理
```

`client-scoped order recovery` 是 TradeBot 自己的订单恢复，不是 CTP 账户信息。  
v1 不实现自动 recovery：如果 ORS/SDK 暂不提供，有 open order 的重启必须 fail closed，只允许撤单/人工处理，并记录 runbook。

## 15. 扩展点

新增策略只实现：

```text
Strategy
```

策略内部的 signal/planning/risk/position 逻辑放在 `Strategy` 实现里；共享的 `StrategyRisk` / `PositionBook` 由 `StrategyRuntime` 提供。只有两个策略真的共用时，才提升为共享组件。

不需要改：

```text
AccessClient
MarketDataRouter
OrderRouter
OrderManager
FillLedger
AuditSink
```

新增策略的示例：

### PairArb

```text
PairArbStrategy
  PairSpreadModel
  PairSignalPolicy
  PairExecutionPlanner
  PairRiskPolicy
  LegState A/B
```

### MarketMaker

```text
MarketMakerStrategy
  QuoteModel
  InventoryPolicy
  QuotePlanner
  MMExecutionPlanner
  MMRiskPolicy
```

### 其他策略

```text
ButterflyStrategy
OptionManager
TrendStrategy
...
```

都输出共同的 `OrderIntent`，由自己的 `StrategyRuntime` 记账。

## 16. 审计和可观测性

每个事件至少带：

```text
botId
accountLabel
strategyId
decisionId
groupId
legId
clientOrderId
orderId
eventSequence
timestamp
```

`accountLabel` 只用于 TradeBot 归属/日志，不是 CTP 账户。

审计记录：

```text
MarketData -> Decision -> OrderIntent -> ExecutionReport -> Position -> PnL
```

第三方能回答：

```text
为什么这个策略报价
为什么这个腿被保护
对冲是否完成
当前策略敞口是多少
盈亏来自哪里
```

账户级订单、账户持仓、账户资金、账户 PnL 由 ORS/运维查询，不在 TradeBot 审计链内。

## 17. 实施阶段

### 阶段 1：共享核心

```text
EventLoop
AccessClient
MarketDataRouter
OrderRouter
Strategy / StrategyRuntime
OrderManager / FillLedger / PositionBook
StrategyRisk
Audit
```

### 阶段 2：PairArb 验证

```text
PairArbStrategy（首个目标策略）
```

验证：

```text
同一 ORS 实例
同一 AccessClient
不同 strategyId
不同 clientOrderId 路由
不同策略仓位
不同策略 PnL
```

不验证账户持仓对账。

### 阶段 3：MarketMakerStrategy

用它验证共享执行层和策略隔离。

### 阶段 4：多 ORS / 多进程

只有出现多个 ORS 实例时才做。

## 18. 明确不做

```text
不在第一版做控制面 UI
不做 AccountRuntime
不做 ExecutionSession
不做 BotSupervisor
不做一策略一进程
不做同 ORS 实例多进程写订单
不做账户持仓/资金/保证金/账户 PnL/账户风险/账户对账
不做多账户同进程
不让策略直接访问 AccessClient
不让所有策略共用一个全局 order/position map
不把 PairArb 的信号抽象强行套到 MarketMaker
```

## 19. Review 重点

请重点 review：

1. `TradeBotApp` / `AccessClient` / `OrderRouter` / `StrategyRuntime` 的边界是否足够。
2. 共享 `AccessClient`、隔离 `OrderManager` 是否能满足多策略。
3. `OrderIntent` 的字段是否足够支持 PairArb、MM 和未来策略。
4. `Dependency` 是否能表达“先报价、后对冲”和“双边独立报价”。
5. 策略仓位和账户事实是否已经彻底分离。
6. `StrategyRisk` 和 ORS RMS 的权限边界。
7. 单线程事件循环下，N 个策略的隔离和延迟是否可接受。
8. 一进程一 ORS 的拆分边界。
9. `FillLedger` 的幂等键是否足够。
10. 无账户快照时的启动/恢复是否可接受。

## 20. 来源

```text
tb_origin
  main/main.cpp
  main/CommonClient.cpp
  Strategies/ExecutionStrategy.cpp
  Strategies/PairwiseArbStrategy.cpp
  Strategies/include/ExecutionStrategyStructs.h

quantlink-fasttrade
  docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md

quantlink-venue-contract
  docs/contract-fields.md
  abi/sbe/quantlink-fin-sbe.xml

公开实现参考
  QuantConnect LEAN BasePairsTradingAlphaModel
  QuantConnect Algorithm Framework
  NautilusTrader PairTrading demo
  Hummingbot stat_arb / arbitrage_executor
  ArbitrageLab hedge ratio / spread research
```
