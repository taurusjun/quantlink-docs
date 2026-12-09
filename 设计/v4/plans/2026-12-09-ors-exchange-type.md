# ORS Exchange_Type 解析与 SHFE 平今标志

- 状态：current
- 日期：2026-12-09
- 相关：`010-pairarb-strategy-java-design.md`、`2026-12-09-simnow-order-path.md`

## 现象

2026-12-08 夜间与会话内多轮实测（SimNow 142266，ag2612/ag2706）：

| 观测量 | 数据 |
|---|---|
| `ors.order.submitted` 的 offset | `OPEN` 29 笔、`CLOSE_TODAY` 28 笔 |
| `ors.order.rejected` 的 offset | `CLOSE_TODAY` 28 笔，`OPEN` 0 笔 |
| 成交 | 0 |
| 撤单拒因 | CTP `New not found for Cancel request` |
| 拒单 `error_code`/`error_message` | 空（本次已修，见 ors `6656629`） |

即「开仓全过、平今全拒、撤单找不到单」。

## 根因

两处独立缺陷，叠加在同一条链路上。

### 1. TradeBot 发的 `exchangeType` 是 0

`PairArbStrategy.submitOrder` 构造 `OrsOrderRequest` 时该位传 `(short) 0`：

```java
new OrsOrderRequest(orderId, symbol, symbol, 0, 0, "", 0, ...
    PositionDirection.OPEN, transaction(buy), (int) qty, 0, price, (short) 0,
    config.accountId(), clock.millis(), config.orsStrategyId());
```

`ORS` 侧把这个字段当「交易所代码」用，于是：

- `SetCombOffsetFlag` → `positionTable_.reserveForOrder(..., Exchange_Type == CHINA_SHFE)`
  判为「非 SHFE」；
- `SendCancelOrder` 的 `switch (requestRef.Exchange_Type)` 一个 case 都不命中，
  `req.ExchangeID` 保持空串 → 撤单报文缺交易所，CTP 回 `New not found`；
- 日志 `exchange_name` 打成 `UNKNOWN`。

### 2. `OffsetPolicy` 把 SHFE 写成 49

```cpp
return {exchangeType == 49 /* CHINA_SHFE */ ? THOST_FTDC_OF_CloseToday
                                            : THOST_FTDC_OF_Close, ...};
```

`CHINA_SHFE` 的真实取值是 `57`（`third_party/rms/common/marketupdateNew.h:81`），
`49` 是字符 `'1'`。这一行等于把 SHFE 分支整体关掉：ag（SHFE）的平今会被发成
`THOST_FTDC_OF_Close`（`'1'`），而 SHFE 不接受笼统的平仓标志。

权威实现（`company/tb_origin` + `ors/China/src/ORSServer.cpp:488`）是按
`request->Exchange_Type == CHINA_SHFE` 选 `THOST_FTDC_OF_CloseToday`，与我们
想表达的一致，只是常量写错了。

## 决策

**交易所语义归 ORS**（`1 account = 1 ORS`，ORS 持有 venue 侧事实），因此：

1. ORS 在受理请求时解析交易所，而不是要求每个客户端各带一份交易所映射：
   - 请求里的 `Exchange_Type` 落在已知集合（57/58/59/60/61/72）→ 直接用，`exchange_source=request`；
   - 否则用 `InstrumentID` 查 ORS 自己的合约表（`m_symbolMap`，来自
     `OnRspQryInstrument`），把 `ExchangeID` 字符串映射成代码，
     `exchange_source=contract`；
   - 查不到 → 不改写，记 `ors.order.exchange_unknown`，让下游按原值失败，
     不猜。
2. 修正 `OffsetPolicy` 的 SHFE 常量，与权威一致。
3. 不改 TCP/SBE 契约：`exchangeType` 仍是 uint8，客户端可以发 0 表示「按合约解析」。

选择 ORS 侧解析而不是给 TradeBot 加 `legAExchange` 配置的理由：合约的交易所是
venue 事实，ORS 已经从 `ReqQryInstrument` 拿到；让策略再配一遍会产生第二个真源，
且 ag/ag 跨期未来换交易所时两边会不一致。

## 影响

- 平今：SHFE 走 `CloseToday`，其余走 `Close`，与公司一致。
- 撤单：`ExchangeID` 由解析后的代码填充，不再发空交易所。
- 日志：`exchange_id` 不再是 `UNKNOWN`；新增 `exchange_source` 便于复查「这次是
  请求带的还是解析出来的」。
- 未改变：RMS 判定、账本、快照、响应过滤。

## 追加：时间戳单位（同日发现，同批修复）

同一轮实测里还有第二个阻塞：121 笔报价只有 27 笔到 CTP，其余被 RMS 以
`100107 total orders per second limit breached` 拒掉，而实际速率只有 2 笔/秒。

根因是单位：`rmschecks.cpp:85` 把配置的秒数乘 `NANO_SECONDS`，即频率窗口以**纳秒**计；
TradeBot 发的是毫秒时间戳，远小于窗口，于是每笔都被算进窗口，20 笔队列填满后永远超频。

修法：契约 `timestamp` = epoch 纳秒（与 ORS `nowNanos` 同源），SDK 默认值（原
`System.nanoTime()`）与 TradeBot 三处调用点一起改；ORS 对量级不符的请求告警一次
（`ors.order.timestamp_unit`），不做自动换算。

## 验证

在 190 上（SimNow 日盘 13:30–15:00）：

1. `ors.order.submitted` 的 `exchange_id=SHFE`，`exchange_source=contract`；
2. 平今单不再被判 SHFE-无关分支：CTP 拒因（若有）必须是业务原因，不能是
   「平仓标志/交易所」类；
3. 撤单成功，或拒因不含 `New not found`；
4. 出现 `fill → hedge → snapshot` 至少一条完整链。

命令与结果写进 `handoffs/2026-12-09-simnow-order-path.md`。
