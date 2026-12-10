# 010 PairArbStrategy Java 设计

- 状态：定稿（2026-12-06 评审通过）；2026-12-07 独立评审发现 7 项阻断，按 `plans/2026-12-07-tradebot-revision.md` 修订中
- 日期：2026-12-05
- 范围：PairArb 的领域状态、两腿账本、订单状态机、停止流程、`daily_init` 交接
- 依据：`001`、`007`、`权威/ref/002`（原 `008`，已归档）、`009`，以及 `tb_origin` 的 `PairwiseArbStrategy` / `ExecutionStrategy`
- 不包含：实现代码、排期、MarketMaker、Local Agent 存储表、共享 SPI 的修订

## 1. 结论

`PairArbStrategy` 是唯一的状态边界。它直接持有两条腿、价差状态和策略级 PnL，不经过第二个“单腿边界”。

```text
PairArbStrategy
├─ PairArbConfig
├─ Leg legA
│  ├─ LegId
│  ├─ InstrumentSpec
│  ├─ MarketDataEvent latestMarket
│  ├─ MarketDataEvent previousMarket
│  └─ LegLedger
│     ├─ OrderBook -> Order
│     ├─ LegFillLedger -> Fill
│     ├─ Position
│     └─ PnlBook
├─ Leg legB（结构同 legA）
├─ SpreadState
├─ Phase / StopStage
├─ Carry
└─ 端口：ExecutionCommandGateway / StateSnapshotStore / FactOutbox / Clock
```

领域对象中只有 `PairArbStrategy` 对外可见；配置和事件是共享类型。`Leg`、`LegLedger`、`Order`、`OrderBook`、`Position`、`PnlBook`、`SpreadState` 都是包级私有。

对象是否保留，只看它是否有状态、行为、不变量和消费者；不按术语分层。

## 2. 设计原则

1. **一个状态边界**
   一个行情/回报回调内，订单、成交、仓位、PnL、敞口一次更新完；不为单腿再划第二个事务边界。

2. **先落本地状态，再调用外部端口**
   `Order` 先进入 `SUBMITTING`，再调用 `ExecutionCommandGateway`；发送失败不回滚本地账本。

3. **只保留有行为的对象**
   没有独立行为、没有生命周期、没有消费者的容器不建类。

4. **共享类型不重复造**
   `OrderIntent`、`MarketDataEvent`、`ExecutionEvent`、`OrderRouter` 属于 009/contract 的共享语言；010 只说明 PairArb 需要什么，不另起一套名字。

5. **失败关闭**
   缺 `daily_init`、行情无效、未知成交、快照写失败，都进入 `FAILED` 或停止新单，不猜。

## 3. 状态边界和不变量

### 3.1 唯一写者

`PairArbStrategy` 是两腿状态的唯一写者。外部只能通过它的入口方法提交事件，不能拿到可变 `Leg`、`Order`、`Position` 直接修改。

```text
行情 -> PairArbStrategy
回报 -> PairArbStrategy
定时 -> PairArbStrategy
控制 -> PairArbStrategy

PairArbStrategy -> LegLedger -> Order / Fill / Position / PnlBook
PairArbStrategy -> ExecutionCommandGateway
```

`LegLedger` 的 `Order`/`Position`/`PnlBook` 修改方法全部包级私有。对外只提供只读快照：

```java
OrderView / PnlSnapshot / StrategyHealth
```

### 3.2 不变量

| # | 不变量 | 违反时 |
|---|---|---|
| I1 | 一笔订单的累计成交量不得超过下单量 | 拒绝该成交，记异常，策略 `FAILED` |
| I2 | 同一成交事件只能入账一次 | 重复事件计数，不重复更新仓位/PnL |
| I3 | 订单成交、`LegFillLedger`、`Position`、`PnlBook` 必须同一次更新 | 不允许只更新其中一部分 |
| I4 | 净仓为 0 时均价必须为 0；净仓非 0 时均价与净仓同号（`sign(avgPrice) == sign(netQty)`） | 恢复或成交后校验失败，`FAILED` |
| I5 | 策略净 PnL = `carry + legA.net + legB.net` | `carry` 只在策略级，不进入任何一腿的 `realized` |
| I6 | 终态订单的状态不可再变，但迟到成交事实必须入账 | 迟到成交更新 Fill/Position/PnL；订单状态保持终态 |
| I7 | 停止快照前，两腿所有订单必须终态 | 未终态则继续撤单/等待，超时 `FAILED` |
| I8 | `daily_init` 一个交易日只应用一次 | 重复启动不重读，幂等键为 `(strategyId, tradingDay)` |
| I9 | 快照必须能写回旧格式并被下一日读回同样状态 | round-trip 测试失败则不得上线 |
| I10 | 未知 `clientOrderId` 的成交不得猜测归属 | 记 orphan，告警，不入账 |
| I11 | 报价周期由**任一腿 tick** 触发；`spread.current/ewma`、`AVG_SPREAD_AWAY`、收盘检查只在 **leg A tick** 更新 | 违反会导致 leg B 单边移动时挂单价格不更新，或 spread 被 leg B 污染 |
| I12 | IOC 对冲单不可撤；每个报价周期末把 `hedgeRepeat` 清零并评估一次对冲 | 对 IOC 撤单会与成交赛跑并产生撤单拒绝（权威没有的行为） |

## 4. 最小对象模型

| 对象 | 职责 | 可见性 |
|---|---|---|
| `PairArbStrategy` | 状态机、事件编排、停止收敛、策略级 PnL、端口调用 | public |
| `Leg` | 固定腿槽位：身份、合约、最新行情、账本引用 | package-private |
| `LegLedger` | 单腿订单+成交+仓位+PnL 的原子更新 | package-private |
| `Order` | 唯一有生命周期的订单状态机 | package-private |
| `OrderBook` | `Map<ClientOrderId, Order>`，查询用循环 | package-private |
| `LegFillLedger` | 成交事实、幂等、按单查询 | package-private |
| `Position` | 净仓、均价、平仓已实现增量 | package-private |
| `PnlBook` | 单腿已实现/未实现/费用/净额 | package-private |
| `SpreadState` | 当前价差、EWMA、外部偏移 | package-private |
| `QuotePolicy` | leg A 挂/撤的纯决策 | package-private |
| `HedgePolicy` | leg B 对冲的纯决策 | package-private |
| `RiskPolicy` | 数据质量、偏离、拒绝数、时段、持仓上限 | package-private |

`LegLedger` 是策略内部组件，不是第二个事务边界；它的所有修改方法都由 `PairArbStrategy` 调用。

`OrderBook` 只做 `Map<ClientOrderId, Order>` 查询。PnL 公式直接放在 `Position` / `PnlBook`；`OrderSizer`、深度价、时段判断作为私有方法，不单独建服务。

### 4.1 配置

```java
record InstrumentSpec(
        InstrumentId id,
        String symbol,
        String exchange,
        String legacyBaseName,
        double tickSize,
        long lotSize,
        boolean sendInLots,
        double multiplier,
        FeeSchedule fees) {}

record PairArbConfig(
        InstrumentSpec legA,
        InstrumentSpec legB,
        QuoteParams quote,
        HedgeParams hedge,
        RiskParams risk,
        SessionParams session) {}
```

```java
record FeeSchedule(
        double buyValueRate,
        double sellValueRate,
        double buyPerContract,
        double sellPerContract,
        boolean perYield) {}
```

`PairArbConfig` 是 `InstrumentSpec` 的唯一所有者；`Leg` 共享同一个不可变实例，不复制字段。

| 参数组 | 至少包含 |
|---|---|
| `QuoteParams` | `alpha`、`beginPlace`、`longPlace`、`shortPlace`、`beginRemove`、`longRemove`、`shortRemove`、`bidSize`、`askSize`、`bidMaxSize`、`askMaxSize`、`maxSize`、`maxQuoteLevel`、`supportingOrders`、`fixSize`、`fadeTicks`、`avgSpreadAway`、`useInvisibleBook`、`useAheadPercent`、`aheadPercent`、`aheadSize` |
| `HedgeParams` | `hedgeThresholdLots`、`slop`、`maxOpenHedgeOrders`、`minInterval`；**实际阈值 = `hedgeThresholdLots * max(size, bidSize, askSize)`**（权威 `PairwiseArbStrategy.cpp:130-131`），不是裸数量 |
| `RiskParams` | `rejectLimit`、`maxDrawdown`、`staleAfter` |
| `SessionParams` | `endTime`、`endTimeAgg` |

**`STAT_DURATION_SMALL` 不设启动门禁**（2026-12-09 修正）：`SET_HIGH` 的写入者是 `GetInstrumentStats`，读取者只有 `SetLinearThresholds`（`:544-602`）与**基类** `SetThresholds`（`:640-698`）；PairArb 用的是 `Pair::SetThresholds:1260`（覆写、不调基类），也不调 `SetLinearThresholds`，所以这条分支在本策略上**不可达**，与配置无关。原设计把它当作"默认关的高量模式"并据此拒绝启动，是对一个不存在的行为设闸——门禁已从实现中删除。另外 `SET_HIGH` 的极性是"成交量**低**才用 `*_HIGH`"（`Exec.cpp:425-428`），此前写成"高成交量档"也是反的。

### 4.2 公开入口

```java
final class PairArbStrategy {
    void onStart(StrategyStartContext ctx);   // 与 009 §5 一致；snapshot/day/session 都在 ctx 里
    void onMarketData(MarketDataEvent event);
    void onExecutionEvent(ExecutionEvent event);
    void onTimer(TimerEvent event);
    void onControl(ControlEvent event);
    StrategyHealth health();
}
```

运行时适配器把 009 的事件转成这些入口；签名以 009 §4/§5 为准，010 不另立一套。  
`PairArbStrategy` 持有 `ExecutionCommandGateway`，`LegLedger` 不直接调用网关。

### 4.3 LegLedger 契约

```java
Order recordSubmit(OrderIntent intent, Instant now);
void onAck(ClientOrderId id, UUID eventId, Instant at);
void onCancelPending(ClientOrderId id, Instant at);
FillOutcome onFill(Fill fill);
void onCancelConfirmed(ClientOrderId id, Instant at);
void onCancelRejected(ClientOrderId id, long quantity, String reason, Instant at);
void onRejected(ClientOrderId id, String reason, Instant at);
void onExpired(ClientOrderId id, Instant at);
void mark(MarketDataEvent market);
void updateQueue(MarketDataEvent market);
long openQty(OrderPurpose purpose, Side side);
int openCount(OrderPurpose purpose, Side side);
boolean allTerminal();
```

`mark(MarketDataEvent)` 与 `updateQueue(MarketDataEvent)` 的语义（对应权威 `ExtraStrategy::Update:505-515`）：

| 方法 | 触发条件 | 作用 | 不做什么 |
|---|---|---|---|
| `mark(market)` | 成交后立即；或 leg A tick 触发的周期内、且该腿 `bidPx[0]`/`askPx[0]` 与上次不同 | 重算该腿未实现 PnL（§5.5 的估值公式） | 不改订单状态、不碰队列位置 |
| `updateQueue(market)` | 仅 leg A tick，且本策略在该价位有挂单 | 更新 `quantAhead/quantBehind`（§6.1.2） | 不改 PnL、不触发下单 |

**触发源的细节（易错）**：权威 `PairwiseArbStrategy::MDCallBack:863-864` 把**同一个 leg A 更新**同时喂给两条腿的 `ExtraStrategy`，而 `ExtraStrategy` 只在"**该腿自己的**最优价变化"时重算 PnL（`:504-510`）。所以：

- leg B 自己的 tick 不会触发重算（它只更新盘口，不进入策略回调）；
- 两条腿的未实现只会在 **leg A tick** 或 **成交** 时刷新；
- 我们的 `mark()` 必须复刻这个时序，否则 leg B 的 PnL 刷新频率高于权威，峰值/回撤会提前变化。

每次回调先 `mark` 再判断报价，顺序与权威"价格变了就重算 PnL"一致。

`recordSubmit` 只创建本地 `SUBMITTING` 订单，不发单；同时初始化 `quantAhead/quantBehind`：

```text
price 等于对应盘口档价 -> quantAhead = 该档可见数量
否则 -> quantAhead = 0
quantBehind = 0
```

`PairArbStrategy` 先调用 `recordSubmit`，再调用网关；网关返回 `NotSent` 时把订单标记为本地拒绝。

## 5. 关键类型

### 5.1 行情输入

直接使用 SDK 的 `MarketDataEvent`：

```java
com.quantlink.ors.sdk.MarketDataEvent
```

不另造同义类型。PairArb 依赖：

```text
symbol
sequence
reportSequence
exchangeTimestamp / localTimestamp
validBids / validAsks
updateType（当前 ORS 不填充，见 §6.1.2）

bids: List<PriceLevel>
asks: List<PriceLevel>
```

`PriceLevel` 至少包含 `price`、`quantity`。  
`symbol` 通过 `InstrumentSpec.symbol` 映射到 leg A 或 leg B。

SDK 固定解码 20 个槽位；`validBids/validAsks` 是有效前缀，尾部不保证为 0，可能是上一次的旧值。深度计算必须使用 `validBids/validAsks`，不要用 `bids.size()` 判断有效档数。

**`validBids/validAsks` 的越界校验由 SDK 负责，不在策略层**：`MarketDataEvent` 的紧凑构造器已经校验 `0 <= validBids <= bids.size()` 并抛 `IllegalArgumentException`（`MarketDataEvent.java:35-44`），策略永远收不到非法事件。当前 SDK 的 `pollLoop` 把整个 `while` 包在一个 `catch` 里（`OrsClient.java:186-213`），一帧畸形行情会**终止整条 poll 线程**——这是 P1 要修的平台缺陷，不是策略能兜住的。

因此策略只做「语义有效性」检查（价格、深度、时间戳），不做结构校验：

```text
bidPx[0] <= 0 或 askPx[0] <= 0        -> 本周期跳过
bidPx[0]/askPx[0] > MAX_DOUBLE_VALUE  -> 本周期跳过
leg 的 validBids/validAsks == 0        -> 该腿深度价无效（沿用 SDK 已校验的值）
```

权威数据检查：

```text
bidPx[0] <= 0 || askPx[0] <= 0        -> 无效
bidPx[0] > MAX_DOUBLE_VALUE           -> 无效
askPx[0] > MAX_DOUBLE_VALUE           -> 无效
```

`MAX_DOUBLE_VALUE = 999999999999.0`，与权威一致。

`staleAfter` 和 timer 收盘检查是可靠性增强，不是权威策略层行为；如果目标是严格行为对齐，应关闭它们或单独评审。

### 5.2 价差状态

```java
final class SpreadState {
    private double current;
    private double ewma;
    private double externalOffset;

    void updateCurrent(double midA, double midB);
    void updateEwma();
    void setExternalOffset(double offset);
    void restore(double avgPx);
    double effective();
}
```

规则：

```text
只有 leg A tick：
  spread.updateCurrent(midA, midB)

  RiskPolicy:
    if abs(current - effective) > tickSize * avgSpreadAway:
        is_valid_mkdata = false
        EXITING(SPREAD_AWAY)
        return

  spread.updateEwma()
  effective = ewma + externalOffset
```

- `mid = (bid + ask) / 2`；
- `current` 和 `ewma` 都只在 leg A tick 更新；
- leg B tick 只更新 leg B 盘口/深度价，不更新 `current/ewma`；
- 先做 `current -> AVG_SPREAD_AWAY` 检查，再更新 EWMA，顺序与权威一致；
- `effective` 只在 `ewma` 或 `externalOffset` 变化时变化；
- `restore(avgPx)` 用 `daily_init.avgPx` 作为 EWMA 种子；
- `externalOffset` 由运行时通过 `ControlEvent` 注入。

### 5.3 订单

```java
enum OrderState {
    SUBMITTING,
    ACKED,
    PARTIALLY_FILLED,
    FILLED,
    CANCEL_PENDING,
    CANCELED,
    REJECTED,
    EXPIRED
}

enum OrderPurpose { QUOTE_LEG_A, HEDGE_LEG_B, FLAT }   // FLAT 必须同时带 LegId，区分平哪条腿
enum OrderType { LIMIT, MARKET }
enum OrderDuration { DAY, IOC }
```

`Order` 字段：

```text
clientOrderId
instrument
legId
purpose
side
price
qty
filledQty
offset
type / duration
state
cancelAttempts
quantAhead
quantBehind
cancelRejectAt          // 最近一次撤单被拒的时刻；撤单退避用（§6.6）
createdAt / updatedAt / terminalAt
```

`Order` 只保留执行和账本字段。`OrderIntent.dependency` 只作为审计标签，执行层不据此建等待器。

`offset` / `PositionDirection` 只作**审计意图**，不是控制位：公司 ORS 用自己维护的合约持仓（`SetCombOffsetFlag`，`orsChina src/ORSServer.cpp:488-540`）推导 Open / Close / CloseToday，请求里的 direction 不参与决策（`tb_origin` 的 C++ 侧也从不设置 `PosDirection`）。因此：

- `QUOTE_LEG_A` / `HEDGE_LEG_B` / `FLAT` 与 `PositionDirection` 的对应关系仅用于归属与审计，不能假设"发 CLOSE 就是平仓"；
- `FLAT` 的语义是"请求把策略账本净仓打到 0"；量只要求 `qty <= |netQty|`（RMS 限额会进一步截断，§6.7），是否平净以回报后的净仓为准，未归零走有限重试（§7.1），不再在这里做 `qty == |netQty|` 的硬校验；
- 上期所的平今/平昨由 ORS 决定，策略不复刻。

终态：

```text
FILLED / CANCELED / REJECTED / EXPIRED
```

状态转移：

| 当前 | 事件 | 下一状态 | 说明 |
|---|---|---|---|
| `SUBMITTING` | ACK | `ACKED` | 正常确认 |
| `SUBMITTING` | FILL | `ACKED` -> 按成交量进入 `PARTIALLY_FILLED/FILLED` | 成交先于 ACK，隐式补 ACK |
| `SUBMITTING` | 本地/远端拒绝 | `REJECTED` | 订单未生效 |
| `ACKED` | 部分成交 | `PARTIALLY_FILLED` | 累计成交量 |
| `ACKED` / `PARTIALLY_FILLED` | 全部成交 | `FILLED` | 终态 |
| `ACKED` / `PARTIALLY_FILLED` | 发撤 | `CANCEL_PENDING` | 只有已 ACK 的单才可撤 |
| `CANCEL_PENDING` | 撤单确认 | `CANCELED` | 终态；已有部分成交也保留 |
| `CANCEL_PENDING` | 撤单拒绝 | `ACKED` 或 `PARTIALLY_FILLED` | `cancelAttempts++`，不是终态 |
| `CANCEL_PENDING` | 部分成交 | `CANCEL_PENDING` | 继续等撤单确认 |
| `CANCEL_PENDING` | 全部成交 | `FILLED` | 终态 |
| `SUBMITTING` | 超时未 ACK | `FAILED` 由策略处理 | 不发撤；等对账或人工 |

补充规则：

- `fill` 必须满足 `filledQty + qty <= order.qty`；
- 同一 `eventId` 的成交只入账一次；重复事件通过 `FillKey` 忽略；
- 终态订单收到迟到成交：订单状态不变，但成交必须进入 `LegFillLedger/Position/PnlBook`；撤单回报只记审计；
- 撤单拒绝按事件处理：回到 `ACKED` 或 `PARTIALLY_FILLED`，不新增稳定状态；
- `FROZEN`、`MODIFY_*` 当前不支持：收到即标记策略 `FAILED`，不静默忽略；
- 停止流程不撤 `SUBMITTING` 订单，先等 ACK 或超时。

### 5.4 成交和账本

```java
record Fill(
    ClientOrderId orderId,
    UUID eventId,
    long qty,
    double price,
    Instant at) {}
```

`LegFillLedger`：

```text
Map<UUID, Fill> applied
FillOutcome onFill(Fill fill)
```

`FillKey = eventId`（UUIDv7）。`eventId` 由 ORS 在创建执行事件时生成一次，同一事件重发必须复用同一个 UUIDv7；不能由策略或 SDK 重新生成。

**`eventId == null` 的处理**：契约里 `EventId` 是定长 ASCII，空串是合法编码（旧 ORS 或不生成事件的路径）。SDK 把空串解码成 `null` 而不抛异常——抛异常会让整帧被丢弃，丢一笔成交比缺一个 ID 更糟。策略层收到 `null` 时：

```text
成交（Fill）       -> 视为"无法幂等"，拒绝入账，告警，策略 FAILED
其他回报（Ack 等） -> 正常处理，但记录"缺 eventId"
```

不得用 `clientOrderId` 或自造 UUID 兜底。

**唯一例外**：撤单拒绝按全成补记的成交（§6.6）由策略合成，没有 ORS eventId。该成交使用确定性 ID：

```text
eventId = UUIDv5(strategyId + ":" + clientOrderId + ":CXLREJ")
```

确定性保证同一撤单拒绝重发两次只会入账一次。这条例外必须写进实现评审，不能被当作"策略可以自己生成 eventId"的先例。

`FillOutcome`：

```text
APPLIED   已入账
DUPLICATE 重复，不更新仓位/PnL
ORPHAN    未知订单，记事实并告警
```

成交入账顺序：

```text
1. 找 Order
2. 校验状态、数量、eventId 是否已处理
3. 更新 Order.filledQty / state
4. 写 LegFillLedger
5. Position.applyFill
6. PnlBook.applyRealized / fee
7. 更新策略 exposure / carry
8. 发事实
```

任一步失败，不能留下半更新状态。

### 5.5 仓位和 PnL

```java
final class Position {
    private long netQty;
    private double avgPrice;          // 净仓均价（展示/风控用）
    private double buyPrice;          // 买入侧累计均价（权威 m_buyPrice）
    private double sellPrice;         // 卖出侧累计均价（权威 m_sellPrice）
    private long buyQty;              // 买入侧未平量
    private long sellQty;             // 卖出侧未平量
    private double realizedAtFlat;    // 权威 m_realisedPNL（平仓已实现，毛额）

    long netQty();
    double avgPrice();
    double buyPrice();
    double sellPrice();
    RealizedDelta applyFill(Side side, long qty, double price);
}
```

买卖双侧均价不是冗余：`daily_init` 的 `px1/px2` 与 `pnl` 列都要用它（权威 `PairwiseArbStrategy.cpp:1117-1119`、`ExtraStrategy.cpp:627-636`），而 `avgPrice` 在净仓为 0 时无意义。`Position` 构造时持有 `InstrumentSpec`/`multiplier`，`applyFill` 不再每次传 multiplier。

`DailySnapshot` 相应增加 `legABuyPrice/legASellPrice/legBBuyPrice/legBSellPrice`，否则 `px1/px2` 与 `pnl` 写不出来。

成交方向：

```text
tradeSign = BUY ? +1 : -1
positionSign = sign(netQty)
```

开仓/同向加仓：

```text
q == 0 或 sign(q) == tradeSign:
  avg' = (abs(q) * avg + qty * price) / (abs(q) + qty)
  q'   = q + tradeSign * qty
```

反向减仓：

```text
closed = min(abs(q), qty)
realized += closed * (price - avg) * positionSign * multiplier
q' = q + tradeSign * closed

若 qty > closed:
  remaining = qty - closed
  q' = tradeSign * remaining
  avg' = price
```

净仓为 0 时 `avgPrice = 0`。  
开仓也计费。

费用与 PnL（与权威 `ExecutionStrategy.cpp:2062-2145` 逐项对齐，非 perYield）

权威把费用嵌在"未实现"里，不是单独减一项。字段对应：

| 权威字段 | 本设计 | 含义 |
|---|---|---|
| `m_buyValue/m_buyQty/m_buyPrice` | `buyValue/buyQty/buyPrice` | **当前周期**（自上次净仓归零以来）买入侧累计 |
| `m_buyTotalValue/m_buyTotalQty` | `buyTotalValue/buyTotalQty` | **全天**累计，平仓时重置当前周期但不清这两项 |
| `m_transValue` | `feeThisTrade` | 本笔成交的费用 |
| `m_transTotalValue` | `totalFee` | 全天累计费用，只在净仓归零时重算 |
| `m_realisedPNL` | `realizedAtFlat` | 上次净仓归零时结算的已实现（毛额） |

```text
# 1. 每笔成交后
feeThisTrade = (buyExchTx*buyValue + sellExchTx*sellValue) * multiplier
             + (buyExchContractTx*buyQty + sellExchContractTx*sellQty)

# 2. 净仓归零的那一刻
totalFee      = (buyExchTx*buyTotalValue + sellExchTx*sellTotalValue) * multiplier
              + (buyExchContractTx*buyTotalQty + sellExchContractTx*sellTotalQty)
realizedAtFlat = (sellTotalValue - buyTotalValue) * multiplier
reset: buyValue/buyQty/buyPrice、sellValue/sellQty/sellPrice、feeThisTrade = 0

# 3. 估值（每次行情/成交后）
qty = netQty > 0 ? sellQty : buyQty

unrealized = netQty > 0
    ? netQty * ((bid - buyPrice - bid*sellExchTx) * multiplier - sellExchContractTx)
    : -netQty * ((sellPrice - ask - ask*buyExchTx) * multiplier - buyExchContractTx)

unrealized += qty * (sellPrice - buyPrice) * multiplier   // 本周期已平部分的毛实现
unrealized -= feeThisTrade

gross = realizedAtFlat + unrealized
legNet = gross - totalFee
```

要点（这几条正是简化版会算错的地方）：

- **未实现里含"平仓成本"**：多头用 `bid` 估值，同时减掉 `bid*sellExchTx*multiplier` 与 `sellExchContractTx`（按 bid 平仓要付的费）；空头对称。只写 `q*(mark-avg)*mult` 会高估。
- **已实现分两处**：本周期已平部分在 `unrealized` 里（`qty*(sellPrice-buyPrice)*mult`）；跨周期已实现只在净仓归零时结算进 `realizedAtFlat`。
- **费用分两层**：`feeThisTrade` 减在 `unrealized` 里，`totalFee` 减在 `legNet` 上；两者不能重复扣。
- **净仓为 0 时**：`qty = 0`、`feeThisTrade = 0`、未实现为 0，所以 `legNet == realizedAtFlat - totalFee`，与权威一致。
- 开仓也计费；买卖费率分别计。
- **费率来源（已核对权威）**：`LoadTCost2`（`TradeBotUtils.cpp:2460-2495`，在配置解析末尾调用）：

```text
文件    /home/hft/tbdata/fee.csv（绝对路径，硬编码）
匹配    Tokens[1] == instrument
列      [2] buyExchTx  [3] sellExchTx  [4] buyExchContractTx  [5] sellExchContractTx
缺失    文件不存在或找不到该合约 -> exit(1)，整个进程退出
```

  另一份 `LoadTCost`（`../data/ExchTransCharges`，按 `exchange + type`（期权再带 `baseName`）匹配）**定义了但从未被调用**，是死代码，不要照它实现。

  本设计沿用 `fee.csv` 的文件格式与列序，路径改成可配置（新系统放 `/var/lib/quantlink/data/fee.csv`）；缺失时降级为**单策略 FAILED**而不是进程退出。

### 5.6 策略级 Carry

```java
record Carry(double pnl, double peakPnl) {}
```

按权威 `UpdateNetPnl()`（`PairwiseArbStrategy.cpp:1422-1440`）：

```text
pairNet  = carry.pnl + legA.legNet + legB.legNet
if (pairNet > carry.peakPnl) carry.peakPnl = pairNet      // 先算后比
drawdown = carry.peakPnl - pairNet                        // 正值
if (maxDrawdown > 0 && drawdown >= maxDrawdown) -> 只告警，不自动平仓
```

- `carry.pnl` ← `daily_init.pnl`，`carry.peakPnl` ← `daily_init.max_pnl`（权威 `:64-66` 同样从文件恢复）。
- 顺序固定：先更新两条腿的 `legNet`，再算 `pairNet`，再比较峰值；不能先比后算。
- 峰值只定义在 `pairNet` 上，不放进任何一腿的 `PnlBook`。权威腿里也有 `m_maxPNL`（`:2145`），但写进 `daily_init` 的是策略级 `m_maxPNL`（`PairwiseArbStrategy.cpp:1122`）。
- `drawdown` 用正数；权威腿级还维护 `m_drawdown = m_netPNL - m_maxPNL`（负数），两者不要混用。
- 回撤阈值只告警：权威在 `:1427-1437` 只发监控告警，不触发平仓。

## 6. 行为规则

### 6.1 报价：只有 leg A

leg B 不被动报价。leg B 只在对冲时发 `LIMIT + OrderDuration.IOC`。

**触发源**：报价周期由**任意一腿的 tick** 触发（`IndicatorCallBack` → `SetTargetValue` → `SendOrder`，`main.cpp:378-382`、`CommonClient.cpp:767-772`）；`spread.current/ewma`、`AVG_SPREAD_AWAY`、收盘检查只在 **leg A tick** 更新（`MDCallBack` 只对策略符号触发，`CommonClient.cpp:757-786`）。

触发还受四个条件约束（权威 `ExecutionStrategy.cpp:464-484`）：`significantUpdate`（tick 深度不深于配置档）、非 end-packet 模式、`m_simActive` + Live/Sim/LeadLag、`!m_onFlat && m_Active`。leg B 的 tick 同样满足这些条件，因此会改变 `depthBid/depthAsk` 并触发重新报价。

**周期顺序**（权威 `SendOrder:204-410`）：

```text
1. SetThresholds()：按 leg A 净仓算 place/remove
2. 遍历两腿 ordMap，对 CROSS/MATCH 调 SendCancelOrder
   —— 这段是空操作，但原因不是"所有单都是 CROSS"：
      leg A 的报价单是 STANDARD（:335/:392 传入的 ordType），根本不被这个条件选中；
      leg B 的对冲单确实是 CROSS，但 SendCancelOrder 对 CROSS 直接 return false
      （ExecutionStrategy.cpp:1767-1770）。两者叠加 = 净效果为空。
      新系统不撤 IOC 单，靠 IOC 自终结。
3. calculate_vwap_px()：算两腿深度价
4. 撤 leg A 过期 quote：判据用深度价，状态 ∈ {NEW_CONFIRM, MODIFY_CONFIRM, MODIFY_REJECT}
   （不是 ACKED/PARTIALLY_FILLED；权威部分成交仍是 NEW_CONFIRM）
5. 任一腿 bidPx[0]/askPx[0] == 0 -> 直接 return（`:275-276`）
   —— 该周期不再报价、不对冲，`m_agg_repeat` 也不清零（尾部代码没执行到）
6. 逐档报价
7. 周期末：hedgeRepeat = 0，然后调用 Hedge()（见 §6.2 路径 1）
```

**整段的门**：第 4–7 步都在 `bidPlace/bidRemove/askPlace/askRemove != -1` 之内（`:247`）。四个派生阈值任一为 -1 表示该策略未配置报价，整段跳过——**包括周期末的 `Hedge()`**。所以"周期末无条件对冲"的准确表述是"未被禁用、且未被零价早退的周期"。

深度价**取自 leg B**（权威 `calculate_vwap_px()` 里 `vwap_bid/vwap_ask` 用的是 `m_secondinstru`，`:1314-1339`），不是 leg A 自己的盘口——用错腿会让"买卖两侧同时成立"永远不出现。

leg B 的深度价不是成交量加权 VWAP，而是权威 `calculate_vwap_px()` 的语义：

```text
depthBidPrice:
  if validBids <= 0: 无效
  price = bidPx[validBids - 1] - fadeTicks * tickSize

  sum = 0
  for level = 0 .. validBids - 1:
    sum += bidQty[level]
    if sum >= fixSize:
      price = bidPx[level]
      break

depthAskPrice:
  if validAsks <= 0: 无效
  price = askPx[validAsks - 1] + fadeTicks * tickSize

  sum = 0
  for level = 0 .. validAsks - 1:
    sum += askQty[level]
    if sum >= fixSize:
      price = askPx[level]
      break
```

说明：

- 它不是成交量加权均价；
- 深度不足时用最后一档 ± `fadeTicks * tickSize`；
- `fixSize` 和 `bidQty/askQty` 必须同一单位；
- `validBids/validAsks` 为 0 时，深度价无效，不报价；
- `bidPx[i]` / `bidQty[i]` 对应 SDK `bids.get(i).price()` / `quantity()`；ask 同理；
- 队列位置和 invisible-book 改善见 §6.1.2。

```text
for level = 0 .. maxQuoteLevel - 1:
  LongSpread  = bidA[level] - depthBidPrice
  ShortSpread = askA[level] - depthAskPrice
```

`maxQuoteLevel` 默认 3，与权威 `MAX_QUOTE_LEVEL` 一致。  
leg A 的 `level` 超出 `validBids/validAsks` 时跳过该档。

先执行撤单检查：

```text
遍历 leg A 的 bid quote：
  if order.price - depthBidPrice > effective - bidRemove
     && order.state in {ACKED, PARTIALLY_FILLED}:
       cancel

遍历 leg A 的 ask quote：
  if order.price - depthAskPrice < effective + askRemove
     && order.state in {ACKED, PARTIALLY_FILLED}:
       cancel
```

再逐档报价：

```text
卖出 leg A：
  if ShortSpread > effective + askPlace:
    sellPrice = askA[level]

    if legA.netQty <= -askMaxSize:
      cancel all ask quotes
    else if askOpenCount > supportingOrders
         || askOpenQty + (-legA.netQty) >= askMaxSize:
      if no ask quote at sellPrice && sellPrice < worstAskPrice:
        cancel worstAskPrice
    else:
      qty = min(askSize, askMaxSize + legA.netQty - askOpenQty)
      if qty > 0 && no ask quote at sellPrice:
        submit sell quote

买入 leg A：
  if LongSpread < effective - bidPlace:
    buyPrice = bidA[level]

    if legA.netQty >= bidMaxSize:
      cancel all bid quotes
    else if bidOpenCount > supportingOrders
         || bidOpenQty + legA.netQty >= bidMaxSize:
      if no bid quote at buyPrice && buyPrice > worstBidPrice:
        cancel worstBidPrice
    else:
      qty = min(bidSize, bidMaxSize - legA.netQty - bidOpenQty)
      if qty > 0 && no bid quote at buyPrice:
        submit buy quote
```

约束：

- `askOpenCount/askOpenQty` 只统计 leg A 的 quote ask 单；bid 同理；
- `supportingOrders` 的比较是 `>`，不是 `>=`；
- 同价已有订单时不重复发；
- 到达方向上限时撤掉该方向全部 quote，不再追加；
- `maxQuoteLevel = 3` 时，level 0/1/2 分别独立判断和报价；
- 报价价默认使用 leg A 可见档 `bidA[level]/askA[level]`；invisible-book 改善按 §6.1.2 的 `quantAhead` 条件处理；
- 对冲在途不阻止 leg A 被动报价；leg A 只有 `QUOTE_LEG_A`（报价）和停止阶段 `FLAT`（平仓）两类单，本设计不保留 `tb_origin` 的 CROSS/MATCH 单类型；
- leg A 部分成交时，仅对冲已成交部分，剩余 quote 是否继续按仓位/价差规则处理。

### 6.1.1 库存偏斜

权威 `SetThresholds()` 使用 leg A 净仓做线性偏斜，同时影响 place 和 remove：

```text
q = legA.netQty

若两腿 sendInLots 都为 true：
  M = max(bidMaxSize, askMaxSize)      // 手
否则：
  M = maxSize * legA.lotSize           // 合约数量

若 M <= 0：配置非法

q == 0:
  bidPlace = askPlace = beginPlace
  bidRemove = askRemove = beginRemove

q > 0:
  bidPlace  = beginPlace + (longPlace - beginPlace) * q / M
  askPlace  = beginPlace - (beginPlace - shortPlace) * q / M
  bidRemove = beginRemove + (longRemove - beginRemove) * q / M
  askRemove = beginRemove - (beginRemove - shortRemove) * q / M

q < 0:
  bidPlace  = beginPlace + (beginPlace - shortPlace) * q / M
  askPlace  = beginPlace - (longPlace - beginPlace) * q / M
  bidRemove = beginRemove + (beginRemove - shortRemove) * q / M
  askRemove = beginRemove - (longRemove - beginRemove) * q / M
```

约束：

- `longPlace >= beginPlace >= shortPlace`；
- `longRemove >= beginRemove >= shortRemove`；
- `M > 0`；否则配置非法；
- `q` 与 `M` 必须同单位：`sendInLots` 时都用 lots，否则都用合约数量；
- 数量受 `BID_SIZE/ASK_SIZE`、`BID_MAX_SIZE/ASK_MAX_SIZE`、`SUPPORTING_ORDERS` 限制；
- 行情无效或 `Phase != QUOTING` 时不新增 leg A 报价。

### 6.1.2 队列位置与 invisible book

**权威里这部分是"初始化活着、更新死了"，必须拆开看**：

| 部分 | 权威行为 | 在 CTP 上 |
|---|---|---|
| **初始化** | 下单时 `m_quantAhead = (bidPx[level]==price) ? bidQty[level] : 0`（`ExecutionStrategy.cpp:1581`、`ExtraStrategy.cpp:248`） | **活的**。开仓即锁定该档可见量 |
| **动态更新** | `SetQuantAhead`（`:700-766`）依赖 `m_newPrice/m_newQuant/m_oldQuant` 与 `MDUPDTYPE_*` | **死的**。CTP 只有快照，两套 ORS 把 `updateType` 写成 `'O'`/0；且受 `USE_AHEAD_PERCENT`（默认 false）门控，PairArb 覆写 `MDCallBack` 也不调基类 |
| **价格改善** | `GetAskPrice_first`/`GetBidPrice_first`（`:1180-1198`）在 `m_bUseInvisibleBook && level>0 && 档位有空隙 && 价差仍满足 && quantAhead > lotSize` 时改善一个 tick | **活的**。`m_bUseInvisibleBook` 由命令行 `useInvisibleBook=1` 开启（默认 false，`main.cpp:525-531`） |

所以在权威的实盘路径上：`quantAhead` 是**下单时的一次性快照**，之后不再变化；改善逻辑照常可用。

本设计据此拆成两档：

```text
必做（对齐权威）：下单时按档位可见量初始化 quantAhead；实现 useInvisibleBook 的价格改善；默认关
可选（设计新增）：用前后盘口差分滚动更新 quantAhead —— 权威没有，默认关，开启后属行为偏离
```

**`updateType` 在 CTP 路径上不可用（两套 ORS 都已核对）**：

**`updateType` 在 CTP 路径上不可用（两套 ORS 都已核对）**：

| 实现 | 行为 |
|---|---|
| 公司 ORS（权威） | `g_pUpdate->m_updateType = 'O'` 在启动时设一次（`src/main.cpp:74-77`），`MdSpi` 之后从不修改（`src/MdSpi.cpp:229-241`），所以每帧都是 `'O'`（ORDER_ENTRY） |
| 新 ORS | `MarketUpdateNew marketUpdate{}`（`src/app/main.cpp:113`）值初始化为 0，`MdSpi` 同样不赋值 → 每帧都是 0 |

两套实现都**没有** `'A'/'M'/'D'/'X'` 的语义：CTP 的深度行情是**快照**，不存在逐笔增删改。`tb_origin` 里 `MDUPDTYPE_TRADE/DELETE/MODIFY` 那些分支只对 Reuters/CME 的增量源有效，本系统用不到。

另外 `m_lastTradedQuantity` 在两套 ORS 里都恒为 0（`MdSpi.cpp:234`），所以"本笔成交量"也没有直接来源，只能取 `totalTradedQuantity` 的差分。

结论：队列位置只能靠差分推断——

```text
成交增量 = totalTradedQuantity(t) - totalTradedQuantity(t-1)     // 有成交时 > 0
档位变化 = 当前档 qty - 上一帧同价档 qty                          // 判 add/delete
```

每笔 leg A quote 订单维护：

```text
quantAhead
quantBehind
```

初始化：

```text
如果 order.price == bidA[level]（或 askA[level]）：
  quantAhead = 该档可见数量
否则：
  quantAhead = 0

quantBehind = 0
```

行情更新只处理 leg A：

```text
成交（volumeDelta = totalTradedQuantity(t) - (t-1) > 0）：
  如果 lastTradedPrice == order.price 且 side 匹配：
    quantAhead = max(0, quantAhead - volumeDelta)

档位减少（diffQty = oldVisibleQty - newVisibleQty > 0）：
  按 ahead/behind 扣减（订单价位的档位量减少，说明前面有单被吃掉/撤掉）

档位增加（diffQty < 0）：
  quantBehind += abs(diffQty)
```

注意：没有 `updateType` 可依赖，`volumeDelta` 是**整个合约**的成交量，不是本档；只有在成交价恰好等于挂单价时才把它计到该订单头上。

`oldVisibleQty` 来自 `Leg` 保存的上一笔盘口；SDK 没有逐笔 oldQuant，所以用前后盘口差分。

invisible-book 价格改善：

```text
买方向：
  if useInvisibleBook
     && level > 0
     && bidA[level] < bidA[level-1] - tickSize
     && bidA[level] - legB.bid[0] + tickSize
          <= effective - beginPlace
     && 该价位已有订单
     && quantAhead > lotSize:
       price = bidA[level] + tickSize

卖方向：
  if useInvisibleBook
     && level > 0
     && askA[level] > askA[level-1] + tickSize
     && askA[level] - legB.ask[0] - tickSize
          >= effective + beginPlace
     && 该价位已有订单
     && quantAhead > lotSize:
       price = askA[level] - tickSize
```

说明：

- `quantAhead` 是聚合盘口估算，不是交易所真实逐单排队位置；
- 改善后的价格仍必须满足价差/仓位/数量约束；
- `useAheadPercent/aheadPercent/aheadSize` 用于撤单和队列质量判断，不影响上述基础价格改善条件；
- 不做 TradeID 源头去重。

### 6.2 对冲：leg B

敞口：

```text
exposure =
    legA.netQty
  + legB.netQty
  - legB.sellOpenQty
  + legB.buyOpenQty
```

对冲有**四条路径**，其中第 1 条是稳态主路径。只实现回调路径会欠对冲。

```text
路径 1（主路径）：每个报价周期末，SendOrder 尾部无条件调用 Hedge()（:407-408）
                 —— 不经过流控门、事件 check、阈值、minInterval，
                    只受"同方向在途对冲单 < 2"约束（:803/:822）

路径 2（回调路径）：ORSCallBack 里 m_Active && !m_wating_stop 时调 ShouldHedge()（:631-637）
                 0. 流控门（见下）
                 1. 早退：leg A 单在 m_totalOrderMap 且 m_status == TRADED -> 立即对冲
                    （:756-763，发生在 check 之前，不属于 check）
                 2. check 置真：任意腿的 TRADE_CONFIRM，或 leg B 的撤单拒绝（源码写的是 `CANCEL_CONFIRM`，但它是 `OrderStatus` 的 7，与 `Response_Type` 的 `CANCEL_ORDER_REJECT` 同值，`:767-775`）
                 3. check 成立后二选一：
                      |exposure| >= hedgeThresholdQty（= hedgeThresholdLots * max(size,bidSize,askSize)，默认 0） -> 对冲
                      exposure != 0 且 now - lastHedgeAt >= minInterval(10ms) -> 对冲

路径 3（停止等待）：waiting-stop 期间每笔成交后按 Exposure() 补到 0（:529-567，见 §7.1）

路径 4（deactive）：停止后再来成交时发反向单（:476-511，见 §7.1）
```

关键点：

- **路径 1 让"leg A 一成交就对冲"不需要等下一笔回报**；路径 2 处理"回报驱动的补对冲"。两者都不能省。
- **阈值与 `minInterval` 是"或"**：阈值默认 0 时 `:780` 恒真，10ms 分支基本走不到，等于"任何非零敞口立即对冲"。
- 流控门只作用于路径 2，且**同时拦住 `ShouldFlat`**（`:631-637`）：leg B 非流控报错后的平 leg A 在流控窗口内也发不出去。
- **权威的流控门有缺陷**：`m_last_flow_control_time` 声明为 `int`（`include/PairwiseArbStrategy.h:109`），却被赋 `getcurtime()` 的 uint64 纳秒值（`:628`），`+ NANOS_PER_SEC` 仍是 int 运算（`ExecutionStrategy.h:19`）。实际行为不是"1 秒窗口"，而是截断后的随机结果（多数情况恒不触发，溢出为负则恒触发直到下次流控错误）。新系统**按 1 秒语义实现**，并在文档中标注这是对权威的修正，不能写成"与权威一致"。
- 时钟源也不一致：`now` 在 Live 取 `getcurtime()`、Sim/Regress 取 `m_localTS`，而 `m_last_flow_control_time` 恒取 `getcurtime()`。新系统统一用同一个时钟。

对冲方向：

```text
exposure > 0：卖出 leg B
exposure < 0：买入 leg B
```

价格：

```text
卖：bidB - hedgeRepeat * slop * tickSize
买：askB + hedgeRepeat * slop * tickSize
```

`hedgeRepeat` 的节奏与**报价周期**绑定，不是与"方向变化/敞口归零"绑定：

- 每个报价周期末清零（权威 `SendOrder:407` 的 `m_agg_repeat = 0`）；
- 发单前**先自增再计算**（`++m_agg_repeat`，`:805`/`:824`），因此周期内第一笔是 `1 * slop`，第二笔 `2 * slop`；
- 初值为 1（`include/PairwiseArbStrategy.h:83`），但进程起来后第一个报价周期末就会清零，实际影响仅限"首周期之前由回调触发对冲"这一种情况（那时首笔是 `2 * slop`）；
- `HandleSquareON` 把 `hedgeRepeat` 置 1（`:1024`），但下一次 `SendOrder` 又清零（`:407`）——所以"恢复后首笔 2 档"只在 SQON 之后、下一个报价周期之前由回报路径触发对冲时成立，不是普遍行为。

对冲单使用 `LIMIT + OrderDuration.IOC`。正常节奏下每周期最多一笔在途对冲（周期开头先撤，见 §6.1）。

部分成交：

- leg A 部分成交时，只对冲已成交部分；
- 不等待 leg A 全部成交才处理；
- 剩余 leg A 订单继续按报价/仓位规则保留；对冲只处理已成交部分。

### 6.3 风控

| 检查 | 动作 |
|---|---|
| bid/ask <= 0、非有限、> `MAX_DOUBLE_VALUE` | 暂停报价；不新增对冲；数据恢复后重新评估 |
| `validBids == 0` 或 `validAsks == 0` | 深度价无效；暂停报价/对冲 |
| `abs(current - effective) > tickSize * avgSpreadAway` | `is_valid_mkdata = false`；进入 `EXITING`，`StopReason.SPREAD_AWAY` |
| 拒绝次数 > `rejectLimit`（默认 200） | 进入 `EXITING`，`StopReason.RISK` |
| leg B 非流控错误 | 进入 `EXITING`，`StopReason.LEG2_REJECT`，平 leg A |
| 流控错误 | 记录 `flowControlUntil`；期间不新增对冲**且不发平仓单**（同一门也拦 `ShouldFlat`）；到期恢复 |
| 收盘前 3 分钟 | 撤全部未成交单；**无挂单**且净仓 = 0 -> 直接收尾；净仓 ≠ 0 -> `m_Active=false` 停报价、留敞口，累计 10 次后强制收尾并告警 `strategy pos uneven`（`:982-1019`） |
| 收盘前 1 分钟 | 强制进入 `EXITING`，`StopReason.END_OF_DAY`（`HandleSquareoffNow`：撤单 + 保存，不补敞口） |
| 最大回撤 | 只告警，不自动平仓；是否停止由配置决定 |

`RiskPolicy` 只做纯判断，返回 `ALLOW / PAUSE / EXIT / FAIL`。  
`is_valid_mkdata`、`flowControlUntil`、`hedgeRepeat`、`lastHedgeAt`、拒绝计数属于策略状态，不放进 policy。

权威一致性：

- bid/ask 正数、有限、`MAX_DOUBLE_VALUE` 检查与权威一致；
- `validBids/validAsks` 与权威深度计算一致；
- `AVG_SPREAD_AWAY` 置 `is_valid_mkdata=false` 与权威一致；
- `staleAfter` 不是权威策略层规则，是可靠性增强；
- timer 收盘检查也不是权威主路径，是防止 leg A 长时间无 tick 的增强。

`is_valid_mkdata` 只表示策略级失效（如 spread 偏离），不能拿来代替 `marketDataValid`。

**已知盲区**：`AVG_SPREAD_AWAY` 与收盘检查都只在 leg A tick 更新（§6.1）。leg B 单边卡死（停牌、换月、行情断）时，报价周期照跑、深度价照变，但价差偏离与收盘判定不会触发。必须由 `onTimer`（§6.4）兜住：leg A 无 tick 超过 `staleAfter` 时暂停报价，收盘检查走定时器而不是只依赖行情。

**收盘时刻的日期基准**：两个窗口的绝对时刻 = `tradingDay + sessionEnd - 3min` 与 `tradingDay + sessionEnd`，与权威一致（`TradeBotUtils.cpp:2681` 把 `m_endTime` 钉在 `m_currDate` 当天）。

`tradingDay` 是**交易所交易日，不是日历日**（同 §9.4）：夜盘 21:00 起属于次一交易日。两处用它：

- 收盘窗口的绝对时刻（本节）；
- 快照的 `forTradingDay = tradingDay + 1`（§9.4）。

`--trading-day` 显式给出时以它为准；省略时按 control 行的窗口推断——窗口的结束时刻不晚于开始时刻即跨零点的夜盘，此时若当前本地时间已过窗口开始，交易日取日历日 + 1，否则取日历日。`--bootstrap` 走同一条推断。按日历日取会让 02:30 落在过去，策略一启动就进 `EXITING`；快照也会把归属日写成错误的日历日。

窗口时刻一律按 `Asia/Shanghai` 解释（`TradingDay.SESSION_ZONE`），不依赖进程默认时区。

### 6.4 定时任务

`TimerEvent` 定义为 `record TimerEvent(Instant tickAt, Duration period)`，由运行时每 1s 投递一次，不做秒内对齐；各超时阈值来自 `SessionParams`/`RiskParams`，不硬编码。

`onTimer` 是可靠性增强，不是权威主路径；承载以下检查，不能只依赖 leg A 行情触发：

| 任务 | 周期/条件 | 动作 |
|---|---|---|
| 收盘检查 | 1 秒 | 3 分钟撤报价；1 分钟进入 `EXITING` |
| 提交超时 | 1 秒 | `SUBMITTING` 超过阈值 -> `FAILED`，等对账 |
| 撤单超时 | 1 秒 | `CANCEL_PENDING` 超时 -> 重发或 `FAILED`；**重发前必须检查撤单退避**（权威 `CANCELREQ_PAUSE`，`ExecutionStrategy.cpp:1772-1778`：同一单撤单被拒后在窗口内不再重发），否则会形成撤单风暴 |
| 对冲超时 | 1 秒 | `HEDGING` 无进展 -> 重试或 `EXITING` |
| 快照重试 | 停止阶段 | 有限重试；耗尽 -> `FAILED` |

### 6.5 控制事件

`onControl` 支持：

```text
Stop(reason)               -> EXITING（等价权威 SIGTSTP/TERM）
Resume()                   -> STOPPED/HOLDING 恢复报价（等价权威 SIGUSR1 -> HandleSquareON）
ReloadThresholds()         -> 重读 control/model/StrategyConfig 并重算 place/remove（等价 SIGUSR2）
SetExternalOffset(value)   -> 更新 SpreadState.externalOffset
ForceFlat(scope)           -> 可选：单腿/双腿强平（等价权威信号 36/37）
```

规则：

- `Stop` 进入 `EXITING`；`Resume` 只允许从 `STOPPED` 或 `HOLDING` 进入 `QUOTING`，**不重读 `daily_init`**，因为内存状态仍是最新的（权威 `HandleSquareON` 全链路无文件 IO）；`hedgeRepeat` 置 1（`PairwiseArbStrategy.cpp:1024`）。
- `Resume` 必须**同步原子重写** meta，把 `dirty` 置真（§9.4）：快照已被后续交易超越，下次启动必须人工确认。只在内存里置位等于没有——崩溃就丢了。
- `Resume` 还要处理四处权威不清的残留状态，本设计逐项定责：

| 状态 | 权威 `HandleSquareON` | 本设计 |
|---|---|---|
| `m_aggFlat` | 不清 | 保留，除非配置 `resumeClearsAggFlat=true`。它决定 `HandleSquareoff` 的吃价方向与 `SendNewOrder` 的 CROSS 标记（`ExtraStrategy.cpp:215`），清掉等于把"正在收尾"改成"正常报价" |
| `m_rmsQty` | 不清 | 保留（§6.7），`resetRmsCapOnResume` 默认 false |
| `rejectCount` | 不清（`:441/:483` 的 200 阈值仍在） | 保留；`Resume` 前若已超阈值，先告警并回 `HOLDING`，避免恢复即停 |
| 撤单退避槽位 | 不清 | **清**——退避是时间窗口语义，跨过停止没有意义 |

- `ReloadThresholds` 的权威实现只重读 `model` 文件的数值（`TradeBotUtils.cpp:2382-2426`），**不重算派生阈值**；但派生阈值本身每个报价周期都会被 `SetThresholds()` 重算（`PairwiseArbStrategy.cpp:226`），所以重载后下一周期自然生效。设计上显式重算一次，是为了让生效时点确定、可测试，而不是补一个权威缺失的行为。
- 权威在文件打不开时直接 `exit(1)`；本设计改为拒绝本次重载 + 告警 + 保留旧值，这是**刻意偏离**（一处进程退出会连带所有策略）。
- `STOPPED` 不再是终态；但 `FAILED` 仍是终态，只能人工重启。

### 6.6 撤单退避与撤单拒绝

**撤单退避**（权威 `ExecutionStrategy.cpp:1772-1781`）

权威不是按订单记录，而是**单槽位**：

```text
字段：m_lastCancelReqRejectSet(0/1)、m_lastCancelRejectOrderID、m_lastCancelRejectTime
放行：set == 0
  或  orderId != lastId
  或  (orderId == lastId && set == 1 && now - lastTime > CANCELREQ_PAUSE)
清槽：只有"同一单 + 超窗后重发"这条路径会置 set = 0（:1774-1777）
```

其他订单撤单**不清槽**，所以权威只能记住最后一单——第三个订单被拒后，第一单的抑制记录就丢了。

`CANCELREQ_PAUSE` 的单位是**毫秒**，不是秒：配置值 `atoi(value) * 1000000`（`TradeBotUtils.cpp:2878-2879`），而时钟是纳秒（`ExecutionStrategy.h:18-19` 的 `NANOS_PER_MILLI/NANOS_PER_SEC`）。配置写 `5` 等于 5ms。

**本设计按订单记录**（`Order.cancelRejectAt`），这是对权威的**刻意偏离**：权威单槽位会丢掉更早订单的抑制记录，按单记录是它的严格超集，只补抑制、不放行。三条守卫必须同时成立：

```text
1. 窗口从"收到 CancelRejected 的时刻"起算，且用严格 > 比较
2. 订单已终态（FILLED/CANCELED/REJECTED/EXPIRED）不写退避
3. EXITING 的 CANCEL 阶段豁免退避，但强制撤有限次（避免永不收敛）——这条是**设计新增**，权威没有豁免，停止时同样受退避限制
```

其余语义照权威：

```text
时点：收到 CancelRejected 即写（权威在 ProcessCancelReject 开头无条件写三个字段 :1876-1878）
      若订单已是 TRADED，权威整段跳过，连退避都不写
抑制范围内：不发撤单、不改状态、不计数（守卫包住整个函数体）
状态门：退避之外还要求 status ∈ {NEW_CONFIRM, MODIFY_CONFIRM, MODIFY_REJECT}
       CANCEL_ORDER / TRADED / NEW_ORDER 无论退避如何都不可撤
```

**检查位置必须在 `cancel()` 网关里**，不是只在"撤单超时重发"处。注意权威此处的实现与我们不同：PairArb 的撤单走 `ExtraStrategy::SendCancelOrder`（`ExtraStrategy.cpp:403`），基类 `ExecutionStrategy::SendCancelOrder` 的 CROSS 早退与退避不在这条路径上；因此"权威所有撤单都受退避控制"不成立，退避是本设计新加的约束。

**撤单拒绝按全成补记**（权威 `ExecutionStrategy.cpp:1880-1887`，开关 `m_fillOnCxlReject`，默认 false）

```text
收到 CancelRejected 且 response.Quantity == 0：
  开关开 -> 以订单价补一笔成交，告警 "TRADE ON CANCEL REJECT"
  开关关 -> 保持可撤状态，等对账
```

- 权威用的是 `m_Qty`（下单总量）：部分成交只减 `m_openQty`、不减 `m_Qty`（`:1988`、`:1572`），所以按总量补记会**多计仓位**，并把 `m_openQty` 打成负数触发 `assert(0)`（`:2113`）。
- 本设计用**剩余量** `order.qty - order.filledQty`，同时规避"重复计仓"和"负挂单量断言"。这是刻意修正，测试 34 锁定。
- 落地前提两条：
  1. `ExecutionEvent.CancelRejected` 必须带 `quantity`（§8.1）；
  2. 合成成交需要**确定性 `eventId`**（§5.4 例外）：`UUIDv5(strategyId, clientOrderId, "CXLREJ")`，同一撤单拒绝重发两次只入账一次。

### 6.7 限额拒绝与数量折半

权威 `ExecutionStrategy.cpp:1078-1091`：命中一组 RMS 错误码时，把 `m_rmsQty` 折半，之后**只有平仓单**的量被它截断（`:2437-2438`、`ExtraStrategy.cpp:604-606`）。

触发条件是与权威**同一个 `if`** 的六个错误码（不要扩大成"所有限额类"）：

```text
E_RMS_ORDER_QTY_LIMIT_BREACHED
E_RMS_ORDER_VALUE_LIMIT_BREACHED
E_RMS_TICKER_OO_LIMIT_BREACHED
E_RMS_TICKER_VALUE_LIMIT_BREACHED
E_RMS_QUANTITY_PERORDER_IN_LOTS_FIRMLEVEL
E_RMS_TOTAL_POSITION_IN_LOTS_FIRMLEVEL
```

以下错误码**不在**该分支，不要混进来：`ORDER_FREQUENCY_LIMIT`、`TOTAL_ORDERS_PER_DAY_LIMIT`、`PER_TRADE_LIMIT`、各 `STOP_LOSS_BREACHED`、`MAX_CANCEL_CONFIRMS_LIMIT`、`NET_POSITION_IN_LOTS_FIRMLEVEL`。

```text
首次：rmsQtyCap = |netQty|          （权威没有 max(1,·)；净仓为 0 时就是 0）
再次：rmsQtyCap = sendInLots ? cap / 2
                            : (cap / (2 * lotSize)) * lotSize    // 向下取整到整手
截断：仅 FLAT 单：qty = min(|netQty|, rmsQtyCap)
      报价量与 leg B 对冲量**不读** rmsQtyCap
```

`0` 的双重语义必须写清：它既是"尚未设置"的哨兵（`ExtraStrategy.cpp:605`：`cap == 0 ? |netpos| : cap`），又是折半的合法结果。因此：

- 权威在 `cap < 2 * lotSize` 时会折半到 0，下一次限额拒绝又复位到 `|netQty|`，形成"折半 / 复位"震荡；
- 本设计**定为偏离**：折半下限取 `lotSize`（不小于一手），避免平仓量在 `|netQty|` 与 0 之间跳；日志区分"复位"与"折半"；
- 运行期**从不清零**（权威只在构造时置 0，`:62`）。复位点只有两个：进程重启、或显式配置 `resetRmsCapOnResume`（默认 false）。

触发后的实际动作（权威只置标志，不发单）：

权威实际只做两件事：置 `m_aggFlat / onExit / onCancel / onFlat`（`:1083-1087`），以及把 `m_rmsQty` 折半。**它不撤单、不直接平仓**：`SetTargetValue` 因 `!m_onFlat` 门停发新单（`ExecutionStrategy.cpp:464`），仓位留在场内。

常见误读是"由 `CheckSquareoff → HandleSquareoff` 收尾"。这条路在 PairArb 里**不可达**：`CheckSquareoff` 唯一的调用点是基类 `MDCallBack:809`，而 `PairwiseArbStrategy` 覆写了 `MDCallBack`（`:839`）且没有调用基类，全文件也搜不到 `CheckSquareoff`（`ExtraStrategy` 里的调用被注释）。

因此本设计的 `EXITING(RISK)` + `FLATTEN` 是**修正权威的不可达路径**，不是"对齐权威"：

```text
1. 撤两腿全部未成交单
2. 按 min(|netQty|, rmsQtyCap) 分批平仓，净仓归零或轮次耗尽为止
3. 轮次耗尽 -> FAILED + 告警
4. 平仓单同样受 cap 截断，所以"cap 绑定时不是一次性平完"
告警只发一次（m_aggFlat == false 门控）；若 m_aggFlat 已被收盘/时限路径先置真，本次告警会被吞
```

`cap == 0` 的处理：权威里 0 是"未设置"哨兵（`ExtraStrategy.cpp:605`），首次触发会用 `|netQty|` 覆盖；若触发时净仓恰为 0，`cap` 保持 0，`qty = min(0, 0) = 0` 不会发单——这种情况本来也不需要平仓，直接 `SNAPSHOT`。

## 7. 状态机

```java
enum Phase {
    BOOTSTRAPPING,
    QUOTING,
    HEDGING,
    HOLDING,
    EXITING,
    STOPPED,
    FAILED
}

enum StopStage {
    CANCEL,
    HEDGE,
    FLATTEN,
    SNAPSHOT
}

enum StopReason {
    NORMAL,
    SPREAD_AWAY,
    RISK,
    LEG2_REJECT,
    END_OF_DAY
}
```

`HEDGING` 是**标记型子状态**，不是互斥相位：权威 `SendOrder` 在同一个周期里既报价又对冲（`:204-410`），没有「进入对冲就停报价」的阶段。它的作用只是让健康状态与日志能表达「当前有敞口」，不承担门控职责。

| 当前 | 进入条件 | 允许动作 | 退出 |
|---|---|---|---|
| `BOOTSTRAPPING` | `onStart` 应用 `DailySnapshot` | 只恢复状态，不发单 | 成功 `QUOTING`；失败 `FAILED` |
| `QUOTING` | 行情有效、未停止 | leg A 报价；处理回报；允许同时发 leg B 对冲 | 风控暂停 -> `HOLDING`；停止 -> `EXITING` |
| `HEDGING` | 存在未对冲敞口（`hedgeInFlight > 0` 或 `|exposure| > 0`） | **仍继续 leg A 报价**，并允许发 leg B 对冲/撤单 | 敞口归零 -> `QUOTING`；风控 -> `EXITING` |
| `HOLDING` | 已对冲仓位存在，报价被暂停 | 不新增报价；只处理回报/撤单 | 风控解除 -> `QUOTING`；停止 -> `EXITING` |
| `EXITING` | 停止/收盘/风控 | 按 `StopStage` 撤单、对冲、平仓、快照 | 快照成功 -> `STOPPED`；失败 -> `FAILED` |
| `STOPPED` | 快照成功 | 只处理回报/控制事件，不发新单 | `onControl(Resume)` -> `QUOTING`（meta 置 `dirty`）；`FAILED` 才是终态 |
| `FAILED` | 不可恢复错误 | 不发单，等人工 | — |

### 7.1 停止路径

`EXITING` 内部用 `StopStage`，不再为每个子步骤建一个 `Phase`。

| 原因 | 默认路径（对齐权威） | 可选路径（显式配置） | 说明 |
|---|---|---|---|---|
| `NORMAL` | `CANCEL -> HEDGE-to-zero -> SNAPSHOT` | 无 | 权威 `HandleSquareoff:1036-1049`：`Exposure()==0 && !HasUnTradedOrder()` 才直接保存；否则置 `m_wating_stop` + 撤单，之后每笔成交后按 `Exposure()` 补到 0，归零才保存（`:529-567`） |
| `SPREAD_AWAY` | `CANCEL -> SNAPSHOT` | 无 | 权威行为：撤单、保存、停策略；不平仓 |
| `RISK` | `CANCEL -> SNAPSHOT` | `+ FLATTEN` | 权威只置 `m_onCancel/m_onFlat/m_Active=false`（`ExecutionStrategy.cpp:483-490`），**不撤单、不平仓**：`CheckSquareoff` 被 `PairwiseArbStrategy` 覆写的 `MDCallBack` 绕过（不可达），`HandleSquareoff` 只服务期权/其它策略。`CANCEL` 与 `+FLATTEN` 都是本设计新增的安全语义，不是权威行为 |
| `LEG2_REJECT` | `CANCEL -> FLATTEN(leg A) -> SNAPSHOT` | 无 | 权威 `Flat()` 先撤两腿全部单，再在**敞口 >0** 时按 `bidPx[0]-SLOP*tick` 卖 leg A（`PairwiseArbStrategy.cpp:658-676`）；敞口 <0 时把负数当数量传给 `SendBidOrder2`，`ExtraStrategy.cpp:144-149` 的 `qty > 0` 不成立 → 只打日志与告警、不发单（`:677-687`）。`Flat()` 之后策略继续报价（`m_Active` 仍为真）。本设计选择「单次 leg B 拒绝即停止策略」，比权威保守——标注为**设计偏离** |
| `END_OF_DAY` | `CANCEL -> SNAPSHOT` | `+ HEDGE` | 权威 3 分钟路径（`:982-1019`）：撤全部未成交单；无挂单且净仓≠0 时 `m_Active=false` **停报价、留敞口**，累计 10 次后强制保存并告警 `strategy pos uneven`。没有"准备对冲" |


规则：

- 进入 `EXITING` 后禁止新报价；
- `CANCEL` 阶段等两腿所有订单终态，超时 `FAILED`；
- `HEDGE` 只处理残余方向敞口，不改变已配对 spread 的仓位；对冲单发完后等其终态；
- `FLATTEN` 默认只在 `LEG2_REJECT` 使用（平 leg A）；`RISK` 路径需显式配置才平仓，`END_OF_DAY` 默认不对冲尾部敞口，避免把权威的"撤单保存"改成"主动吃价差"；
- `FLAT` 单只是"请求把策略净仓打到 0"，开平仍由 ORS 按自身持仓判定（§5.3）。**不能要求"发单前 `qty == |netQty|` 且回报后必须归零"**：权威 `Flat()` 先撤两腿全部单再算 `Exposure()`，撤单异步，敞口里还含在途对冲量；且 RMS 限额路径的 `qty` 会被 `rmsQtyCap` 截断（§6.7）。正确约束是 `qty <= |netQty|`，以回报后的净仓为准，未归零则有限重试，重试耗尽才 `FAILED`；
- `SNAPSHOT` 只在订单终态、仓位稳定后执行；
- 快照失败重试有限次，仍失败 -> `FAILED`，不进入 `STOPPED`；
- 停止不等撤单确认就写快照，视为错误；
- `STOPPED` 后收到成交（`ORSCallBackDeactive:476-511`）：
  - 权威行为：按该笔回报的 `Quantity`（不是 `|netQty|`）发对手方向 `CROSS`，价格 = **该腿**对手方向盘口 ∓ `1*SLOP*tick`（权威 `:458-467`：成交方向为卖则用 `askPx[0]+slop`，为买则用 `bidPx[0]-slop`）；**不更新 `m_netpos`、不写快照、无拒绝判定**（拒绝只落日志，`:444`）；且只对仍留在 `ordMap` 的订单生效，已全成移除的迟到成交只打日志（`:489-494`）；
  - 新系统在此之上**新增**可靠性语义（明确标为设计新增，不是权威行为）：先修正 `Fill/Position/PnL`，再写一份修正快照；按 `|netQty|` 发反向单；反向单被拒或超时 -> `FAILED` + 告警；
  - 状态保持 `STOPPED`，不回到 `QUOTING`。

## 8. 执行边界

```java
interface ExecutionCommandGateway {
    CommandOutcome submit(OrderIntent intent);
    CommandOutcome cancel(ClientOrderId id);
}

sealed interface CommandOutcome {
    record Sent(ClientOrderId id) implements CommandOutcome {}
    record NotSent(String reason, boolean retryable) implements CommandOutcome {}
}
```

- `submit` 内部完成 `clientOrderId` 分配，并在发送前注册到 `OrderRouter`；
- 注册失败/发送失败返回 `NotSent`，订单落为 `REJECTED`，原因标记为本地未发送；
- `Sent` 只表示发送调用成功，不等于 ACK；
- ACK/成交/拒绝/撤单结果只从 `ExecutionEvent` 进入；
- `NotSent` 不能当成 ORS 拒绝，也不能重试成重复订单；
- `cancel` 只对 `ACKED` / `PARTIALLY_FILLED` 发；`SUBMITTING` 等 ACK 或超时。

`OrderRouter` 使用 009 的共享路由：

```text
clientOrderId -> strategyId
```

未知 ID：

```text
不猜归属 -> 记 orphan -> 告警 -> 不入账
```

`OrderIntent.dependency` 只用于审计关联；`Order` 只保留执行和账本所需字段。

### 8.1 回报事件

形状与 009 §9 **逐字段一致**（本节是 PairArb 视角的用法，定义以 009 为准）：

```java
sealed interface ExecutionEvent {
    UUID eventId();

    record Ack(UUID eventId, ClientOrderId id, Instant at) implements ExecutionEvent {}
    record Fill(UUID eventId, ClientOrderId id, long qty, double price, Instant at)
            implements ExecutionEvent {}
    record Canceled(UUID eventId, ClientOrderId id, Instant at) implements ExecutionEvent {}
    record CancelRejected(UUID eventId, ClientOrderId id, long quantity,
                          long errorCode, String errorMessage, Instant at)
            implements ExecutionEvent {}
    record Rejected(UUID eventId, ClientOrderId id, long errorCode, String errorMessage,
                    Instant at) implements ExecutionEvent {}
    record Expired(UUID eventId, ClientOrderId id, Instant at) implements ExecutionEvent {}
}
```

- `quantity` 只在 `CancelRejected` 上有意义：来自撤单回报的 `Quantity`，用于 §6.6 的按全成补记；SDK 的 `OrsResponseEvent.quantity` 是 `int`，适配器需显式宽化，越界按 I1 拒绝。
- `errorMessage` 不是 wire 字段：公司 ORS 的 `ResponseMsg` 只有 `ErrorCode`（`hftbase/CommonUtils/include/orderresponse.h:451`），契约也只有 `errorCode`。文本一律**本地映射**，与权威的 `getErrorCodeDesciption()`（`errorcodes.h:106`）一致：
  - `errorMessage = ErrorCodes.describe(errorCode)`（SDK 内置表：ORS/RMS 64 条 + CTP 280 条，共 344 条）；
  - 未收录的码返回 `"unknown error code N"`，不允许拼业务解释。

| ORS wire 事件 | 领域事件 |
|---|---|
| `NEW_ORDER_CONFIRM` | `Ack` |
| `TRADE_CONFIRM` | `Fill` |
| `CANCEL_ORDER_CONFIRM` | `Canceled` |
| `CANCEL_ORDER_REJECT` | `CancelRejected` |
| `ORDER_ERROR` / `ORS_REJECT` / `RMS_REJECT` / `BUSINESS_REJECT` / `SIM_REJECT` / `ORDERS_PER_DAY_LIMIT_REJECT` | `Rejected` |
| `ORDER_EXPIRED` | `Expired` |

`eventId` 是 ORS 在创建事件时生成一次的 UUIDv7；同一事件重发复用同一个 `eventId`。

未列出的 `ResponseType` 一律"记录 + 告警 + 忽略"，**不置 `FAILED`**，避免一个边角事件杀掉整个策略。需要显式列出、但当前未映射的至少有：`CANCEL_ORDER_PENDING`、`ORDERS_PER_DAY_LIMIT_WARNING`、`STOP_LOSS_WARNING`、`NULL_RESPONSE`。

`NEW_ORDER_FREEZE`、`MODIFY_ORDER_CONFIRM/PENDING/REJECT` 当前不支持，收到即 `FAILED` 并告警（这条是刻意的 fail-closed，与上面"未列出"不同）。

### 8.2 健康状态

```java
record StrategyHealth(
        Phase phase,
        StopStage stopStage,
        Instant lastEventAt,
        String lastError,
        long duplicateFillCount,
        long orphanFillCount,
        boolean auditBehind) {}
```

`lastEventAt`、`lastError`、两个计数由策略在处理事件时维护；`auditBehind` 由 `StateSnapshotStore.auditAsync` 的结果驱动（§9.7）；`health()` 不返回无法填充的字段。

## 9. daily_init

### 9.1 交接不变量

`daily_init` 是下一交易日的**唯一输入源**；`tbhft_strategy.posdetail` 是审计副本与人工恢复材料。由此得五条不变量：

| # | 不变量 | 违反时 |
|---|---|---|
| S1 | 文件是输入源，DB 只做审计；任何"DB 优先"的判定都是缺陷 | 交接方向错，按 DB 回退会丢当日成果 |
| S2 | 输入必须是**本次更新写出**的文件，不是上一份遗留文件 | 启动校验失败，`FAILED` |
| S3 | 写入成功必须可证明：文件 + sidecar meta（`forTradingDay`/`seq`/`sha256`） | 缺 meta 或 hash 不符 -> `FAILED`（迁移首日例外：人工确认并留审计后可启动） |
| S4 | 写入前不得破坏旧文件：先写 tmp、校验、再原子替换 | 旧文件被截断 = 交接丢失 |
| S5 | DB 落后不得阻塞交易，但必须可见（`auditBehind` + 标记文件 + 告警） | 静默落后，运维部署时会用旧 `posdetail` 覆盖好文件 |

读模型和写模型是同一个 `DailySnapshot`：

```java
record DailySnapshot(
        StrategyId strategyId,
        LocalDate tradingDay,
        String legABaseName,
        String legBBaseName,
        long legANetQty,
        long legBNetQty,
        double avgSpreadPx,
        double legAAvgPrice,
        double legBAvgPrice,
        Carry carry) {}

interface DailyInitProvider {
    DailySnapshot load(StrategyId id, LocalDate tradingDay);   // 不通过则抛 InitFailure，不返回半成品
}

interface StateSnapshotStore {
    SnapshotResult persist(DailySnapshot snapshot);   // 文件 + meta；同步、必须成功
    void auditAsync(DailySnapshot snapshot);          // DB 审计；异步、可重试
}

sealed interface SnapshotResult {
    record Written(long seq) implements SnapshotResult {}
    record Failed(Stage stage, String detail) implements SnapshotResult {}

    enum Stage { FILE_WRITE, FILE_VERIFY, META_WRITE }
}
```

`persist` 只覆盖文件与 meta；DB 审计是独立通道，两者失败语义不同，不能合并成一个 `Written/Failed(dbUpdated)`。

### 9.2 读取

`DailyInitProvider.load(strategyId, tradingDay)` 在 session READY 之前调用；`onStart` 只应用，不重新读文件。

缺失、解析失败、合约不匹配、数值非法、meta 校验失败 -> 启动失败，不进入 `QUOTING`。

恢复：

```text
leg A/B 净仓
leg A/B 开仓均价
spread EWMA 种子
carry PnL
策略峰值 PnL
```

不恢复：

```text
订单
撤单状态
Phase
clientOrderId
OrderRouter 绑定
```

启动前必须确认 ORS 侧该策略无在途单；有则在途单人工处理，不猜测归属。

**启动敞口校验**：权威 `SendOrder` 尾部无条件 `Hedge()`（§6.2 路径 1），所以恢复出的任何非零敞口会在第一个报价周期就被对冲，不经阈值/间隔判断。因此 `BOOTSTRAPPING -> QUOTING` 之前必须：

```text
|legA.netQty + legB.netQty| > 0  -> 记录明确日志 + 告警，并确认这是 daily_init 的真实状态
                                    （不是 2day 误读、meta 迁移猜测、部分写入）
两个腿的合约与 daily_init 的 baseName 一致；不一致 -> FAILED
```

否则一次交接错误会在开盘第一秒变成真实的对冲单。

### 9.3 旧格式与读侧规则

`daily_init` 的 header 固定为：

```text
StrategyID 2day avgPx m_origbaseName1 m_origbaseName2 ytd1 ytd2 [px1 px2 max_pnl pnl]
```

写入约定：

```text
StrategyID   = strategyId
2day         = 0
avgPx        = SpreadState.ewma
baseName1/2  = InstrumentSpec.legacyBaseName
ytd1         = legA.netQty
ytd2         = legB.netQty
px1/px2      = legX.netQty > 0 ? legX.buyPrice : legX.sellPrice
               （权威 `:1117-1119`；净仓为 0 时权威仍写 sellPrice，不是 0）
max_pnl      = Carry.peakPnl
pnl          = Carry.pnl + legA.snapshotRealized + legB.snapshotRealized
```

读侧规则：

```text
2day != 0  -> 启动失败，告警，不猜测语义
```

说明：

- 权威读侧是 `netQty = ytd1 + 2day`（`PairwiseArbStrategy.cpp:50-54`），写入侧恒写 `0`；新系统也恒写 `0`，因此第 2 天起文件干净，`2day != 0` 只会出现在迁移第一天。
- `2day` 语义未与 `tbadmin_agent` 确认前，相加可能重复计仓；因此先 fail closed，确认后再改为"相加并归一化重写"。
- `pnl` 不含未实现，且必须按权威 `ExtraStrategy::GetRealPnl()`（`ExtraStrategy.cpp:627-636`）复刻，不能简单用 `realized - fees`：
  - **该腿净仓为 0 时直接返回 0**——当日已实现与费用整体丢弃；
  - 非 0 时 = `realizedAtFlat + qty*(sellPrice - buyPrice)*multiplier - fee`，其中 `qty = net>0 ? sellQty : buyQty`，`fee = (buyExchTx*buyPrice + sellExchTx*sellPrice)*qty*multiplier + (buyExchContractTx+sellExchContractTx)*qty`（`ExtraStrategy.cpp:631-635`）；
  - 该公式不区分 `perYield`（本设计已排除 perYield）。
- 直接写 `realizedNet` 会让跨日基准漂移：空仓日会把当日盈亏清零，次日回撤起点错误。
- 下一日未实现由恢复后的均价和盘口重算。
- `max_pnl` 是策略级峰值，不是单腿峰值。
- 旧格式没有交易日字段，交易日归属由 §9.4 的 meta 承担，不再靠文件时间猜测。
- 新系统写完整 header；上线前必须验证 `tbadmin_agent` 解析器接受这些列（§14-1）。

### 9.4 写入协议

文件是下一轮输入，因此 `persist` 是"必须成功"的一次性动作，不是 best-effort。

```text
1. 生成 S（快照文本，字节唯一）；H = sha256(S)；T = 快照作为输入的交易日
   "交易日" = 交易所交易日，不是日历日：夜盘（21:00 起）属于次一交易日。
   一个交易日有两段：夜盘（T-1 21:00 到 T 02:30）与日盘（T 09:00 到 T 15:00），
   两段各跑一次进程，各自收尾写一次快照。因此 T 由窗口形状决定，不看日历：
     control 窗口跨零点（结束时刻不晚于开始时刻）= 本场是夜盘段，
       收尾时该交易日还没跑日盘 -> T = 当前 tradingDay
     否则 = 本场是日盘段，收尾即当日终结 -> T = 当前 tradingDay + 1
   若夜盘段也写 +1，日盘启动会以 WRONG_TRADING_DAY 拒掉这份文件，每天日盘都起不来
2. 写 daily_init.<sid>.tmp，fsync(fd)
3. 回读 tmp，按 header 解析并逐字段比对 S；不一致 -> 重试一次，仍失败 -> Failed(FILE_VERIFY)
4. 把当前 daily_init.<sid> 复制/硬链为 .prev（尽力，失败不影响正确性；必须在替换前做）
5. rename(tmp -> daily_init.<sid>)，fsync(dir)
6. 写 daily_init.<sid>.meta.tmp
   （forTradingDay=T, seq=n+1, sha256=H, writtenAt, consumedFor=null, dirty=false），
   fsync -> rename -> fsync(dir)
7. auditAsync(snapshot) 交给 DB 审计通道
```

规则：

- 第 5 步之前任何失败都不碰旧文件；宁可本次 `Failed`，不留半个文件。
- meta 最后提交：第 5、6 步之间崩溃会得到"文件是新的、meta 是旧的"，启动校验按 hash 失配 fail closed，是可检测的失败，而不是静默用旧数据。
- `persist` 成功才允许进入 `STOPPED`；`Failed` 时策略停在 `EXITING`/`FAILED`，等重试或人工。
- 重试策略：`FILE_WRITE`/`FILE_VERIFY` 退避重试，耗尽后 `FAILED` 并告警；不能因为"文件还在"就当成功。
- 盘中崩溃不会写快照；下次启动靠 meta 的 `forTradingDay` 判定"漏了一天"，按 §9.5 拒绝自动启动。
- `dirty` 的生命周期只有三处：`Resume` 时置真并**原子重写** meta；`persist` 写新快照时置 false；`--resign` 时置 false 并记审计。三处缺一，`dirty` 就会变成"要么无效、要么永久拦截"。
- `consumedFor` 在 `persist` 时写 `null`（新快照尚未被任何交易日消费），在 `onStart` 成功应用后写当日；`--resign` 把它清回 `null`。同一交易日的第二段正常情况下读到的是上一段收尾写的新快照（`consumedFor` 已是 `null`），只有上一段被杀、没写出新快照时才落到这条人工出口（详见 §9.5）。
- `.prev` 每天只保留一份：同一天第三次停止会覆盖真正的"上一交易日快照"。如果需要多日回滚，另加按交易日命名的归档，不在本设计范围。

meta 字段：

```text
forTradingDay  该快照作为哪一交易日的输入（夜盘段写当日，日盘段写次日）
seq            单调递增；同一交易日重复写入时递增
sha256         快照文本的 sha256
writtenAt      写入时间
consumedFor    onStart 成功应用后置为当日；用于识别盘中重启
dirty          Resume 后置真：快照已被后续交易超越，下次启动必须人工确认
```

### 9.5 启动校验

```text
读 daily_init.<sid> 与 daily_init.<sid>.meta
```

| 条件 | 判定 | 动作 |
|---|---|---|
| meta 缺失 | 首次迁移或旧部署 | 迁移模式：人工确认后写 meta，否则 fail closed |
| `sha256(file) != meta.sha256` | 文件被覆盖或只写了一半 | fail closed + 告警，提示检查 `posdetail` 是否旧 |
| `meta.forTradingDay != 今天` | 漏了一天：前一天没收尾，或盘中崩溃 | fail closed，人工确认 |
| `meta.consumedFor == 今天` | 当天已经启动过（盘中重启） | 不自动启动，转人工对账 |
| `meta.dirty == true` | 快照被 Resume 之后的交易超越 | fail closed；唯一出口是 `--resign`（清 `dirty` + 审计）。启动失败时没有运行中的策略，不存在"重新生成快照" |
| 同日再启动（`consumedFor == 今天`） | 当天启动过，或上一段被杀没写快照 | 转人工对账；确认文件仍与账户一致后 `--resign` 解除（`--resign` 同时清 `dirty` 与 `consumedFor`，保留 `forTradingDay` 与已校验的 hash） |
| 全部匹配 | 正常交接 | 启动，`onStart` 成功后回写 `consumedFor` |

- 绝不自动用 DB 覆盖文件；只提供显式运维命令 `--restore-from-db`（需人工确认）。
- `.prev` 只用于人工取证，**不参与自动恢复**：它的 hash 不在任何 meta 里，无法校验；自动读它会变成"用一份没有校验的快照开机"。
- 文件损坏且 meta 完好时，唯一出口是 `--restore-from-db` 或人工修复后 `--resign`。
- 停机也是收尾：`SIGTERM` 先让策略走 `EXITING`（撤单、对冲、写快照）。等不到 `STOPPED` 时（默认 60 秒）由运行时调 `snapshotNow()` 立即把当前账本落盘再退出；不写就会让下一段读到 `consumedFor` 仍为本日的旧文件，等于每次停机都欠一次人工 `--resign`。

### 9.6 一天两段的部署契约

一个交易日的两段各起一次进程，所以**一个 control 文件不够用**：它只有一对起止时间，跨零点（夜盘）与不跨零点（日盘）是两种形状。部署契约：

```text
/etc/quantlink/fasttrade/control.day.cfg     09:00-15:00 段
/etc/quantlink/fasttrade/control.night.cfg   21:00-02:30 段
/etc/quantlink/fasttrade/control.cfg        两者都没有时的回退
```

启动脚本按本地时钟选：20:00–03:00 用 `control.night.cfg`，其余用 `control.day.cfg`。选错窗口的后果不是"起不来"，而是**起来后立刻 `END_OF_DAY` 进 `EXITING`**（收盘窗口落在过去），看上去像策略闪退。

发布包由 `FASTTRADE_CONFIG_DIR` 携带这三份 control、模型与费率文件，首次安装落到 `/etc/quantlink/fasttrade/`，已存在的不覆盖。

### 9.7 DB 审计

```text
auditAsync(snapshot):
  UPDATE tbhft_strategy SET posdetail = S
   WHERE type = 'TB_PAIR_STRAT' AND sid = <strategyId>
     AND instrument = <legABaseName> AND instrument2 = <legBBaseName>
  要求 affected rows = 1（0 行 = 该策略未在库中登记，按失败处理）
  失败 -> 指数退避重试（30s/1m/2m/...，上限 10 分钟）
       -> health.auditBehind = true，写 AUDIT_PENDING.<sid> 标记
       -> 耗尽 -> P1 告警；策略保持 STOPPED（文件已正确，不需要 FAILED）
  成功 -> 清除标记，auditBehind = false
```

- DB 失败不阻塞下一交易日，因为输入文件已经正确。
- `AUDIT_PENDING.<sid>` 存在时禁止部署/改参（见 §9.8）；标记是空文件，不改 `daily_init` 格式。
- `auditBehind` 必须进 `StrategyHealth` 与运维指标，不能只写日志。

### 9.8 tbadmin_agent 契约

已核实的行为：

```text
tbadmin_agent/admin.cpp:1718-1723   ofstream 截断写 path + "/data/daily_init." + sid，内容就是 posdetail
tbadmin_agent/admin.cpp:3277        posdetail 先 trim 再补一个换行符
PairwiseArbStrategy.cpp:1102-1133   文件与 DB 用同一个 ss.str()，因此字节一致
```

因此：

- 字段顺序和 header 不能改；
- 新系统不能把它当纯可视化读者；
- DB 追平是防回灌的第一道闸：`posdetail` 与文件一致时，回灌是幂等的；
- meta 的 hash 是第二道闸：`posdetail` 落后时回灌会让 `sha256(file) != meta.sha256`，启动被 §9.5 拦住；
- `AUDIT_PENDING` 存在时，运维禁止部署/改参，因为它意味着"现在回灌会冲掉好文件"。

**三处解析器，约束各不相同**（不能只写一份）：

| 位置 | 切分方式 | 约束 |
|---|---|---|
| `tbadmin_agent/admin.cpp:3323-3344` | `split(posdetail,'\n')`，再 `split(trim(line),' ')` | 段数 ≥ 3（尾随换行必须存在）；header 与数据行**列数严格相等**；列分隔必须是**单个空格** |
| `hft_manager.py:140-141` | `split('\n')` 后 `.split()`（任意空白） | 只需 ≥ 2 段；`range(len(vec1))` 取 `vec2[i]`，数据行**短于** header 直接 IndexError |
| `hft_manager.py:225-226` | `.split(' ')`（字面单空格） | 双空格会产生空列、逐列错位，且不报错 |

结论：写文件必须满足**最严**的那一份——尾随换行、列数相等、单空格分隔、且数据行不短于 header。

**回灌 runbook**（部署/改参导致 `daily_init` 被旧 `posdetail` 覆盖时）：

```text
1. 启动被 §9.5 拦住（sha256 失配），不要手工改 meta 绕过
2. 判据只能是内容哈希，不能用 mtime：
      agent 回灌会把 mtime 刷成"现在"，但内容是旧的 -> 用 mtime 必然误判
     比较 sha256(posdetail) 与 meta.sha256，以及 .prev 的哈希
3. 二选一：
   a) 文件是新的（哈希 == meta.sha256，说明是 DB 旧）：
      用 --resign <sid> 以当前文件重建 meta（forTradingDay 不变，dirty=false，记审计）
   b) DB 是新的（sha256(posdetail) == meta.sha256，但文件不符）：
      用 --restore-from-db <sid> 覆盖文件并重算 meta
4. 否决条件：posdetail 为空或缺失时，禁止 --restore-from-db（会拿空文本覆盖好文件）
5. 两个命令都要求显式确认，且必须写审计日志（谁、何时、选了什么、依据哪一份哈希）
```

`--resign` 与 `--restore-from-db` 是仅有的两个手工入口，其余路径一律 fail closed。

## 10. 与 009 的关系

009 已同步为“策略自持账本”，不再存在第二份账本。

010 继续使用 009/contract 的共享语言：

- `OrderIntent`
- `MarketDataEvent`
- `ExecutionEvent`
- `OrderRouter`
- `ExecutionCommandGateway`

`TradeBotApp` 只负责组合根、事件循环、共享端口和路由。

## 11. 与 tb_origin 的对应

| tb_origin | 本设计 |
|---|---|
| `PairwiseArbStrategy` | `PairArbStrategy` |
| `m_firstStrat` / `m_secondStrat` | `legA` / `legB` |
| `m_ordMap` / `m_totalOrderMap` | `OrderBook`（只保留一个 Map） |
| `OrderStats` | `Order` + 单一 `OrderState` |
| `m_netpos` / `m_netPNL` | `Position` / `PnlBook` |
| `m_pnl` / `m_maxPNL` | `Carry.pnl` / `Carry.peakPnl` |
| `daily_init.<id>` | `DailyInitProvider` |
| `SaveMatrix2` 写文件/写 PG | `StateSnapshotStore.persist(DailySnapshot)` |
| `m_orderIDStrategyMap` | 009 `OrderRouter` |
| `m_simConfig` / 全局指针 | 构造注入的 `PairArbConfig` |
| `m_wating_stop` / `m_Active` / `m_onFlat` | `Phase` + `StopStage` + 显式守卫 |
| `ShouldHedge` / `Hedge` / `Exposure` / `Flat` | `HedgePolicy` + exposure 公式 + 停止路径 |

实现采用组合和构造注入；配置、账本和状态都由 `PairArbStrategy` 持有，不依赖全局单例或构造时读文件。

## 12. 验收和测试

至少覆盖：

1. 重复成交（同 eventId）只入账一次。
2. 成交量超过订单量时拒绝并 `FAILED`。
3. 成交先于 ACK 时隐式 ACK，不丢成交。
4. 撤单拒绝回到 `ACKED`/`PARTIALLY_FILLED`，不是终态。
5. 撤单期间部分成交保持 `CANCEL_PENDING`，全成才 `FILLED`。
6. 空仓开仓、同向加仓、反向减仓、反手开仓的仓位/PnL 公式。
7. 多头/空头未实现 PnL 的 bid/ask 标记。
8. `SpreadState.current/ewma` 只在 leg A tick 更新；leg B tick 不更新；外部偏移生效。
9. `depthBidPrice/depthAskPrice`：达到 `fixSize` 时取对应档价；深度不足时用最后一档 ± `fadeTicks`；`validBids/validAsks == 0` 时无效。
10. 库存偏斜：净多、净空、净仓为 0 三组 place/remove 公式。
11. 3 档报价：level 0/1/2 分别报价；同价不重复；到方向上限撤同向全部 quote；`supportingOrders` 用 `>`。
12. 报价撤单：bid `price - depthBidPrice > effective - bidRemove`；ask `price - depthAskPrice < effective + askRemove`。
13. `SPREAD_AWAY` 只 `CANCEL -> SNAPSHOT`，不平仓。
14. leg A 成交 -> leg B 对冲 -> 敞口归零 -> 回到 `QUOTING`。
15. leg B 非流控拒绝 -> 平 leg A -> 快照。
16. 停止路径默认值：`NORMAL` 补敞口到 0；`LEG2_REJECT` 平 leg A；`RISK` 按配置决定是否平仓；`END_OF_DAY` 不补敞口。
17. 停止时所有订单终态后才写快照；文件写或校验失败进入 `FAILED`，且旧文件保持原样。
18. `daily_init` 写出后能读回同样的净仓、均价、EWMA、carry、峰值；meta 的 `seq/sha256` 与文件一致。
19. 写入过程中崩溃（文件已替换、meta 未提交）：下次启动按 hash 失配 fail closed，不进入 `QUOTING`。
20. `2day != 0` 的旧文件 fail closed；`2day == 0` 正常启动。
21. 盘中重启：`meta.consumedFor == 今天` 时拒绝自动启动。
22. 文件被旧 `posdetail` 回灌后 hash 失配，启动被拦住。
23. `auditAsync` 失败：策略仍 `STOPPED`、`auditBehind=true`、`AUDIT_PENDING` 存在；恢复后标记清除。
24. 4 费率（仅非 perYield）：买卖费率不同时 `fee` 与 `pnl` 与权威公式一致；开仓也计费；`perYield=true` 启动失败。
25. 停止路径默认值：`RISK`/`END_OF_DAY` 不主动平仓/对冲；`LEG2_REJECT` 只平 leg A。
26. 周期末对冲：**未被零价早退、且四个 place/remove 阈值未全为 -1** 的周期，结束时都会调用一次 `Hedge()`，不经过阈值、`10ms`、流控门。
27. 回调路径：`check` 由任意腿 `TRADE_CONFIRM` 或 leg B 的撤单拒绝（源码 `CANCEL_CONFIRM` 同名不同枚举，见 §6.2）置真；leg A 全成走早退；阈值或 `10ms` 二选一。
28. **IOC 不可撤**：策略不对 CROSS/IOC 单发撤单；上一周期未成交的对冲单由 IOC 自然终止，不产生撤单请求。
29. 报价触发源：leg B tick 也触发报价周期，但不更新 `spread.ewma`；`bidPx[0]/askPx[0]` 无效的周期直接返回且不清零 `hedgeRepeat`。
30. `STOPPED` 后成交：按权威口径（回报 `Quantity`、对手 BBO ∓ `1*SLOP`）发反向单；设计新增的账本修正、修正快照、拒绝 `FAILED` 分别断言。
31. 流控门：窗口内既不新增对冲，也不发平仓单（`ShouldFlat` 同样被拦）。
32. `daily_init.pnl` 列：某腿净仓为 0 时该腿贡献 0（复刻 `GetRealPnl`），空仓日不清零当日已实现。
33. 撤单退避（三单交错）：A 被拒 → B 被拒 → A 在窗口内重发被抑制；窗口外可重发；B 与 A 的退避互不覆盖（验证按单记录优于权威单槽位）。
34. 撤单拒绝 `quantity == 0`：开关开时按**剩余量**在订单价补记并告警；**同一 `CancelRejected` 重发两次只入账一次**（确定性 eventId）；开关关时保持原状态。
35. RMS 限额拒绝：`rmsQtyCap` 首次为 `|netQty|`、再次折半（按 `lotSize` 取整、下限一手）；**仅 `FLAT` 单被截断，报价与对冲量不变**；平仓分多轮，轮次耗尽才 `FAILED`。
36. `Resume`：`STOPPED -> QUOTING`，不重读 `daily_init`，`hedgeRepeat` 置 1，meta `dirty=true` 且**原子落盘**；`persist` 后 `dirty=false` 可自动启动；`--resign` 清 `dirty` 并记审计。
37. 未知 `clientOrderId` 成交进入 orphan，不更新仓位。
38. `quantAhead` 初始化（必做）：挂单价等于盘口档价时取该档可见量，否则为 0；此后**不再变化**。
39. invisible-book 改善（必做）：`useInvisibleBook=true`、`level>0`、档位有空隙、价差仍满足、`quantAhead > lotSize` 时价格改善一个 tick；任一条件不满足则原价。
40. 滚动更新（可选、默认关）：开启后才按成交/档位差分更新 `quantAhead`；关闭时与权威一致（静态快照）。开关打开时必须在日志里标注"偏离权威"。
41. PnL 与权威逐项对账（非 perYield）：非法 `perYield` 配置被拒绝；一条腿"开仓 → 部分平 → 全平"全过程中 `feeThisTrade/totalFee/realizedAtFlat/unrealized/legNet` 与权威公式逐项相等。
42. 未实现必须含平仓成本：多头 `bid` 估值时减去 `bid*sellExchTx*multiplier` 与 `sellExchContractTx`；空头对称。只算 `q*(mark-avg)*mult` 的实现在陡峭盘口下会被测试抓出。
43. 峰值与回撤：`pairNet` 先更新再比较；`peakPnl` 单调不减；`drawdown = peak - net` 为正值；阈值触发只告警不改变 `Phase`。
44. 配置门禁：合约交易所不属于 SHFE/DCE/CZCE/CFFEX 时策略启动失败，错误信息指明未覆盖的行为；若 INI 里 `USE_INVISIBLE_BOOK=1` 同样失败（该分支未接线）。`STAT_DURATION_SMALL` **不设门禁**（见 §4.1）。

## 13. 范围边界

本设计覆盖单配对：leg A 被动报价，leg B 主动对冲。

- 订单数量小，`OrderBook` 只保留一个 `Map`；终态订单当日保留，保证迟到成交可幂等。
- 行情使用 SDK 的 20 档盘口；leg A 按 `maxQuoteLevel=3` 逐档报价，leg B 深度价用 `FIX_SIZE`/`FADE_TICKS`；`quantAhead` 用聚合盘口估算，真实逐单排队位置不复刻。
- 多配对、跨品种对冲比率、动态配对不在本设计。
- 交接依赖 `daily_init.<sid>.meta` 旁挂文件（`forTradingDay`/`seq`/`sha256`/`consumedFor`），不修改 `daily_init` 的 header 与列序；meta 缺失视为迁移首日。
- 本设计**不做状态恢复**，但做崩溃检测：盘中崩溃靠 `meta.consumedFor` 识别，下次启动拒绝自动运行，转人工对账。
- **撤单确认按全额撤处理**：权威按交易所决定撤单确认是否带数量（`SetCheckCancelQuantity:276-284`、`ProcessCancelConfirm:1921-1929`），带数量的一侧是 `FORTS/KRX/INE/SFE/SGX`，其余（DCE/CZCE/CFFEX）用剩余量；注意权威代码里**没有 `SHFE` 这个交易所字符串**，`SFE → CHINA_SHFE`（`common/Instrument.cpp:640-641`），即上期所属于"带数量"的一侧。
  CTP 的撤单确认是全撤（撤单即终结剩余量），因此对 CTP 各交易所，本设计的"全额撤"语义与权威等价；`ExecutionEvent.Canceled` 暂不携带数量。
  若将来接非 CTP 场馆或实测出现部分撤回报，需要给 `Canceled` 加 cancelledQty 并实现部分撤状态。当前门禁：只支持 SHFE/DCE/CZCE/CFFEX。
- 支持 `Stop` / `Resume` / `ReloadThresholds` 三个控制事件；`Resume` 只恢复内存状态，不重读 `daily_init`，并把 meta 的 `dirty` 置真。
- 009 的共享 SPI 修订在后续文档进行，010 只定义 PairArb 的领域模型。

## 14. 实现前必须验证

1. `tbadmin_agent` 是否接受完整 header（含 `px1/px2/max_pnl/pnl`），以及字段顺序是否固定。**未验证**。必须用**三处解析器分别测**：`admin.cpp:3324-3344`（段数≥3、列数相等、单空格）、`hft_manager.py:140-141`（`.split()`，数据行不得短于 header）、`hft_manager.py:225-226`（`.split(' ')`，双空格会静默错列）。
2. ORS 是否能在事件创建时生成 UUID，并在重发时复用同一个 `eventId`；否则成交幂等不成立。**已实现并有测试**：生成逻辑收敛到 `src/infra/EventId.{h,cpp}`，`ensureEventIdString()` 只在字段为空时生成；`tests/unit/EventIdTest.cpp`（`ctp_event_id`）覆盖格式、生成一次、重发复制后不被覆盖、预置值不被覆盖。190 上 20/20 通过
3. `daily_init` 没有交易日字段，部署链路如何保证文件属于当天。**已由 §9.4/§9.5 解决**：交易日归属移到 sidecar meta 的 `forTradingDay`，启动校验不匹配即 fail closed；剩余风险只在迁移首日——meta 尚不存在，需人工确认后写入。
4. `FROZEN` / `MODIFY_*` 当前 ORS 是否真的不发；若会发，必须补状态或明确 fail closed。**未验证**
5. ORS 重发时是否真正复用同一个 `eventId`；contract/SDK 已定义该字段。**已实现并有测试**：contract `eb16d02`、SDK `a36312b` 已携带 `eventId`；`OrsContractTest` 覆盖 36 字节线上往返、重发重编码整帧一致、空值保持为空、超长拒绝截断。190 上通过

> 上表「190 上通过」的证据是提交号与运行结论，不含原始日志；复核时按提交号重跑。

> 测试保护的是「同一 `ResponseMsg` 不会被重新生成」。若将来新增真正的重发/重连补发路径，必须复用原对象或原 `eventId`，不能新建 `ResponseMsg` 后交给 `ensureEventIdString()`——那会生成新 ID，本条约束要写进实现评审。
