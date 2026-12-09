# 002 PairwiseArbStrategy 研究（v4，已归档）

> 编号沿革：原 `008-pairwise-arb-strategy-research.md` → `ref/005` → `ref/002`（2026-12-09 目录重整并归档）。

> **已归档（2026-12-09），不是实现依据。**
> 本文是 2026-12-01 的早期行为研究，其中与权威行为、可达性、配置语义相关的结论已由
> `001`（配置语义）、`002`（方法可达性）、`003`（我们与权威的差距）接替并逐条复核过。
> 需要依据时看那三份；本文只作为"当时怎么理解权威"的痕迹保留，不再维护。

- 状态：archive（2026-12-09 归档）
- 日期：2026-12-01
- 对象：`tb_origin` 的 `TB_PAIR_STRAT -> PairwiseArbStrategy`
- 不是：最终实现方案、Java 迁移计划
- 说明：基于 `tb_origin/tbsrc` 当前快照；实际部署版本可能不同。`PairwiseArbStrategyMN`、`CFFEX`、`CSO`、`ETF`、`Opt` 是不同变体，本文不混同。

## 1. 结论

`PairwiseArbStrategy` 不是“双腿对称报价”。

它是：

```text
第一条腿：被动报价腿，负责产生交易机会
第二条腿：对冲腿，负责在第一条腿成交后消除敞口
```

两腿都更新行情和执行状态，但：

```text
第一条腿：触发顶层 Pairwise::MDCallBack
第二条腿：不触发顶层 Pairwise::MDCallBack
```

第二条腿仍然会：

```text
更新 Instrument 盘口
触发 IndicatorCallBack
触发 SendOrder
触发 Hedge
处理 ORS 回报
```

需要修正一个容易误判的调用链：

```text
Pairwise::SendOrder 不是完全没有调用点。
它不在 MDCallBack 里直接调用，而是通过：
IndicatorCallBack
  -> SetTargetValue
  -> ExecutionStrategy::SendOrder() 虚调用
  -> PairwiseArbStrategy::SendOrder
```

## 2. 源码地图

| 文件 | 关键内容 |
|---|---|
| `Strategies/PairwiseArbStrategy.cpp` | 构造函数、`SendOrder`、`MDCallBack`、`ORSCallBack`、`ShouldHedge`、`Hedge`、`SetThresholds`、`EndTime*` |
| `Strategies/include/PairwiseArbStrategy.h` | 策略状态、两腿对象、spread、hedge、PnL 字段 |
| `Strategies/ExecutionStrategy.cpp` | `SetTargetValue`、订单发送/回报、PnL、风控基类 |
| `Strategies/ExtraStrategy.cpp` | 两腿的轻量执行对象；`SendOrder` 为空实现 |
| `main/CommonClient.cpp` | 行情分发、`SendINDUpdate`、`m_INDCallBack`、`m_MDCallBack` |
| `main/main.cpp` | `MDcallback`、`ORScallback`、`IndicatorCallBack`、策略工厂 |
| `main/TradeBotUtils.cpp` | 配置解析、`AddInstrument`、`m_simConfigMap` 构建 |
| `main/include/TradeBotUtils.h` | `ThresholdSet`、`SimConfig`、映射数组 |

关键行号：

```text
PairwiseArbStrategy.cpp:9      构造函数
PairwiseArbStrategy.cpp:204    SendOrder
PairwiseArbStrategy.cpp:408    Hedge()
PairwiseArbStrategy.cpp:512    ORSCallBack
PairwiseArbStrategy.cpp:569    ORSCallBackNomal
PairwiseArbStrategy.cpp:641    Exposure
PairwiseArbStrategy.cpp:741    ShouldHedge
PairwiseArbStrategy.cpp:797    Hedge
PairwiseArbStrategy.cpp:839    MDCallBack
PairwiseArbStrategy.cpp:963    EndTimeAggEpich
PairwiseArbStrategy.cpp:982    EndTimeEpoch
PairwiseArbStrategy.cpp:1021   HandleSquareON
PairwiseArbStrategy.cpp:1036   HandleSquareoff
PairwiseArbStrategy.cpp:1051   HandleSquareoffNow
PairwiseArbStrategy.cpp:1260   SetThresholds
PairwiseArbStrategy.cpp:1307   calculate_vwap_px
PairwiseArbStrategy.cpp:1422   UpdateNetPnl

CommonClient.cpp:772           m_INDCallBack
CommonClient.cpp:781           m_MDCallBack

main.cpp:323                   IndicatorCallBack
main.cpp:378-380               useArbStrategy == 1 -> SetTargetValue
main.cpp:859-862               TB_PAIR_STRAT -> Pairwise, useArbStrategy = 1
main.cpp:281-291               ORS 回调路由

ExecutionStrategy.cpp:431      SetTargetValue
ExecutionStrategy.cpp:480      SendOrder() 虚调用
```

## 3. 角色和触发链路

### 3.1 两腿角色

| 角色 | C++ 对象 | 主要职责 |
|---|---|---|
| 第一条腿 | `m_firstStrat` | 被动报价、产生成交、形成 spread 交易 |
| 第二条腿 | `m_secondStrat` | 第一腿成交后做 CROSS 对冲 |
| 顶层策略 | `PairwiseArbStrategy` | 协调两腿、计算 spread、敞口、PnL、风控 |

构造函数：

```cpp
// PairwiseArbStrategy.cpp:9-18
m_firstStrat = new ExtraStrategy(client, simConfig);
m_secondStrat = new ExtraStrategy(client, simConfig);

m_secondStrat->m_instru = m_secondStrat->m_instru_sec;

m_ordMap1 = &m_firstStrat->m_ordMap;
m_ordMap2 = &m_secondStrat->m_ordMap;
```

`ExtraStrategy::SendOrder()` 是空实现：

```cpp
// ExtraStrategy.cpp:9-11
void ExtraStrategy::SendOrder()
{
}
```

两腿本身不各自运行策略，真正逻辑在 `PairwiseArbStrategy`。

### 3.2 第一条腿：行情驱动报价

```text
Connector
  -> CommonClient::SendInfraMDUpdate
  -> CommonClient::SendINDUpdate
  -> Update(iter, tick)
  -> m_INDCallBack(...)                         // CommonClient.cpp:772
  -> main::IndicatorCallBack                    // main.cpp:323
  -> useArbStrategy == 1
  -> m_execStrategy->SetTargetValue(...)        // main.cpp:378-380
  -> ExecutionStrategy::SetTargetValue
  -> ExecutionStrategy::SendOrder()             // ExecutionStrategy.cpp:480
  -> PairwiseArbStrategy::SendOrder()           // PairwiseArbStrategy.cpp:204
```

`TB_PAIR_STRAT` 会设置：

```cpp
// main.cpp:859-862
useArbStrategy = 1;
```

`SendOrder()` 中：

- 取消旧的 CROSS/MATCH 订单
- 更新 `m_firstinstru` 和 `m_secondinstru`
- 计算 VWAP
- 给第一条腿发被动单
- 调用 `Hedge()`

第一条腿报价：

```cpp
// PairwiseArbStrategy.cpp:335
m_firstStrat->SendAskOrder2(
    m_firstinstru, NEWORDER, level,
    passive_sellprice1, ordType, ask_qty);

// PairwiseArbStrategy.cpp:392
m_firstStrat->SendBidOrder2(
    m_firstinstru, NEWORDER, level,
    passive_buyprice1, ordType, bid_qty);
```

注意：`SendOrder()` 中有一段注释写着“第二条腿挂单逻辑”，但实际代码发的是 `m_firstStrat`，这是容易误读的注释。

### 3.3 第一条腿：顶层 MDCallBack

同一笔行情继续走到：

```cpp
// CommonClient.cpp:780-781
if (isStratSymbol && (significantUpdate || sendAllUpdates))
    m_MDCallBack(update);
```

进入：

```text
main::MDcallback
  -> m_simConfig->m_execStrategy->MDCallBack
  -> PairwiseArbStrategy::MDCallBack
```

`PairwiseArbStrategy::MDCallBack`：

```cpp
// PairwiseArbStrategy.cpp:863-864
m_firstStrat->MDCallBack(up);
m_secondStrat->MDCallBack(up);

// 866
UpdateNetPnl();

// 868
currSpreadRatio = mid1 - mid2;

// 884-889
if (up->m_symbol == first leg instrument)
{
    avgSpreadRatio_ori =
        (1 - ALPHA) * avgSpreadRatio_ori
        + ALPHA * currSpreadRatio;

    avgSpreadRatio = avgSpreadRatio_ori + tValue;
}

// 915-916
EndTimeAggEpich();
EndTimeEpoch();
```

第一条腿行情会更新：

- `currSpreadRatio`
- `avgSpreadRatio_ori`
- `avgSpreadRatio`
- 两腿 PnL
- 收盘时间检查

### 3.4 第二条腿：行情更新，但不触发顶层 MDCallBack

第二条腿行情到来时：

```text
CommonClient::SendINDUpdate
  -> Update(iter, tick)              // 更新第二条腿 Instrument
  -> m_INDCallBack(...)              // 仍会执行
  -> IndicatorCallBack
  -> SetTargetValue
  -> Pairwise::SendOrder
  -> Hedge
```

但：

```cpp
isStratSymbol == false
```

因为 `isStratSymbol` 只比较：

```cpp
m_simConfig->m_instru->m_instrument == update->m_symbol
```

`m_simConfig->m_instru` 是第一条腿，所以第二条腿行情不会进入：

```cpp
PairwiseArbStrategy::MDCallBack
```

于是：

```text
第二条腿行情：
  - 更新第二条腿 Instrument 的 bid/ask
  - 触发 IndicatorCallBack
  - 触发 SendOrder/Hedge
  - 不更新 avgSpreadRatio_ori
  - 不触发 Pairwise::MDCallBack
```

### 3.5 第一条腿成交：触发对冲

```text
Connector
  -> CommonClient::SendInfraORSUpdate
  -> main::ORScallback
  -> useArbStrategy == 1
  -> m_simConfig->m_execStrategy->ORSCallBack
  -> PairwiseArbStrategy::ORSCallBack
  -> PairwiseArbStrategy::ORSCallBackNomal
```

第一条腿分支：

```cpp
// PairwiseArbStrategy.cpp:571-588
if (m_ordMap1->find(response->OrderID) != m_ordMap1->end())
{
    ...
    m_firstStrat->ORSCallBack(response);
}
```

然后：

```cpp
// PairwiseArbStrategy.cpp:634-635
if (ShouldHedge(response))
    Hedge();
```

### 3.6 第二条腿成交：更新敞口，继续或结束对冲

```cpp
// PairwiseArbStrategy.cpp:606-609
else if (m_ordMap2->find(response->OrderID) != m_ordMap2->end())
{
    HandleAggOrder(response, m_ordMap2->at(response->OrderID), m_secondStrat);
    m_secondStrat->ORSCallBack(response);
}
```

之后仍走：

```cpp
// PairwiseArbStrategy.cpp:631-635
if (ShouldHedge(response))
    Hedge();

if (ShouldFlat(response))
    Flat();
```

## 4. 输入、输出和状态

### 4.1 输入

| 输入 | 内容 |
|---|---|
| 行情 `MarketUpdateNew` | symbolID、symbol、bid/ask、数量、成交、时间戳、更新类型 |
| Instrument 状态 | 两腿盘口、tickSize、lotSize、合约乘数、交易时段 |
| 配置 | `ALPHA`、`AVG_SPREAD_AWAY`、`BEGIN_PLACE`、`LONG_PLACE`、`SHORT_PLACE`、`BID_SIZE`、`ASK_SIZE`、`BID_MAX_SIZE`、`ASK_MAX_SIZE`、`HEDGE_THRES`、`SLOP`、`FIX_SIZE`、`FADE_TICKS` |
| 持久化状态 | `daily_init.<strategyID>` 中的 `avgPx`、`ytd1`、`2day`、`ytd2`、`px1`、`px2`、`pnl`、`max_pnl` |
| 外部偏移 | `tValue`，来自 tvar 共享内存 |
| 订单回报 `ResponseMsg` | OrderID、Response_Type、Side、Price、Quantity、ErrorCode |
| 控制信号 | stop、squareoff、end-time |
| 时间 | 当前时间、交易时段、收盘前 3 分钟/1 分钟 |

这里的“配置”是 `tb_origin` 的旧 model/control/StrategyConfig 字段。新系统不做 PairArb 配置形式优化，继续沿用这些字段和文件形式；后面的 `PairConfig` 只是内部解析对象，不是新的外部配置协议。

### 4.2 输出

| 输出 | 内容 |
|---|---|
| 第一条腿报价单 | `SendBidOrder2` / `SendAskOrder2`，被动限价单 |
| 第一条腿撤单 | `SendCancelOrder` |
| 第二条腿对冲单 | `SendAskOrder2` / `SendBidOrder2`，`CROSS` 主动单 |
| 平仓单 | `Flat()` 中的反向第一条腿订单 |
| 状态 | `m_Active`、`m_wating_stop`、`m_onFlat`、`m_aggFlat`、两腿 netpos |
| 持久化 | `SaveMatrix2("../data/daily_init.<strategyID>")` |
| 监控 | `SendMonitorStratPos`、`SendMonitorStratPNL`、`SendMonitorStratDetail` |
| 日志 | TBLOG、ALOG |

策略输出是订单意图，不是成交；成交权威在 ORS。

这里第二条腿的 `CROSS` 是订单类型（IOC），不是 model 里的 `CROSS` 数值。基础 PairArb 的对冲价格偏移用 `SLOP`，不要用 model 的 `CROSS 3` 调对冲价。

### 4.3 当前状态标志

当前 C++ 没有显式状态枚举，主要靠：

```text
m_Active
m_wating_stop
m_aggFlat
m_onExit
m_onCancel
m_onFlat
```

可抽象为：

```text
INIT
  -> ACTIVE_QUOTING
  -> HEDGING
  -> ACTIVE_QUOTING
  -> WAITING_STOP
  -> STOPPED
```

更完整的状态：

```text
BOOTSTRAP
  加载配置、daily_init、两腿 Instrument

ACTIVE_QUOTING
  第一条腿报价，第二条腿只在需要时对冲

HEDGING
  第一条腿已成交，存在敞口
  第二条腿发 CROSS 对冲单

WAITING_STOP
  收到停止信号，撤第一条腿报价
  仍允许处理 ORS 回报和残余对冲
  当 exposure == 0 且无挂单 -> STOPPED

FLATTING
  收盘前/风险触发
  撤单、平敞口、保存状态

STOPPED / DEACTIVE
  m_Active = false
  不再主动报价
  迟到成交走反向平仓逻辑
```

当前代码对应：

| 触发 | 当前动作 |
|---|---|
| 启动 | 加载 `daily_init`，创建 `m_firstStrat`、`m_secondStrat` |
| `HandleSquareoff()` | `m_wating_stop = true`，撤单；敞口为 0 则 `HandleSquareoffNow()` |
| `exposure == 0` 且无挂单 | `HandleSquareoffNow()`；`m_Active=false`，保存 `daily_init` |
| 收盘前 3 分钟 | `EndTimeEpoch()` 撤单；净仓为 0 则停；否则等 10 个 tick 后强制停 |
| 收盘前 1 分钟 | `EndTimeAggEpich()` 设 `m_aggFlat/m_onExit/m_onCancel/m_onFlat`，`HandleSquareoffNow()` |
| `abs(currSpreadRatio - avgSpreadRatio) > tickSize * AVG_SPREAD_AWAY` | `HandleSquareoffNow()`，策略 deactive |
| 第二条腿报错/撤单异常 | `ShouldFlat()` 为 true，`Flat()` 反向处理第一条腿 |
| 拒绝次数 > 200 | `SetTargetValue()` 设置 `m_Active=false`、`m_onFlat=true` |

### 4.4 订单状态

订单状态不能直接沿用 `tb_origin` 的 `OrderStatus`。
`ExecutionStrategyStructs.h:20-33` 里的：

```text
NEW_ORDER
NEW_CONFIRM
NEW_REJECT
MODIFY_ORDER
MODIFY_CONFIRM
MODIFY_REJECT
CANCEL_ORDER
CANCEL_CONFIRM
CANCEL_REJECT
TRADED
INIT
```

只是 C++ 策略对象的本地视图，不是 ORS v4 的 wire 状态，也不是订单权威。

v4 必须分成三层：

#### 4.4.1 ORS 内部状态

```text
OrderInfo
m_ordLocalMap
m_ordExchMap
Qty / openQty
orderSent
```

这些由 ORS 持有：

```text
订单 map、撤单、终态、RMS、预扣
```

TradeBot 不复制这层状态，不把 `OrderInfo` 当作策略状态。

#### 4.4.2 Wire 事件

contract 只暴露 `ResponseType` 事件：

```text
NEW_ORDER_CONFIRM
NEW_ORDER_FREEZE
MODIFY_ORDER_CONFIRM / PENDING / REJECT
CANCEL_ORDER_CONFIRM / PENDING / REJECT
TRADE_CONFIRM
ORDER_ERROR
ORS_REJECT
RMS_REJECT
BUSINESS_REJECT
SIM_REJECT
ORDERS_PER_DAY_LIMIT_REJECT
ORDERS_PER_DAY_LIMIT_WARNING
ORDER_EXPIRED
STOP_LOSS_WARNING
NULL_RESPONSE
```

`ResponseType` 是事件，不是 canonical 状态。
contract 不提供 `OrderStatus`、`CancelState`、`filledQty`、`remainingQty`。

#### 4.4.3 TradeBot 策略订单视图

Pairwise 只维护派生的 `OrderView`：

```text
SUBMITTED
ACKED
PARTIALLY_FILLED
FILLED
CANCEL_PENDING
CANCELED
CANCEL_REJECTED
REJECTED
EXPIRED
FROZEN
```

`OrderView` 字段：

```text
orderId
clientOrderId
strategyId
legId
symbol
side
orderQty
cumulativeFilledQty
remainingQty
state
lastResponseType
lastExchangeOrderId
lastEventSequence
```

状态推导：

| ResponseType | OrderView 动作 |
|---|---|
| `NEW_ORDER_CONFIRM` | `ACKED` |
| `TRADE_CONFIRM` | `filled += quantity`；部分成交或 `FILLED` |
| `CANCEL_ORDER_PENDING` | `CANCEL_PENDING` |
| `CANCEL_ORDER_CONFIRM` | `CANCELED`，已成交部分保留 |
| `CANCEL_ORDER_REJECT` | 恢复之前状态，原订单继续有效 |
| `ORDER_ERROR` | `REJECTED` |
| `ORS_REJECT` / `RMS_REJECT` | `REJECTED` |
| `BUSINESS_REJECT` / `SIM_REJECT` | `REJECTED` |
| `ORDERS_PER_DAY_LIMIT_REJECT` | `REJECTED` |
| `ORDERS_PER_DAY_LIMIT_WARNING` | 只告警，不改状态 |
| `ORDER_EXPIRED` | `EXPIRED` |
| `NEW_ORDER_FREEZE` | `FROZEN` |
| `MODIFY_*` | 当前 ORS 不支持，按拒绝处理 |
| `STOP_LOSS_WARNING` | 只告警 |
| `NULL_RESPONSE` | 忽略 |

关键语义：

```text
NEW_ORDER_CONFIRM.quantity
  = 原始委托数量

TRADE_CONFIRM.quantity
  = 本次成交数量

CANCEL_ORDER_CONFIRM.quantity
  = 撤单路径相关数量，不能统一当作 filledQty
```

因此：

```text
remainingQty = orderQty - cumulativeFilledQty
```

不能用 `response.quantity` 直接当成交量或剩余量。

当前 ORS 的实现语义：

- `CANCEL_ORDER_REJECT` 只从 `OnErrRtnOrderAction` 产生一次。
- 撤单拒绝后原订单继续有效。
- `TRADE_CONFIRM` 是成交事件，不是终态。
- 全部成交由累计成交量达到 `orderQty` 推断。
- 当前 ORS 不发送 `CANCEL_ORDER_PENDING`。
- 当前 ORS 不支持 Modify。
- `AllTraded` 不单独发终态响应。

#### 4.4.4 FillLedger

订单状态和成交账本必须分开：

```text
OrderView   ：订单当前状态
FillLedger  ：实际成交事实
```

`FillLedger` 至少记录：

```text
orderId
legId
exchangeTradeId
fillQty
fillPrice
timestamp
eventSequence
```

原因：

- `TRADE_CONFIRM` 可能重复或乱序。
- 订单被拒绝前可能已有部分成交。
- 撤单后仍可能有迟到成交。
- `CANCEL_ORDER_REJECT` 不能丢掉已有成交。

当前 `OrsResponse` 没有独立 `tradeId`，Java 侧需要 SDK/Aeron envelope 提供单调事件序号，或使用订单号加交易所回报序号做幂等。

补充：`tb_origin` 的 `ResponseMsg` 确实有 `ExchangeTradeId` 字段：

```text
tb_origin/tbsrc/hftbase/CommonUtils/include/orderresponse.h:459
```

但 CTP 路径不可依赖这个字段：

- 公司 ORS 的 `OnRtnTrade` 没有填充 `ExchangeTradeId`
- `ResponseMsgSerializer::serialize` 没有序列化它
- v4 `OrsResponse` contract 没有该字段

所以不能把 `tb_origin` 的 `ExchangeTradeId` 当作 Java `FillLedger` 的可靠唯一键。成交去重应优先使用 SDK/Aeron envelope 的单调事件序号；如果暂时没有序号，只能退化为 `orderId + responseType + timestamp + price + quantity`，并明确其误判风险。

#### 4.4.5 Pairwise 的 ShouldHedge

`tb_origin` 依赖：

```cpp
pOrder->m_status == TRADED
```

Java 版改为：

```text
leg1OrderView.cumulativeFilledQty >= leg1OrderView.orderQty
```

或：

```text
leg1OrderView.state == FILLED
```

规则：

```text
部分成交 -> 只对冲已成交部分
全部成交 -> 进入 Hedge
CANCEL_ORDER_REJECT -> 原订单仍有效，不能认为第一腿没了
TRADE_CONFIRM 先于 NEW_ORDER_CONFIRM -> 先建视图，后补 ACK
```

## 5. 重要判断

### 5.1 数据质量

`Pairwise::MDCallBack:842-849`：

```cpp
if (first.bidPx[0] <= 0 || first.askPx[0] <= 0 ||
    second.bidPx[0] <= 0 || second.askPx[0] <= 0)
    return;

if (... > MAX_DOUBLE_VALUE)
    return;
```

`SendOrder:275-276` 还会检查两腿 bid/ask 非零。`CommonClient` 还会过滤 `tickLevel > m_level`、无效 tick、非显著更新。

### 5.2 报价方向

`SendOrder:283-285`：

```cpp
LongSpreadRatio1 =
    m_firstinstru->bidPx[level] - vwap_bid;

ShortSpreadRatio1 =
    m_firstinstru->askPx[level] - vwap_ask;
```

卖出第一条腿：

```cpp
// 289
if (ShortSpreadRatio1 >
    avgSpreadRatio + m_firstStrat->m_tholdAskPlace)
{
    // 发第一条腿卖单
}
```

买入第一条腿：

```cpp
// 350
if (LongSpreadRatio1 <
    avgSpreadRatio - m_firstStrat->m_tholdBidPlace)
{
    // 发第一条腿买单
}
```

`vwap_bid` / `vwap_ask` 来自第二条腿盘口，按 `FIX_SIZE` 累计深度计算：

```text
PairwiseArbStrategy.cpp:1307-1351
```

### 5.3 spread 均值和外部偏移

`MDCallBack:885-889`：

```cpp
avgSpreadRatio_ori =
    (1 - ALPHA) * avgSpreadRatio_ori
    + ALPHA * currSpreadRatio;

avgSpreadRatio = avgSpreadRatio_ori + tValue;
```

`currSpreadRatio` 是：

```cpp
mid1 - mid2
```

`tValue` 是外部共享内存的可调偏移。它只有第一条腿行情会更新。

### 5.4 库存偏斜

`SetThresholds:1283-1302` 根据第一条腿 netpos 调整报价阈值：

```text
netpos = 0：
  bidPlace = BEGIN_PLACE
  askPlace = BEGIN_PLACE

netpos > 0：
  更积极卖出，降低多头

netpos < 0：
  更积极买入，降低空头
```

报价价差不是固定值，而是随库存偏移。

### 5.5 订单数量和仓位限制

- `BID_SIZE` / `ASK_SIZE`：单次报价量
- `BID_MAX_SIZE` / `ASK_MAX_SIZE`：方向最大仓位
- `SUPPORTING_ORDERS`：允许的支持订单数
- `m_buyOpenOrders` / `m_sellOpenOrders`：在途订单数
- `m_tholdBidMaxPos` / `m_tholdAskMaxPos`：仓位上限

### 5.6 对冲判断

`Exposure:641-645`：

```cpp
exposure =
    m_firstStrat->m_netpos
    + m_secondStrat->m_netpos
    - m_secondStrat->m_sellOpenQty
    + m_secondStrat->m_buyOpenQty;
```

`ShouldHedge:741-794` 的主要条件：

1. 第一条腿完全成交
2. 第二条腿撤单或成交
3. `abs(exposure) >= m_hedge_thres_qty`
4. 距上次成交/对冲超过 10ms

对冲阈值在构造函数中：

```cpp
// PairwiseArbStrategy.cpp:130-131
int sz = max(max(m_thold->SIZE, m_thold->BID_SIZE),
             m_thold->ASK_SIZE);
m_hedge_thres_qty = m_thold->HEDGE_THRES * sz;
```

### 5.7 对冲价格

`Hedge:797-838`：

```text
exposure > 0：
  卖出第二条腿
  价格 = second.bidPx[0]
         - (++m_agg_repeat) * SLOP * tickSize
  类型 = CROSS

exposure < 0：
  买入第二条腿
  价格 = second.askPx[0]
         + (++m_agg_repeat) * SLOP * tickSize
  类型 = CROSS
```

限制：

```cpp
m_secondStrat->m_sellOpenOrders < 2
m_secondStrat->m_buyOpenOrders < 2
```

最多保留两个在途对冲单，避免重复超量对冲。

### 5.8 风控判断

- `AVG_SPREAD_AWAY`：价差偏离均值过多，直接 squareoff
- `REJECT_LIMIT = 200`：拒绝过多，停止
- `ShouldFlat`：第二条腿出现非流控错误时，平第一条腿
- `EndTimeEpoch`：收盘前 3 分钟撤单/停止
- `EndTimeAggEpich`：收盘前 1 分钟强制停止
- `MAX_DRAWN_DOWN`：当前只发送告警，没有直接触发停止
- `m_last_flow_control_time`：流控期间不新开对冲

## 6. 当前实现的缺口

1. 第二条腿行情不触发 `Pairwise::MDCallBack`。它只触发 `IndicatorCallBack -> SendOrder`，所以会影响报价，但不更新 spread EWMA。

2. `m_INDCallBack` 在 `m_MDCallBack` 之前。`CommonClient.cpp:772` 先触发 `SendOrder`，`781` 才触发 `Pairwise::MDCallBack`。第一条腿行情到来时，报价可能先使用上一笔 `avgSpreadRatio`，然后才更新均值。

3. `m_secondStrat->MDCallBack(up)` 收到的是第一条腿的 `up`。`PairwiseArbStrategy.cpp:864` 把第一腿行情传给第二腿的 `ExtraStrategy`，不是第二腿自己的行情。这会影响第二腿的 `m_ltp`/时间上下文，虽然第二腿的 `Instrument` 盘口已经由 `CommonClient` 更新。

4. 第二条腿没有被动报价。`SendOrder` 只给 `m_firstStrat` 发报价单；第二条腿只在 `Hedge` 中发 CROSS 单。所以这是“单腿报价 + 另一腿对冲”，不是双腿同时报价。

5. 原始价差没有统一的对冲比率/乘数归一化。代码有 `PRICE_RATIO`、`HEDGE_RATIO`、`LEG1_MULTI`、`LEG2_MULTI` 等字段，但基础 `PairwiseArbStrategy` 主要使用原始价格差。对同乘数的期货 calendar spread 可以工作，对跨品种/不同乘数就不够。

6. 收盘/风控检查依赖第一条腿行情。`EndTimeEpoch()` 和 `EndTimeAggEpich()` 在 `Pairwise::MDCallBack` 中调用。如果第一条腿长时间没有 tick，收盘停止逻辑可能不会及时执行。

7. `HandleSquareoffNow` 不保证双腿平仓。它主要是撤单、置 `m_Active=false`、保存 `daily_init`；不是严格的“双腿全部平掉”。真实平仓行为需要回放/实盘验证。

8. `daily_init` 是强依赖。构造函数找不到 `daily_init.<strategyID>` 会直接 `exit(-1)`，没有安全恢复路径。

## 7. 业务模型抽象

### 7.1 它赚什么钱

它赚的是：

```text
spread 均值回归
+ 第一条腿被动成交的价差
- 第二条腿主动对冲的滑点
- 手续费
- 基差/月差漂移
```

抽象模型：

```text
PairSpec:
  leg1  = quote leg
  leg2  = hedge leg
  hedgeRatio = k

Spread:
  S_t = P1_t - k * P2_t

Fair:
  μ_t = EWMA(S_t) + externalOffset

Quote leg1:
  sell if ask1 - k * vwapAsk2 > μ + askPlace
  buy  if bid1 - k * vwapBid2  < μ - bidPlace

After leg1 fill:
  exposure = q1 + k * q2 + pendingHedge
  if exposure > threshold:
      sell leg2 at bid2 - slippage
  if exposure < -threshold:
      buy leg2 at ask2 + slippage
```

当前代码相当于 `k = 1`，并使用 `vwap_bid`/`vwap_ask` 而不是简单 mid 作为第二条腿的参考价。

### 7.2 具体例子

假设：

```text
第一条腿：ag2506
第二条腿：ag2508
avgSpreadRatio = 50
ALPHA = 0.1
AskPlace = 3
tickSize = 1
SLOP = 1
HEDGE_THRES = 0.5
SIZE = 1
```

行情：

```text
ag2506 ask = 7805
ag2508 vwap_ask = 7750
```

计算：

```text
ShortSpreadRatio = 7805 - 7750 = 55
avgSpreadRatio + AskPlace = 50 + 3 = 53

55 > 53
-> 卖出第一条腿 ag2506
```

成交后：

```text
m_firstStrat->m_netpos = -1
exposure = -1
```

对冲：

```text
exposure < 0
-> 买入第二条腿 ag2508
-> 价格 = ag2508 ask + SLOP * tickSize
```

如果 `ag2508 ask = 7752`：

```text
买入价 = 7752 + 1 = 7753
```

成交后：

```text
m_secondStrat->m_netpos = +1
exposure = -1 + 1 = 0
```

结果：

```text
空 ag2506 / 多 ag2508
方向敞口为 0
剩余的是月差/基差风险，不是单边价格风险
```

利润来源：

```text
如果未来价差收敛/回归，
这对组合的 mark-to-market 会改善；
如果价差继续扩大，则浮亏。
```

它不是“成交瞬间锁定利润”的无风险套利，而是：

```text
用第二条腿把方向风险对冲掉，
保留 spread/月差风险。
```

### 7.3 可抽象的业务组件

| 组件 | 输入 | 输出 | 状态 |
|---|---|---|---|
| MarketView | 两腿行情 | 标准化盘口/VWAP | 最新 bid/ask/depth |
| SpreadModel | 两腿 mid/VWAP | `currSpread`、`avgSpread` | EWMA、tValue |
| QuotePolicy | spread、库存、配置 | 第一条腿报价/撤单 | 报价订单 |
| HedgePolicy | exposure、第二腿盘口 | 第二条腿 CROSS 单 | hedge group |
| Inventory | 成交回报 | 两腿净仓、pending | 仓位和成本 |
| RiskPolicy | 仓位、PnL、数据质量 | allow/stop/flat | active/waiting/stopped |
| ExecutionPort | OrderIntent | ORS 订单/回报 | 订单生命周期 |
| Audit | 所有事件 | 不可变事件流 | 可回放 |

目标效果：

```text
1. 方向净敞口始终接近 0
2. 只在 spread 偏离均值时承担风险
3. 对冲延迟和滑点可度量
4. 任何时刻都能解释“为什么报价/为什么对冲/为什么停止”
```

### 7.4 失效条件

| 失效条件 | 后果 |
|---|---|
| spread 发生结构性漂移，不再均值回归 | 一直反向，`AVG_SPREAD_AWAY` 触发停止 |
| 第二条腿流动性差/涨跌停/无法成交 | 敞口无法消除，对冲失败 |
| 第二条腿被拒单、流控、交易所断开 | 第一条腿裸敞口，需要平第一条腿 |
| 一条腿行情缺失、延迟、交叉盘口 | 报价基于错误价格 |
| 第一条腿没有 tick，第二条腿单独波动 | EWMA 和收盘检查不更新 |
| 合约换月/月差不稳定 | 基差风险，历史均值失效 |
| 乘数、最小变动价位、手续费不一致 | 价差计算和 PnL 错误 |
| 波动率骤升、跳空、新闻 | 对冲滑点扩大，被动腿被逆向选择 |
| 手续费/滑点大于 spread edge | 长期负期望 |
| 仓位/报单/交易所限制 | 无法建仓或对冲 |
| 收盘前流动性枯竭 | 无法平仓，隔夜风险 |

## 8. 可视化和第三方审计

### 8.1 不要只做 PnL 曲线

第三方最需要看的不是“赚了多少”，而是：

```text
为什么报价？
为什么这笔成交？
为什么这笔对冲？
对冲前敞口是多少？
对冲延迟多久？
对冲滑点多少？
当时数据是否有效？
```

可视化必须围绕决策链。

### 8.2 事件模型

每个事件至少包含：

```text
eventId
parentEventId
strategyId
legId
symbol
timestamp
eventType
marketSnapshotId
decisionId
hedgeGroupId
orderId
clientOrderId
side
price
qty
position
exposure
pnl
reason
```

事件类型：

```text
MARKET_TICK
SPREAD_UPDATE
QUOTE_DECISION
ORDER_INTENT
ORDER_ACK
ORDER_REJECT
FILL
CANCEL
HEDGE_DECISION
HEDGE_FILL
RISK_TRIGGER
STATE_CHANGE
STOP
RECONCILIATION
```

关键关联：

```text
leg1 fill
  -> hedgeGroupId
  -> leg2 hedge order
  -> leg2 fill
```

这样第三方才能证明“这笔第二条腿订单确实是在对冲那笔第一条腿成交”。

### 8.3 页面布局建议

```text
┌────────────────────────────────────────────────────┐
│ Pair Overview                                      │
│ Leg1 ag2506  B/A ...    Leg2 ag2508  B/A ...       │
│ State: QUOTING / HEDGING / WAITING_STOP            │
├────────────────────────────────────────────────────┤
│ Spread Chart                                       │
│  mid spread / EWMA / tValue / place bands          │
│  ▲ quote sell leg1   ▼ quote buy leg1              │
│  ● leg1 fill         ■ leg2 hedge fill             │
├────────────────────────────────────────────────────┤
│ Inventory / Exposure                               │
│  leg1 pos ███  leg2 pos ██  pending █  net 0       │
│  exposure over time                                │
├────────────────────────────────────────────────────┤
│ Order & Hedge Timeline                             │
│  leg1 order -> ack -> fill -> leg2 order -> fill   │
│  latency / slippage / reject                       │
├────────────────────────────────────────────────────┤
│ Decision Inspector                                 │
│  click marker: inputs, thresholds, rule, output    │
├────────────────────────────────────────────────────┤
│ Audit / Reconciliation                             │
│  strategy events vs ORS orders/trades              │
│  CTP account statement: outside TradeBot           │
└────────────────────────────────────────────────────┘
```

### 8.4 第三方审计能力

1. 不可变事件日志：追加写、序号、时间戳、哈希链。
2. 决策解释：每次报价/对冲记录输入快照、阈值、比较结果、输出订单。
3. 订单-成交对账：TradeBot 事件 vs ORS 订单/成交。CTP 账户持仓、资金和账户级 PnL 对账不在 TradeBot，由 ORS/运维负责。
4. PnL 归因：spread 捕获、对冲滑点、手续费、基差/月差、未对冲敞口。
5. 回放：从事件日志重放，得到与当时一致的决策和状态。
6. 独立只读接口：第三方不进入生产系统，只读事件流和审计报表。

### 8.5 技术选型

- 实时运维：OpenTelemetry + Prometheus + Grafana
- 审计事件：Kafka / PostgreSQL / Parquet，按 `strategyId + eventId` 存储
- 研究/复盘：React + Vega/Plotly，或 Superset
- 回放：事件存储 + 确定性状态机
- 不建议只靠 TBLOG 文本日志做审计

## 9. Java 对象模型和 TDD

### 9.1 迁移路线

A. 逐行翻译 C++：快，但把全局 `m_simConfig`、继承、隐藏虚调用、第二腿不对称、`daily_init` 文件依赖一起搬过去。不建议作为长期方案。

B. 纯领域模型 + Ports/Adapters：把策略决策、状态、订单意图抽成纯 Java 对象；ORS/CTP/DB/日志做适配器。推荐。

C. Java 只做壳，C++ 继续跑策略：适合只换运维/可视化，不适合策略迁移。

推荐 B：纯领域模型 + 单线程事件循环 + 事件溯源审计。

### 9.2 包结构

> 本节是 009/010 定稿前的研究草案。账本归属与 SPI 已由 `009`/`010` 确定：策略实例是订单/成交/仓位/PnL 的唯一写者，不设 `StrategyRuntime`，策略不返回 `StrategyDecision`，PnL/敞口公式内联在 `Position`/`PnlBook`。下面的包结构只保留与 010 一致的部分。

```text
domain/
  model/
    Instrument
    LegId
    Side
    OrderType
    MarketTick
    OrderBook
    ExecutionEvent
    OrderIntent
  state/
    LegState
    SpreadState
    Inventory
    Exposure
    RiskState
    OrderView
    OrderViewState
    FillLedger
  decision/
    QuoteDecision
    HedgeDecision
  policy/
    SpreadModel
    QuotePolicy
    HedgePolicy
    RiskPolicy
  service/
    PairArbStrategy
  port/
    MarketDataPort
    OrderGatewayPort
    ClockPort
    AuditPort
    StateStorePort
  runtime/
    EventLoop
```

核心对象：

`PairConfig` 是内部解析模型，不是新的外部配置格式。外部配置仍然来自旧 `model/control/StrategyConfig`；新系统只把它解析成 typed object。

```java
record PairConfig(
    String strategyId,
    Instrument leg1,
    Instrument leg2,
    double hedgeRatio,
    SpreadConfig spread,
    QuoteConfig quote,
    HedgeConfig hedge,
    RiskConfig risk
) {}

record MarketView(
    LegQuote leg1,
    LegQuote leg2
) {}

record Inventory(
    long leg1Pos,
    long leg2Pos,
    long leg2PendingBuy,
    long leg2PendingSell
) {}

record OrderView(
    OrderId orderId,
    LegId leg,
    long orderQty,
    long cumulativeFilledQty,
    long remainingQty,
    OrderViewState state,
    ResponseType lastResponseType,
    long version
) {}

record FillLedger(
    OrderId orderId,
    LegId leg,
    List<Fill> fills
) {}

record Fill(
    String exchangeTradeId,
    long qty,
    double price,
    long eventSequence
) {}

record OrderIntent(
    LegId leg,
    Side side,
    OrderType type,
    double price,
    long qty,
    String reason,
    String decisionId,
    String hedgeGroupId
) {}
```

`clientOrderId` 不由策略生成，由 `ExecutionCommandGateway` 分配（`009` §8）。

策略接口（与 `009` §4 一致，回调返回 `void`，策略自己更新账本）：

```java
public interface PairArbStrategy {
    void onStart(StrategyStartContext ctx);
    void onMarketData(MarketDataEvent event);
    void onExecutionEvent(ExecutionEvent event);
    void onTimer(TimerEvent event);
    void onControl(ControlEvent event);
    StrategyHealth health();
}
```

### 9.3 C++ 到 Java 的映射

| C++ | Java |
|---|---|
| `ExecutionStrategy` / `ExtraStrategy` 继承 | `PairArbStrategy` + `LegState` 组合 |
| `m_firstStrat` / `m_secondStrat` | `LegState leg1` / `LegState leg2` |
| `m_ordMap` / `m_totalOrderMap` | 策略内 `OrderBook` / `LegFillLedger` |
| `m_simConfig` 全局当前指针 | 显式 `PairConfig` / `StrategyContext` |
| `daily_init` 文件 | `StateSnapshot` + 事件日志 |
| `m_INDCallBack -> SetTargetValue -> SendOrder` 隐式虚调用 | `onMarketData -> QuotePolicy -> OrderIntent` 显式链路 |
| `m_orderIDStrategyMap` | `OrderRouter`：`orderId -> StrategyId/LegId` |
| `m_tvar` / `tValue` | `ExternalOffsetPort` |
| `m_ordType CROSS` | `OrderType.HEDGE_MARKETABLE_LIMIT` |

`daily_init` 是状态迁移源，不是配置，也不包含 open orders。新系统可以把它导入 `strategy_daily_state` / `strategy_daily_init_snapshot`；`tb_origin` 本身没有 open order 重启恢复。

### 9.4 状态机

#### 9.4.1 策略状态机

```text
BOOTSTRAP
  -> QUOTING
  -> HEDGING
  -> QUOTING
  -> WAITING_STOP
  -> STOPPED
```

并增加：

```text
QUOTING/HEDGING -> FLATTING -> STOPPED
QUOTING/HEDGING -> DEACTIVATED -> REVERSING -> STOPPED
```

| 当前 | 事件 | 条件 | 下一状态 | 动作 |
|---|---|---|---|---|
| QUOTING | leg1 fill | exposure > 0 | HEDGING | 发第二条腿卖单 |
| HEDGING | leg2 fill | exposure ≈ 0 | QUOTING | 继续报价 |
| QUOTING/HEDGING | stop | 有敞口/挂单 | WAITING_STOP | 撤第一条腿报价 |
| WAITING_STOP | exposure=0 | 无挂单 | STOPPED | 保存快照 |
| QUOTING/HEDGING | end-time | 到收盘 | FLATTING | 撤单/平敞口 |
| QUOTING/HEDGING | spread break | 超过 AVG_SPREAD_AWAY | DEACTIVATED | 停止/反向处理 |
| HEDGING | leg2 reject | 非流控错误 | FLATTING | 平第一条腿 |

#### 9.4.2 OrderView 状态机

`OrderView` 是 ORS 事件的派生视图，不是订单权威。

```text
SUBMITTED
  -> ACKED              NEW_ORDER_CONFIRM
  -> REJECTED           ORDER_ERROR / ORS_REJECT / RMS_REJECT ...

ACKED
  -> PARTIALLY_FILLED   TRADE_CONFIRM，累计成交 < orderQty
  -> FILLED             TRADE_CONFIRM，累计成交 >= orderQty
  -> CANCEL_PENDING     本地发撤单 / CANCEL_ORDER_PENDING
  -> FROZEN             NEW_ORDER_FREEZE

PARTIALLY_FILLED
  -> PARTIALLY_FILLED   TRADE_CONFIRM
  -> FILLED             累计成交 >= orderQty
  -> CANCEL_PENDING     本地发撤单
  -> EXPIRED            ORDER_EXPIRED

CANCEL_PENDING
  -> CANCELED           CANCEL_ORDER_CONFIRM
  -> CANCEL_REJECTED    CANCEL_ORDER_REJECT
  -> FILLED             TRADE_CONFIRM，累计成交 >= orderQty

CANCEL_REJECTED
  -> 之前的有效状态     原订单继续有效
```

| 当前 | 事件 | 下一状态 | 动作 |
|---|---|---|---|
| SUBMITTED | `NEW_ORDER_CONFIRM` | ACKED | 记录 ACK |
| SUBMITTED/ACKED | `TRADE_CONFIRM` | PARTIALLY_FILLED / FILLED | 累计成交量，更新 FillLedger |
| ACKED/PARTIALLY_FILLED | 本地撤单或 `CANCEL_ORDER_PENDING` | CANCEL_PENDING | 记录撤单请求 |
| CANCEL_PENDING | `CANCEL_ORDER_CONFIRM` | CANCELED | 保留已成交部分 |
| CANCEL_PENDING | `CANCEL_ORDER_REJECT` | 恢复之前状态 | 原订单继续有效，不能标记 REJECTED |
| SUBMITTED/ACKED | `ORDER_ERROR` / `ORS_REJECT` / `RMS_REJECT` | REJECTED | 记录错误码 |
| 任意未终态 | `ORDER_EXPIRED` | EXPIRED | 记录过期 |
| SUBMITTED/ACKED | `NEW_ORDER_FREEZE` | FROZEN | 等待后续状态 |

两个必须支持的边界：

```text
TRADE_CONFIRM 先于 NEW_ORDER_CONFIRM
  -> 先创建 OrderView 和 FillLedger
  -> 后收到 ACK 时补 ACKED 标记

CANCEL_ORDER_REJECT
  -> 恢复之前状态
  -> 不删除订单
  -> 不清空已成交 FillLedger
```

Pairwise 的 `ShouldHedge`：

```java
boolean leg1Filled(OrderView leg1) {
    return leg1.cumulativeFilledQty() >= leg1.orderQty();
}
```

不能使用：

```java
leg1.state() == TRADED
```

因为 ORS 不发送 canonical `TRADED`。

### 9.5 TDD

先测纯函数，不启动 Spring、不连 ORS。

```text
SpreadStateTest
  - 第一腿 tick 更新 EWMA
  - 第二腿 tick 不更新 EWMA
  - tValue 正确叠加

QuotePolicyTest
  - ask1 - vwapAsk2 > fair + askPlace -> 卖 leg1
  - bid1 - vwapBid2 < fair - bidPlace -> 买 leg1
  - 库存偏斜后阈值变化
  - 数据缺失/交叉盘口不发单

ExposureCalculatorTest
  - leg1 + leg2 - pendingSell + pendingBuy
  - 部分成交
  - 重复成交幂等

HedgePolicyTest
  - exposure > 0 -> 卖 leg2
  - exposure < 0 -> 买 leg2
  - |exposure| < HEDGE_THRES -> 不对冲
  - 已有 2 个在途对冲单 -> 不再发
  - SLOP/tickSize 价格正确

StateMachineTest
  - QUOTING -> HEDGING -> QUOTING
  - stop -> WAITING_STOP -> STOPPED
  - 收盘 -> FLATTING
  - leg2 reject -> FLATTING

OrderViewTest
  - SUBMITTED -> ACKED
  - TRADE_CONFIRM 先于 NEW_ORDER_CONFIRM
  - 重复 TRADE_CONFIRM 不重复加仓
  - 累计成交 == orderQty 才 FILLED
  - CANCEL_ORDER_REJECT 恢复之前状态
  - CANCEL_ORDER_CONFIRM 保留已成交部分
  - ORDER_ERROR 后保留已有 FillLedger

HedgeTriggerTest
  - leg1 部分成交不提前全量对冲
  - leg1 cumulativeFilled == orderQty -> ShouldHedge
  - CANCEL_ORDER_REJECT 后 leg1 仍可继续成交

ReplayTest
  - 用历史事件回放，OrderView 和订单意图一致
```

TDD 顺序：

```text
1. Instrument / MarketTick 校验
2. SpreadState / EWMA
3. Inventory / Exposure
4. QuotePolicy
5. HedgePolicy
6. RiskPolicy
7. OrderView / FillLedger
8. StateMachine
9. PairArbStrategy 编排
10. Replay / Shadow / SimNow
```

工具建议：

```text
JUnit 5
AssertJ
jqwik（property-based）
ArchUnit（包边界）
Testcontainers（DB/消息）
Fake ORS / Fake Clock
```

关键测试原则：

- `Clock` 注入，不使用系统时间
- `IdGenerator` 注入，订单 ID 可预测
- 事件幂等，重复回报不重复成交
- 只测纯领域，不把 ORS 连接放进单元测试
- 用事件回放做回归测试
- 用 shadow mode 比较 Java 和 C++ 的决策差异

### 9.6 迁移阶段

```text
阶段 1：纯领域模型 + 单测
阶段 2：回放 tb_origin 历史行情和订单，比较决策
阶段 3：Shadow 模式，实时行情但不发单
阶段 4：SimNow / ORS 模拟单
阶段 5：小仓位实盘
```

不要直接大爆炸替换。

## 10. 建议和待确认

建议 Java 首版采用：

```text
一个 PairArbStrategy
两个 LegState
SpreadModel
QuotePolicy
HedgePolicy
RiskPolicy
单线程 EventLoop
OrderGatewayPort + AuditPort
事件溯源状态和快照
```

不要照搬：

```text
ExecutionStrategy 继承
ExtraStrategy 双腿子类
全局 m_simConfig
隐藏的 IndicatorCallBack -> SetTargetValue -> SendOrder 虚调用
daily_init 文本文件
```

待确认：

```text
Java 首版是要严格等价当前 tb_origin 的行为，
还是按修正后的双腿模型实现？
```

建议选修正模型：第二条腿的行情只更新价格，但由显式事件驱动，不再依赖第一条腿的顶层回调；否则很多测试会把当前代码的已知缺陷固化成“正确行为”。

## 11. 附：当前 C++ 的代码事实与建议模型

| 关注点 | 当前 C++ | 建议模型 |
|---|---|---|
| 两腿 | 两个 `ExtraStrategy` 子对象 | 一个策略 + 两个 `LegState` |
| 报价触发 | `IndicatorCallBack -> SetTargetValue -> SendOrder` | `onMarketTick -> QuotePolicy` |
| 顶层行情回调 | 只有第一腿 | 两腿都可显式订阅；由策略决定是否更新 EWMA |
| 对冲触发 | ORS 回报 / `SendOrder` | 显式 `HedgePolicy` + 定时器 |
| 状态 | 布尔标志 + 全局当前配置 | 策略内部显式状态机（`Phase` / `StopStage`） |
| 订单 | `m_ordMap` / `m_totalOrderMap` | 策略内 `OrderBook` + 单一 `OrderState` |
| 持久化 | `daily_init` 文本文件 | `StateSnapshotStore`（`daily_init` + `posdetail`）+ `FactOutbox` |
| 审计 | TBLOG/监控 | 不可变事件流 + 决策追踪 |
| 多策略 | 全局 `m_simConfig` | `strategyId -> StrategyContext` |
| 线程 | Connector 回调线程 | 单线程 EventLoop + 显式事件队列 |
