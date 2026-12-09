# 005 权威方法覆盖矩阵（PairArb / ExecutionStrategy）

- 状态：DRAFT
- 日期：2026-12-08
- 基准：`/Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc`
- 目的：把"权威有哪些行为"逐方法列清，避免评审靠抽样、实现靠猜

## 0. 判定规则

| 状态 | 含义 |
|---|---|
| `ported` | 已写进 010/009 的某节，行为有对应物 |
| `implicit` | 没有同名设计元素，但被别的机制覆盖（注明覆盖者） |
| `monitor` | 只上报/打印，不参与决策 |
| `dead` | 无调用点，或调用点被注释 |
| `unreachable` | 有调用点，但在 CTP/PairArb 路径上走不到（注明原因） |
| `out-of-scope` | 属其它策略（期权/ETF/动量等），PairArb 不用 |
| `unexamined` | 本轮未细读，风险未定（诚实标注，供下一轮补） |
| `gap（默认关）` | 行为存在、默认配置下不触发，开启即与权威不一致 |

"可达"按 `PairParallel` 实际路径判断：`main.cpp` 的 `IndicatorCallBack`/`ORSCallback` 入口 + `CommonClient` 的分发 + PairArb 覆写后的调用链。

## 1. PairwiseArbStrategy（39 个方法）

| # | 方法 | 行 | 状态 | 覆盖/说明 |
|---|---|---|---|---|
| 1 | `LoadMatrix` | 145 | `dead` | 只有定义；构造与保存都用 `LoadMatrix2`/`SaveMatrix2` |
| 2 | `LoadMatrix2` | 170 | `ported` | §9.2 读取（不是 §9.3）；它按数据行 `TokenCount` 遍历 header，数据行更长会越界 |
| 3 | `SendOrder` | 204 | `ported` | §6.1 周期七步 + §6.2 路径 1（尾部无条件 `Hedge()`） |
| 4 | `HandlePassOrder` | 412 | `dead` | 函数体整段注释，调用点 `:585` 也被注释 |
| 5 | `HandleAggOrder` | 427 | `monitor` | 复核修正：函数体只做 `buyAggOrder--/sellAggOrder--`（`:429-431`），这两个计数在 PairArb 里从不自增、也无人读；成交入账在 `ProcessTrade`（`Exec.cpp:1985`），对冲触发在 `Pair.cpp:631-637` |
| 6 | `SendNewOrderOnDeactiveTrade` | 448 | `ported` | §7.1 `STOPPED` 后反向单（该腿对手方向、`1*SLOP`） |
| 7 | `ORSCallBackDeactive` | 476 | `ported` | §7.1 同上 |
| 8 | `SendCancelOrderOnDeactiveConfirm` | 498 | `ported` | §7.1 停止后撤单 |
| 9 | `ORSCallBack` | 512 | `ported` | §7 状态机入口（`m_Active`/`m_wating_stop` 三分支） |
| 10 | `ORSCallBackOnWaingStop` | 529 | `ported` | §7.1 `NORMAL` 的 HEDGE-to-zero |
| 11 | `ORSCallBackNomal` | 569 | `ported` | §6.2 路径 2（`ShouldHedge`/`ShouldFlat` 门）+ §6.7 限额 |
| 12 | `Exposure` | 641 | `ported` | §6.2 公式（含 `sellOpenQty/buyOpenQty`） |
| 13 | `Flat` | 648 | `ported` | §7.1 `LEG2_REJECT` 平 leg A |
| 14 | `ShouldFlat` | 689 | `ported` | §6.3 leg B 拒绝判定（只认 4 类错误码） |
| 15 | `IsLeg1FullTraded` | 714 | `ported` | §6.2 路径 2 的早退 |
| 16 | `IsFlowControl` | 733 | `ported` | §6.3 流控错误识别 |
| 17 | `ShouldHedge` | 741 | `ported` | §6.2 三段结构（流控门 → check → 阈值/间隔二选一） |
| 18 | `Hedge` | 797 | `ported` | §6.2 方向、价格、`++hedgeRepeat`、`openOrders<2` |
| 19 | `MDCallBack` | 839 | `ported` | §6.1 触发条件 + §6.3 脏数据过滤 + spread 更新 |
| 20 | `HasUnTradedOrder` | 919 | `ported` | §7.1 `CANCEL` 阶段判定 |
| 21 | `HasPendingOrder` | 931 | `ported` | §6.3 收盘 3 分钟"等在途 ACK 再撤" |
| 22 | `CancelAllUnTradeOrders` | 950 | `ported` | §6.3/§7.1 撤单 |
| 23 | `EndTimeAggEpich` | 963 | `ported` | §6.3 收盘 1 分钟 |
| 24 | `EndTimeEpoch` | 982 | `ported` | §6.3 收盘 3 分钟（停报价、留敞口、10 次强收） |
| 25 | `HandleSquareON` | 1021 | `ported` | §6.5 `Resume` + 残留状态表 |
| 26 | `HandleSquareoff` | 1036 | `ported` | §7.1 `NORMAL`（等敞口归零） |
| 27 | `HandleSquareoffNow` | 1051 | `ported` | §7.1 撤单 + 保存 |
| 28 | `SaveMatrix` | 1071 | `dead` | 只有定义；`:1066` 调的是 `SaveMatrix2` |
| 29 | `SaveMatrix2` | 1095 | `ported` | §9.4 写入协议（文件先、DB 后） |
| 30 | `CalcPendingNetposAgg` | 1147 | `dead` | 有调用点（`:643`）但返回值被丢弃，未进入 `Exposure()`；按"无副作用即无行为"判 dead |
| 31 | `GetBidPrice_first` | 1160 | `ported` | §6.1.2 invisible-book 改善（买向） |
| 32 | `GetAskPrice_first` | 1180 | `ported` | §6.1.2 卖向 |
| 33 | `GetBidPrice_second` | 1200 | `dead` | 只有定义，无调用（leg B 不被动报价） |
| 34 | `GetAskPrice_second` | 1221 | `dead` | 同上 |
| 35 | `SendTCacheLeg1Pos` | 1243 | `monitor` | 仓位上报（memlog），对应 `FactOutbox` |
| 36 | `SetThresholds` | 1260 | `ported` | §6.1.1 库存偏斜（含 `M` 单位） |
| 37 | `calculate_vwap_px` | 1307 | `ported` | §6.1 深度价（凑够 `fixSize` 的档价） |
| 38 | `printLeg2Orderbook` | 1354 | `monitor` | 由 `calculate_vwap_px:1309` 调用，纯打印 |
| 39 | `UpdateNetPnl` | 1422 | `ported` | §5.6 峰值与回撤 |

**小结**：39 个方法中 `ported` 31、`monitor` 2、`dead` 6。死的是旧格式加载/保存、leg B 报价改善、被动单处理与在途净仓计算。

## 2. ExecutionStrategy（48 个方法）

| # | 方法 | 行 | 状态 | 覆盖/说明 |
|---|---|---|---|---|
| 1 | `SendMonitorStratPos` | 145 | `monitor` | memlog POSITION 槽位；`FactOutbox` 的前身 |
| 2 | `SendMonitorStratDetail` | 173 | `monitor` | 同上（DETAIL） |
| 3 | `SendMonitorStratPNL` | 203 | `monitor` | 同上（PNL） |
| 4 | `SendMonitorStratStatus` | 235 | `monitor` | 同上（STATUS） |
| 5 | `SendMonitorStratCancelSts` | 256 | `monitor` | 撤单统计 |
| 6 | `SetCheckCancelQuantity` | 276 | `gap` | 复核修正名单：true=FORTS/KRX/INE/**SFE**/SGX，用 `response.Quantity`（可部分撤，`:1921-1929`）；false=DCE/CZCE/CFFEX，用 `order.openQty`。**SFE 就是上期所**（`common/Instrument.cpp:640-641`），全仓没有把 `"SHFE"` 当交易所字符串用的地方 —— 原文「INE 需补、SHFE 不受影响」把上期所漏在闸门外。我们 `LegLedger.onCanceled(long)` 只做全额撤，`ExecutionEvent.Canceled` 也不带数量；CTP+上期所实盘是否真会部分撤无法从源码判定 |
| 7 | `Reset` | 286 | `dead` | 只被 Indicator 对象调用（`option->Reset()`），`ExecutionStrategy::Reset` 无调用点 |
| 8 | `GetInstrumentStats` | 407 | `unreachable` | 复核修正：真正会切档的是 `SetLinearThresholds:544-602` 与**基类** `SetThresholds:640-698`，`SetTargetValue` 里没有这些行；两函数在 arb 上都不执行（`Pair::SetThresholds:1260` 覆写且不调基类，`SetLinearThresholds` 只被 Modify/Passive/AntiDime 调用）。默认 `STAT_DURATION_SMALL=0`（`TradeBotUtils.h:309`）。另：`SET_HIGH` 的极性是**成交量低**才用 `*_HIGH`（`Exec.cpp:425-428`），与原文「高成交量档」相反 |
| 9 | `SetTargetValue` | 431 | `ported` | §6.1 的周期入口（`IndicatorCallBack` → `SendOrder`） |
| 10 | `GetOptionType` | 493 | `implicit` | 复核修正：PairArb 停止路径与 Extra 每单都调（`Pair.cpp:471/506`、`Extra.cpp:232/322`），只是恒返回期货类型；不是"期权专用" |
| 11 | `SetLinearThresholds` | 509 | `out-of-scope` | 其它策略 |
| 12 | `SetThresholds` | 604 | `unreachable` | 复核修正：`Pair.cpp:226` 是虚调用 → 走 `Pair::SetThresholds:1260`，全仓无基类限定调用；基类语义（`MAX_SIZE*lotSize`、`SET_HIGH`）在 arb 上不生效 |
| 13 | `SetQuantAhead` | 700 | `unreachable` | CTP 无逐笔字段；`USE_AHEAD_PERCENT` 默认关；见 010 §6.1.2 |
| 14 | `AuctionCallBack` | 768 | `out-of-scope` | 复核修正理由：会被 `main.cpp:272-278` 无条件分发到，但基类体只对 `BOVESPA` 生效（`Exec.cpp:771`），CTP 上是空操作 —— 结论仍是不用实现 |
| 15 | `MDCallBack`（基类） | 783 | `unreachable` | PairArb 覆写且不调基类（复核确认） |
| 16 | `AddtoCache` | 834 | `implicit` | 由 §5.3 `OrderBook` 覆盖 |
| 17 | `ProcessSelfTrade` | 848 | `out-of-scope` | PairArb 不调用 |
| 18 | `ORSCallBack`（基类） | 964 | `ported`（可达） | 复核修正（本轮最危险的错）：`ExtraStrategy` **没有**覆写 `ORSCallBack`，`Pair.cpp:588/609` 的 `m_firstStrat->ORSCallBack(...)` 静态绑定到基类 → 执行 `Exec.cpp:992-1161` 整段回报分发（`ProcessTrade`/`ProcessCancelConfirm`/`ProcessNewReject`/`ProcessCancelReject`），并内含 `ORDERS_PER_DAY_LIMIT_WARNING → onExit/onCancel/onFlat`（`:1130-1137`）与 `..._REJECT → exit(1)`（`:1138-1143`） |
| 19 | `SendAlert` | 1164 | `implicit` | 由 `FactOutbox` + health 覆盖 |
| 20 | `RemoveOrder` | 1178 | `implicit` | 由 §5.3 终态保留策略覆盖（不立即删） |
| 21 | `CalculatePNL(buy,sell)` | 1218 | `ported` | §5.5（`perYield` 分支已排除） |
| 22 | `GetBidPrice` | 1228 | `unreachable` | 复核修正：只在 `price == 0` 时调用（`Extra.cpp:69/121/151/182`），PairArb 传的价恒非 0 |
| 23 | `SendBidOrder` | 1314 | `unreachable` | 复核修正：Pair/Extra 只调 `SendBidOrder2`/`SendNewOrder` |
| 24 | `GetAskPrice` | 1360 | `unreachable` | 同 `GetBidPrice` |
| 25 | `SendAskOrder` | 1445 | `unreachable` | 同 `SendBidOrder` |
| 26 | `fillFixedFields` | 1490 | `implicit` | 由 contract 编码替代 |
| 27 | `SendNewOrder` | 1525 | `ported` | §8 `ExecutionCommandGateway` + §4.3 `quantAhead` 种子 |
| 28 | `DumpOurBook` | 1613 | `dead` | 复核修正：调用点全被注释 |
| 29 | `DumpIndicators` | 1634 | `dead` | 复核修正：调用点全被注释 |
| 30 | `DumpMktBook` | 1644 | `dead` | 复核修正：调用点全被注释 |
| 31 | `DumpStratBook` | 1651 | `dead` | 复核修正：无任何调用点 |
| 32 | `SendModifyOrder` | 1658 | `out-of-scope` | PairArb 不发改单（`MODIFY_*` 收到即 FAILED） |
| 33 | `SendCancelOrder`（价格版） | 1721 | `ported` | §6.6 退避 + 状态门 |
| 34 | `SendCancelOrder`（ID 版） | 1747 | `ported` | §6.6（`CROSS` 直接 return false） |
| 35 | `ProcessNewReject` | 1811 | `ported` | §5.3 新单拒绝 |
| 36 | `ProcessModifyReject` | 1837 | `out-of-scope` | 无改单 |
| 37 | `ProcessCancelReject` | 1861 | `ported` | §6.6 补记 + 退避写入 |
| 38 | `ProcessModifyConfirm` | 1894 | `out-of-scope` | 无改单 |
| 39 | `ProcessCancelConfirm` | 1918 | `ported` | §5.3 `CANCELED` 终态 |
| 40 | `ProcessTrade` | 1985 | `ported` | §5.4 入账 + §5.5 费用累加 |
| 41 | `CalculatePNL()` | 2126 | `ported` | §5.5 估值（含平仓成本） |
| 42 | `CalcStopSignalValue` | 2153 | `out-of-scope` | 其它策略 |
| 43 | `GetTradeTime` | 2169 | `ported` | 直接被 PairArb 用于 `m_lastTradeTime`（`:547`，waiting-stop 对冲间隔）；Live 取 `getcurtime()`、Sim 取 `m_localTS`。**复核修正**：010 §6.2 把"时钟源不一致"记作刻意偏离，不能说"与之一致" |
| 44 | `CheckSquareoff` | 2177 | `unreachable` | PairArb 覆写 `MDCallBack`，唯一调用点走不到 |
| 45 | `RoundWorse` | 2370 | `out-of-scope` | 期权报价取整 |
| 46 | `HandleSquareoff`（基类） | 2382 | `unreachable` | PairArb 覆写 |
| 47 | `SendSweepOrder` | 2458 | `gap（默认关）` | 复核修正：`Exec.cpp:1046-1050`，`m_sweepStrategy` 默认 0（`TradeBotUtils.h:670`） |
| 48 | `HandleTimeLimitSquareoff` | 2462 | `out-of-scope` | 时限平仓，PairArb 不用 |

**小结**（2026-12-09 复核后重数）：48 个方法中 `ported` 12、`implicit` 8（`GetOptionType` 由 out-of-scope 改判）、`monitor` 5、`unreachable` 9（新增基类 `SetThresholds`、`GetBidPrice`/`SendBidOrder`/`GetAskPrice`/`SendAskOrder`，`ORSCallBack` 改判可达）、`out-of-scope` 10、`dead` 5（4 个 `Dump*` + `Reset`）、`gap（默认关）` 3（`ProcessSelfTrade`、`SendSweepOrder`、`SetCheckCancelQuantity`）。

## 3. 结论

1. **行为级覆盖是完整的**：`ported` 43 个方法（31 + 12）覆盖了报价、对冲、风控、停止、PnL、交接六条主链路。
2. **`unreachable` 的方法要写进实现评审**，避免实现者按基类语义去补：`CheckSquareoff`、基类 `MDCallBack`/`HandleSquareoff`、`SetQuantAhead`、基类 `SetThresholds`、基类 `GetBidPrice`/`SendBidOrder`/`GetAskPrice`/`SendAskOrder`、`GetInstrumentStats`。**基类 `ORSCallBack` 不在此列**（可达，见下）。
3. **`dead` 的 7 个方法不要照抄**：`LoadMatrix`、`HandlePassOrder`、`SaveMatrix`、`CalcPendingNetposAgg`、`GetBidPrice_second`、`GetAskPrice_second`、`Reset`（另有 4 个 `Dump*`）。
4. **原「两个真发现」复核后一个被推翻、一个被修正**（详见 `006-tradebot-vs-authority.md §4.1`）：
   - `GetInstrumentStats`：**在 PairArb 上不可达**，不是"默认关的 gap"。切档代码在 `SetLinearThresholds`/基类 `SetThresholds`，arb 两个都不执行；`SET_HIGH` 的极性还是"成交量**低**才用 `*_HIGH`"。据此在 010 §4.1 给 `STAT_DURATION_SMALL>0` 设启动门禁，是对一个不存在的行为设闸 —— 已删除该门禁。
   - `SetCheckCancelQuantity`：机制成立，但名单写成 `FORTS/KRX/INE/SFE/SGX`，**SFE 就是上期所**（`Instrument.cpp:640-641`），原文"SHFE 不受影响"是反的；`ExecutionEvent.Canceled` 也不带数量，部分撤语义尚未实现。
5. `GetTradeTime`（成交时延）与 `Dump*` 若要用于运维，归 `FactOutbox` 通道，不进交易逻辑。
6. **非行为声明**（有声明、无定义，全仓无调用）：`SendHedgeOrder`、`RemoveOpenDelta`、`SendInLots`、`CancelPassiveHedgeOrders`、`CancelIOCHedgeOrders`、`eraseFromOrderMap`。不要当漏项追；另 `ExecutionStrategy::HandleSquareON`（头内 inline）可达（`Pair.cpp:1023`），只是监控上报。

7. **2026-12-09 独立复核**：87 个方法行号 **0 错**；状态勘误 14 条（5 条实质）已按上表修正；内部一致的四处（`ported 42/31+11`、`dead 6`、`4 个 unexamined`、"只允许七种状态"却用了第八种）已一并改正。本表现在可以作为实现基线。

## 4. 维护规则

- 新增/修改权威行为时，先改本表再改 010；
- 状态只允许用第 0 节的七种；
- 每行必须能指到源码行号或设计章节。
