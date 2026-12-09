# 009 TradeBot 策略架构（v4）

- 状态：定稿（2026-12-06 评审通过）；2026-12-07 评审：线程模型（P2）与 READY 门禁（P3）待修订
- 日期：2026-12-06
- 范围：TradeBot 多策略组合、事件循环、订单路由、策略 SPI、账本所有权
- 依据：`001`、`007`、`权威/ref/002`（原 `008`，已归档）、`010`，以及 `tb_origin` 的 `ExecutionStrategy` / `PairwiseArbStrategy`
- 不包含：具体策略公式、实现代码、排期

## 1. 结论

每个策略实例自己拥有订单、成交、仓位和 PnL；`TradeBotApp` 只做组合根、事件循环、共享端口和路由，不再持有第二份账本。

```text
TradeBotApp
├─ AccessClient
├─ MarketDataRouter
├─ OrderRouter
├─ FactOutbox
├─ Clock
└─ Map<StrategyId, Strategy>
   ├─ PairArbStrategy
   │  ├─ 两腿订单/成交/仓位/PnL
   │  └─ 策略状态机
   └─ MarketMakerStrategy
```

## 2. 设计决策

| # | 决策 | 理由 |
|---|---|---|
| D1 | 策略实例是订单/成交/仓位/PnL 的唯一写者 | 腿间决策和账本必须在同一个事件边界内完成 |
| D2 | `TradeBotApp` 只做组合根和事件循环 | 避免应用层再维护一份策略状态 |
| D3 | `OrderRouter` 只做 `clientOrderId -> strategyId` 路由 | 订单归属只在路由层，不在账本层 |
| D4 | 策略通过 `ExecutionCommandGateway` 发单/撤单 | 执行机制隔离，策略不直接依赖 AccessClient |
| D5 | 策略入口是事件回调 | 策略自己记账，事件处理直接更新账本 |
| D6 | 成交幂等依赖事件唯一 ID | `clientOrderId` 只标识订单，不能标识每一笔成交 |
| D7 | 策略停止时用 `StateSnapshotStore` 交接状态 | `daily_init` 不是可丢审计日志 |

## 3. 边界

### 3.1 TradeBotApp

负责：

```text
创建 AccessClient / MarketDataRouter / OrderRouter / FactOutbox
创建策略实例并注入 ExecutionCommandGateway
把行情/回报/定时/控制事件分发给对应策略
隔离单个策略异常
```

**线程模型（以 SDK 现状为准）**：回调运行在 SDK 自建的 `ors-sdk-poll` 线程上（`OrsClient.java:69`），`AccessClient` 没有 `poll()` 方法，`TradeBotApp` 也**不自己建 poll 循环**。`AccessListener` 的契约是"回调不得阻塞"（`AccessListener.java:9`）。

因此：

- 策略回调、发单、记账都在 poll 线程上同步执行；
- 任何阻塞（等待 DB、等待文件、背压下的 `submitNewOrder`）都会冻结行情与回报；
- 若将来需要"单线程策略循环"，只能在 poll 线程里做非阻塞入队，由独立线程消费——这属于 P2，不在当前 SPI 内。

不负责：

```text
订单状态
成交入账
仓位
PnL
策略私有状态
```

### 3.2 AccessClient

共享的 ORS/Aeron 接入层：

```text
连接、登录、会话状态
发送 OrderIntent
接收 ExecutionEvent
接收 MarketDataEvent
```

`AccessClient` 不判断订单属于哪条腿，也不维护策略账本。

**回报归属过滤**：SDK 支持两种模式，语义对齐权威的 `RESPONSE_FILTER_TYPE`（`hftbase/Connector/include/connectorconfig.h:37-41`）：

| 模式 | 接受的回报 | 用途 |
|---|---|---|
| `ACCOUNT`（默认） | 该账户的全部回报，包括 `orderId` 里带**上一进程 clientId** 的 | 对齐权威 live 配置（`sample.live.cfg:12`）；同日重启后旧单成交仍然可见 |
| `CLIENT_ID` | 只接受本进程 clientId 的回报 | 同账户多客户端时隔离；重启后旧单不可见 |

未知 `orderId` 的回报进入 orphan（§3.4），不猜归属。`ACCOUNT` 模式是默认值，因为本设计限定"一个账户 = 一个 ORS = 一个 TradeBot 进程"。

### 3.3 MarketDataRouter

把 SDK 的 `MarketDataEvent` 按 `InstrumentId` 或 `symbol` 分发给订阅该合约的策略。  
行情事件本身不包含策略语义。

### 3.4 OrderRouter

只维护：

```text
clientOrderId -> strategyId
```

规则：

- `clientOrderId` 必须在发送前注册；
- 未知 `clientOrderId` 的回报不猜测归属，记 orphan + 告警；
- `OrderRouter` 不修改订单状态、不更新仓位、不计算 PnL。

### 3.5 Strategy

策略负责：

```text
自己的订单状态机
自己的成交账本
自己的仓位和 PnL
自己的策略状态机
自己的风险判断
```

策略不直接访问：

```text
AccessClient
CTP 账户
其他策略的订单/仓位
全局当前策略
```

## 4. Strategy SPI

```java
interface Strategy {
    StrategyId id();

    void onStart(StrategyStartContext ctx);
    void onMarketData(MarketDataEvent event);
    void onExecutionEvent(ExecutionEvent event);
    void onTimer(TimerEvent event);
    void onControl(ControlEvent event);

    StrategyHealth health();
}

// StrategyHealth 是共享类型：通用字段（phase/stopStage/lastEventAt/lastError/
// duplicateFillCount/orphanFillCount/auditBehind）在本文定义；策略私有字段
// 由具体策略扩展（PairArb 见 010 §8.2），不允许各策略另造一套。
```

策略在自己的事件处理中更新账本，并通过 `ExecutionCommandGateway` 发单/撤单。

## 5. StrategyStartContext

```java
record StrategyStartContext(
        StrategyId strategyId,
        DailySnapshot dailySnapshot,
        SessionState session,
        LocalDate tradingDay,
        Instant startedAt) {}
```

`dailySnapshot` 只包含启动恢复所需的策略状态，由策略自己应用。  
`onStart` 一个交易日只应用一次，幂等键为 `(strategyId, tradingDay)`。

## 6. MarketDataEvent

直接使用 SDK 类型：

```java
com.quantlink.ors.sdk.MarketDataEvent
```

依赖字段：

```text
symbol
sequence
exchangeTimestamp / localTimestamp
validBids / validAsks
bids: List<PriceLevel>
asks: List<PriceLevel>
```

- `bids/asks` 是固定槽位；`validBids/validAsks` 表示有效前缀；
- 不保证尾部为空，不能把 `bids.size()` 当有效档数；
- `symbol` 到策略腿的映射由策略配置完成；
- 订单回报和行情回报是不同的类型，不能混用。

## 7. OrderIntent

`OrderIntent` 是共享下单语言：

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
        OrderDuration duration,
        Dependency dependency,
        String decisionId,
        String reason) {}
```

规则：

- `OrderType` 使用 contract 的 `LIMIT / MARKET`；
- IOC 使用 `OrderDuration.IOC`，不要造 `OrderType.IOC`；
- `Offset` 只作审计意图，不驱动开平：公司 ORS 用自身持仓推导 Open/Close/CloseToday（`orsChina src/ORSServer.cpp:488-540`），`tb_origin` 的 C++ 侧也从不设置 `PosDirection`。`FLAT` 的语义是"请求把策略净仓打到 0"，由策略侧做净值校验；
- `OrderIntent` 不包含 `clientOrderId`，由执行适配器分配；
- `Dependency` 只用于审计关联，不驱动执行等待。

类型来源（避免各处自造）：

```text
InstrumentId      contract 的 symbol + exchange 组合
LegId             strategy 内部枚举：LEG_A / LEG_B
OrderPurpose      QUOTE_LEG_A / HEDGE_LEG_B / FLAT
Side / OrderType / OrderDuration / PositionDirection   一律用 contract 枚举
Offset            语义等价 PositionDirection；仅审计，不驱动开平（010 §5.3）
```

## 8. ExecutionCommandGateway

```java
interface ExecutionCommandGateway {
    CommandOutcome submit(OrderIntent intent);
    CommandOutcome cancel(OrderRef ref);
}

/** 撤单需要 symbol/exchangeType/side/account，只有 id 构造不出 OrsCancelRequest。 */
record OrderRef(ClientOrderId id, InstrumentId instrument, Side side,
                PositionDirection direction, long filledQty) {}

sealed interface CommandOutcome {
    record Sent(ClientOrderId id) implements CommandOutcome {}     // 已交给 Aeron 并被接受
    record Queued(ClientOrderId id) implements CommandOutcome {}   // 背压，已入 SDK 出站队列
    record NotSent(String reason, boolean retryable) implements CommandOutcome {}
}
```

规则：

- `submit` 分配 `clientOrderId`；
- 发送前注册到 `OrderRouter`；
- `Sent` **保持原义**：本次调用内已交给 Aeron 且被接受发布；它不等于 ACK；
- `Queued` 是新增状态，不是 `Sent` 的同义词：传输层背压时帧已进入 **SDK 出站队列**，由 poll 迭代发布；调用方不得把 `Queued` 当成"已发出"；
- 队列属于 SDK 传输层（`OutboundQueue` + `OutboundDrainer`），策略层不感知队列、不参与重试；队列满时返回 `NotSent(retryable=false)`；
- 出站队列的排空在 poll 循环里做，单次迭代有批上限，保证行情处理不被发送饿死；
- 这层队列是权威 SHM 请求队列的对应物：权威的 `MultiWriterMultiReaderShmQueue` 的 `isFull()` 恒为 `false`、`enqueue` 只管 `head.fetch_add` + `memcpy`，溢出就覆盖（`hftbase/Ipc/include/multiwritermultireadershmqueue.h:118-130`、`:250-253`），所以 TradeBot 的发送调用永远不阻塞、也可能**静默丢单**。本设计保留"不阻塞"，但把"静默覆盖"换成"有界队列 + 显式 `REJECTED`"，让丢单可观测；
- `NotSent` 表示本地/传输失败，订单未发出；
- `cancel` 必须带 `OrderRef`：SDK 的 `OrsCancelRequest` 需要 `symbol/exchangeType/side`（`OrsCancelRequest.java:8-20`），只有 `clientOrderId` 无法构造；
- 执行适配器不修改策略账本。

## 9. ExecutionEvent

`ExecutionEvent` 是从 ORS 进入策略的回报事件：

```java
sealed interface ExecutionEvent {
    UUID eventId();

    record Ack(
            UUID eventId, ClientOrderId id, Instant at) implements ExecutionEvent {}

    record Fill(
            UUID eventId, ClientOrderId id,
            long qty, double price, Instant at) implements ExecutionEvent {}

    record Canceled(
            UUID eventId, ClientOrderId id, Instant at) implements ExecutionEvent {}

    // quantity 来自撤单回报的 Quantity，撤单拒绝按全成补记时需要（010 §6.6）
    record CancelRejected(
            UUID eventId, ClientOrderId id, long quantity,
            long errorCode, String errorMessage, Instant at) implements ExecutionEvent {}

    record Rejected(
            UUID eventId, ClientOrderId id,
            long errorCode, String errorMessage, Instant at) implements ExecutionEvent {}

    record Expired(
            UUID eventId, ClientOrderId id, Instant at) implements ExecutionEvent {}
}
```

`eventId` 是 ORS 在创建执行事件时生成一次的 UUIDv7，用于：

```text
成交幂等
迟到回报去重
审计关联
```

规则：

- 同一事件重发必须复用同一个 `eventId`；
- ORS 不能每次重发重新生成 UUIDv7；
- `FillKey = eventId`；
- `clientOrderId` 只标识订单，不能作为成交级幂等键。

`OrsResponse.eventId` 和 SDK `OrsResponseEvent.eventId` 已定义，类型为 UUIDv7。

`errorMessage` 不是 SDK 字段：`OrsResponseEvent` 只有 `errorCode`（`OrsResponseEvent.java:9-22`），wire 也没有 `Reason`。所有 `errorMessage` 一律 `ErrorCodes.describe(errorCode)`——这张表就是权威 `getErrorCodeDesciption()`（`errorcodes.h:106`）加 CTP 厂商 `error.xml` 的本地副本（ORS/RMS 64 + CTP 280）。不允许在适配器里临时拼字符串；未收录的码返回 `unknown error code N`。

`Fill` 与 `CancelRejected` 的形状以 010 §8.1 为准（PairArb 的实际需求），两份文档必须逐字段一致。

## 10. 订单生命周期

```text
SUBMITTING
  -> ACKED
  -> PARTIALLY_FILLED
  -> FILLED

ACKED / PARTIALLY_FILLED
  -> CANCEL_PENDING
  -> CANCELED
  -> ACKED / PARTIALLY_FILLED   // 撤单拒绝

SUBMITTING / ACKED
  -> REJECTED / EXPIRED
```

规则：

- 终态订单的状态不可变；
- 终态订单收到迟到成交，成交事实仍必须进入 `FillLedger/Position/PnL`，不能只记审计；
- 成交数量不得超过订单量；
- 同一 `eventId` 的成交只能入账一次；
- 撤单拒绝回到撤单前状态，不新增稳定状态；
- `CANCEL_PENDING` 期间的部分成交保持 `CANCEL_PENDING`，全成才 `FILLED`；
- `FROZEN`、`MODIFY_*` 当前不支持，收到即 `FAILED` 并告警。

## 11. 风控与 PnL

风控和 PnL 都由策略自己负责：

```text
策略级风险检查
策略级 PnL
策略级仓位
策略级每日交接
```

共享的 `StrategyRisk` 只作为可选工具，不拥有状态、不替策略记账。  
`daily_init` 的字段、读入、写出和 `StateSnapshotStore` 由具体策略定义；PairArb 见 010。

## 12. 多策略

```text
一个进程 = 一个 TradeBotApp
一个 TradeBotApp 复用 SDK 的 ors-sdk-poll 线程作为唯一回调线程
N 个策略串行跑在这条线程上
```

- N 个策略不共享订单、成交、仓位、PnL；
- 共享 `AccessClient`、`MarketDataRouter`、`OrderRouter`、`FactOutbox`、`Clock`；
- 单个策略抛异常时，`TradeBotApp` 标记该策略 `FAILED` 并停止它，其他策略继续；
- 这是异常隔离，不是 JVM 级故障隔离。

## 13. 与 tb_origin 的对应

| tb_origin | 本设计 |
|---|---|
| `m_orderIDStrategyMap` | `OrderRouter` |
| `ExecutionStrategy` 账本 | 策略自己的 `Order/Fill/Position/Pnl` |
| `m_netpos` / `m_netPNL` | 策略 `Position` / `PnlBook` |
| `m_pnl` / `m_maxPNL` | 策略级 `Carry` |
| `daily_init` | 策略 `DailySnapshot` |
| `SaveMatrix2` | 策略 `StateSnapshotStore` |
| `m_simConfig` / 全局指针 | 构造注入的配置 |
| 多策略全局状态 | 每策略独立实例 |

实现采用组合和构造注入；配置、账本和状态都由策略实例持有。

## 14. 实施顺序

0. 契约冻结：`ExecutionEvent`（含 `CancelRejected.quantity`、`errorMessage` 映射）与 `OrderRef`；同时补 P1（SDK 畸形帧）与 P3（SessionEvent 或删 READY gate）。
1. 共享层：`AccessClient`、`MarketDataRouter`、`OrderRouter`、`ExecutionCommandGateway`。
2. `Strategy` SPI 和 `StrategyStartContext`。
4. PairArb 策略账本和状态机（见 010）。
5. 多策略组合和异常隔离。
6. 回放/重连/迟到回报测试。

## 15. Review 重点

1. `Strategy` 的事件回调和账本所有权是否完整。
2. `ExecutionEvent.eventId` 的 contract/SDK 来源。
3. 迟到成交在终态订单上的反向/修正路径。
4. `Offset` 仅审计意图、不驱动开平；`FLAT` 的净值校验是否覆盖 leg A/leg B 两侧。
5. `OrderRouter` 注册时机和 orphan 处理。
6. `daily_init` 的读模型/写模型是否只有一个。
