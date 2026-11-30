# 210 — position 文件与 position table 全链路汇总：146 / 公司 ORS / tb_origin

> 对象：
>
> - 146 ORS：`/Volumes/DevDisk/146/3/dalong/infrastructure/China`
> - 146 TB：`/Volumes/DevDisk/146/3/TradeBot/TradeBot_China`
> - 公司 ORS：`/Volumes/DevDisk/fin/fromCompany/gitrepo/ors/China`
> - `tb_origin`：`/Volumes/DevDisk/git/tb_origin`
> - Qt5 GUI：`/Volumes/DevDisk/146/3/dalong/FromDaya/SkylineFL_GUI`
>
> 方法：只读源码、配置、脚本、日志；未运行二进制，未修改上述目录。
> 证据标记：**V** = 直接读源码/配置/日志确认；**I** = 由调用链/结构推断；**P** = 无法在归档中验证。
>
> 本文合并了原 209 的 146 深度调查与 210 的跨系统对比。

---

## 0. 一页结论

| 组件 | position 在哪里 | 启动 | 运行 | 停止/持久化 |
|---|---|---|---|---|
| 146 ORS | 进程内存 `mapContractPos` | 读硬编码 `position.csv` | 订单/成交回报更新；无定时查询 | 不写；外部 `reqPosAMd_sgitNew` 覆盖写 |
| 146 TB | 每个策略的 `m_netpos` | 正常为 0 | 自己的成交累计 | 正常策略不落盘；Butterfly 例外 |
| 公司 ORS | 进程内存 `mapContractPos` | 读配置 `POSITION_FILE` | 订单/成交回报更新；CTP 查询被禁用 | `Stop()` 写回 `POSITION_FILE` |
| tb_origin | 策略内 `m_netpos` / 策略级 position 文件 / `daily_init.<strategyID>` | 普通策略 0；部分策略读文件；Pair 读 daily_init | 成交累计；部分策略写策略级 position 文件 | 部分策略 `DumpPosition()`；Pair 在 `HandleSquareoffNow()` 写 daily_init |
| Qt5 GUI Position 表 | DataService `NetPnlInfo` | DataService 从成交开始累计 | 每 1 秒检查并推变更记录 | 无历史；`Position.csv` 只是元数据 |

一句话：

```text
146 ORS 与公司 ORS 都是“读 position.csv”的文件驱动型；
但公司 ORS 还会在正常 Stop 时写回，146 ORS 不写。

146 TB 没有可运行的 PairwiseArb，也没有 daily_init/ytd1/ytd2；
tb_origin 有可运行的 PairwiseArb 系列，并用 daily_init.<strategyID> 恢复净仓。
```

---

## 1. 先分清四套 position

| 表/文件 | 归属 | Key | 语义 |
|---|---|---|---|
| 146 ORS `mapContractPos` | ORS 进程 | `instrument` | 可平仓额度 + 开平选择 |
| 146 TB `m_netpos` | 每个策略 | 策略/合约 | 策略自己的成交净仓 |
| 公司 ORS `mapContractPos` | ORS 进程 | `instrument` | 与 146 ORS 同类，但可回写文件 |
| `tb_origin` position/daily_init | 每个策略 | strategyID / instrument | 策略级仓位恢复；不是 ORS 账户仓 |
| Qt5 GUI `PositionModel` | GUI 进程 | `m_symbol` | DataService 的账户/合约展示视图 |

它们没有自动对账。

---

## 2. 146 ORS

### 2.1 启动读 `position.csv`

源码：

```cpp
// 146/3/dalong/infrastructure/China/src/ORSServer.cpp:115-144
std::ifstream positionFile("/home/piyush/ORS_CHINA_extreme/log/position.csv");
if (!positionFile.good()) {
    ILOG(INFO) << "Unable to load position file";
} else {
    while (std::getline(positionFile, line, '\n')) {
        char* szName = strtok((char*)line.c_str(), ",");
        newPosition.ONLongPos    = atoi(strtok(NULL, ","));
        newPosition.todayLongPos = atoi(strtok(NULL, ","));
        newPosition.ONShortPos   = atoi(strtok(NULL, ","));
        newPosition.todayShortPos= atoi(strtok(NULL, ","));
        mapContractPos[std::string(szName)] = newPosition;
    }
    ILOG(INFO) << "Position file closed";
}
```

格式：

```text
instrument,ONLongPos,todayLongPos,ONShortPos,todayShortPos
```

实际日志有 `Position file closed`（`extremeors-log-20150629-08.01.01.log:9-12`）。【V】

2015-07-24 的实际文件：

```text
ag1512,8,0,8,0
cu1510,1,0,1,0
```

### 2.2 没有定时刷新，也没有 CTP 持仓查询

- 没有定时器/周期线程重读文件。
- 没有 `ReqQryInvestorPosition` / `OnRspQryInvestorPosition`。
- 登录后只做 `ReqSettlementInfoConfirm -> ReqQryInstrument`，查的是合约定义。
- 运行中只有下单和回报事件改内存表。

### 2.3 运行中更新

`SetCombOffsetFlag()`（`ORSServer.cpp:378-495`）：

```text
buy  -> todayShortPos 够 -> CloseToday
     -> ONShortPos 够    -> Close/CloseYesterday
     -> 都不够           -> Open

sell -> todayLongPos 够  -> CloseToday
     -> ONLongPos 够     -> Close/CloseYesterday
     -> 都不够           -> Open
```

平仓时预扣对应数量；`updatePosition()`（`:1070-1171`）在 `ORDER_ERROR` / `CANCEL_ORDER_CONFIRM` 回补，在开仓 `TRADE_CONFIRM` 累加今仓。平仓成交不重复加，因为下单时已预扣。

风险：

- 只按 `instrument`，没有 account/strategy 维度。
- 请求量大于 `today + ON` 时，整单按 `Open` 发，不拆“平可用仓 + 余量开仓”。
- 没有定时与柜台对账。

### 2.4 146 ORS 不写 `position.csv`

146 ORS 只有 `ifstream`，没有对 `position.csv` 的写入。真正写它的是外部：

```text
3/leon/bin/reqPositionFile.sh
  -> reqPosAMd_sgitNew w /home/leon/CL/config/.leonConfig.cfg
```

cron：

```text
# 2/var/spool/cron/root:4,5,13,14
10 8  * * 1-5  ./reqPositionFile.sh
11 8  * * 1-5  ./runORS_extreme_new.sh
20 20 * * 1-5  ./reqPositionFile.sh
21 20 * * 1-5  ./runORS_extreme_new.sh
```

### 2.5 `reqPosAMd_sgitNew` 的逻辑

按 `3/leon/SGITTools/reqPosAMd_sgit`：

```text
main.cpp:92-103
1. 读 argv[2] 的 .leonConfig.cfg
2. 起 MD SPI，writeContractFile()
3. 起 Trader SPI，登录，sleep(10)
4. ReqQryInvestorPositionDetail(NULL)
5. sleep(2)
6. argv[1] == "w" -> writePositionfile()
```

`OnRspQryInvestorPositionDetail()` 把 CTP `Volume` 写进 `totalLong/totalShort`；同时 `OnRtnTrade()` 按 offset/direction 累计 `openLongToday`、`closeLongToday`、`openShortToday`、`closeShortToday` 等。

最后写：

```text
ONLong     = totalLong  - openLongToday  + closeShortToday
todayLong  = openLongToday - closeShortToday
ONShort    = totalShort - openShortToday + closeLongToday
todayShort = openShortToday - closeLongToday
```

设计意图是“当前总持仓 + 本交易日私有流重放，拆成昨仓/今仓”。

已知风险：

- `OnRspQryInvestorPositionDetail` 是**赋值**不是累加。按 CTP 语义，同一合约/方向可能有多条 detail（不同 `OpenDate`/`TradeID`）；如果确实多条，后一条覆盖前一条，`totalLong/Short` 可能偏小。
- 不检查 `bIsLast`，不检查 `pRspInfo`；固定 `sleep(2)` 后就写文件。
- `fstream fs(positionFile, ios::out)` 截断文件；查询失败/回调未到，`mapContractPos` 为空时会写空文件。
- cron 是 `nohup ... &`，不等待、不检查退出码；查询/重放缓时 ORS 可能读到旧文件或空文件。

所以它是“会话初快照生成器”，不是强一致账户仓。

---

## 3. 146 TB

### 3.1 普通策略启动：不拿仓位，直接归零

```cpp
// 146/3/TradeBot/TradeBot_China/Strategies/ExecutionStrategy.cpp:76,102-104
Reset();
...
m_netpos = 0;
m_buyTotalQty = 0;
m_sellTotalQty = 0;
```

146 TB 源码里没有 `position.csv` 引用，也没有向 ORS/CTP 查询仓位。正常启动按空仓开始报价。

### 3.2 `--squareOff` 例外

读：

```text
../models/model.squareoff.list
```

格式：

```text
instrument netpos
```

代码在 `main/main.cpp:907-944`，把 `netpos` 灌进策略并置 `onExit/onCancel/onFlat`。这不是正常交易启动。

### 3.3 Butterfly 例外

`ButterflyStrategy` 读：

```text
../data/positions<strategyID>
```

写：

```text
../data/final_positions_<date>_<strategyID>
../data/final_PNL_<date>_<strategyID>
```

生产未启用。

### 3.4 PairwiseArb：有源码，但未编译、未接入工厂

146 确实有：

```text
146/3/TradeBot/TradeBot_China/Strategies/PairwiseArbStrategy.cpp
146/3/TradeBot/TradeBot_China/Strategies/include/PairwiseArbStrategy.h
```

但它不在 `Strategies/Makefile` 的 `SOURCES`（`:31-63`），目录里也没有 `PairwiseArbStrategy.o`；`main.cpp` 工厂没有 `PairwiseArb` 分支。结论：

```text
146 有 PairwiseArb 源码，但它是死代码/未编译，不可运行。
```

这个 146 版本读的是：

```text
../data/begin_prices_calendar_<strategyID>
```

不是 `daily_init.<strategyID>`。

### 3.5 TB 为什么需要仓位

**TB 是否真的需要仓位？需要。** 这不是可选展示字段，`m_netpos` 直接参与报价和风控：

- `SetThresholds()/SetLinearThresholds()` 按 `m_netpos` 分支，决定挂单距离和撤单距离（`ExecutionStrategy.cpp:367-419,461-510`）。
- `AggressivePassiveStrategy::SendOrder()`：净仓 0 时双边主动；净仓 >0 时买主动/卖被动；净仓 <0 时反过来（`AggressivePassiveStrategy.cpp:10-16`）。
- 被动/主动策略用 `m_netpos + m_buyOpenQty`、`-m_netpos + m_sellOpenQty` 判断是否达到 `MAX_SIZE`（`PassiveStrategy.cpp:91-136`、`AggressivePassiveStrategy.cpp:48-128`）。
- `HandleSquareoff()` 用 `m_netpos > 0` / `< 0` 决定平仓方向和数量；净仓为 0 时不会发出平仓单（`ExecutionStrategy.cpp:2270,2341-2359`）。
- `SimpleHedgingStrategy` 用 `portDelta + m_netpos` 计算总 delta（`SimpleHedgingStrategy.cpp:18`）。
- 未实现 PnL 也按 `m_netpos` 计算（`ExecutionStrategy.cpp:2004-2022`）。

所以正确说法是：

```text
TB 的策略需要仓位才能正确报价/风控/平仓；
但 146 的 TB 启动时不从 ORS/柜台拿仓位，而是假设从 0 开始。
```

这个假设只有在“启动前已经平仓”时成立。否则 TB 会按空仓报价，和 ORS/交易所的真实仓位不一致；而 ORS 又用另一张 map 决定开平，三套状态会互相打架。

最危险的后果是收盘/信号平仓：`HandleSquareoff()` 先判断 `m_netpos == 0`，再看 `m_netpos > 0 / < 0` 决定买卖方向和数量（`ExecutionStrategy.cpp:2270,2341-2359`）。如果实际有仓、TB 认为是 0，它**不会发出平仓单**，只会撤挂单/置 inactive。

这带来一个关键差异：

```text
TB 判断“我要平仓”  -> 发 SELL/BUY 请求
ORS 判断“这是平仓还是开仓” -> 用 ORS 自己的 mapContractPos 决定 offset
```

如果 TB 重启后 `m_netpos=0`、ORS 还保留旧仓，TB 可能按“开仓”逻辑发单，而 ORS 可能按自己的仓位把同一笔单解释成“平仓”。两边不会自动对齐。

### 3.6 146 没有 `daily_init`、`ytd1`、`ytd2`、`2day`

在 `146/3/TradeBot/TradeBot_China` 全树搜索：

```text
daily_init
ytd1
ytd2
2day
```

没有仓位语义命中。出现的 `avgPx` 是指标均价，不是 `daily_init` 字段。

所以：

```text
146 TB：没有 daily_init.<strategyID>，没有 ytd1/ytd2/2day
```

---

## 4. 公司 ORS

### 4.1 路径与定位

“公司 ORS”指：

```text
/Volumes/DevDisk/fin/fromCompany/gitrepo/ors/China
```

这是公司原始 China CTP ORS（C++，`china_ors_ctp`，`_USE_CTP_` 构建），不是：

- 146 ORS：`/Volumes/DevDisk/146/3/dalong/infrastructure/China`
- 我们重写的 `quantlink-ors`：`/Volumes/DevDisk/git/quantlink-new/quantlink-ors`

### 4.2 文件驱动

`ORSServer.cpp:108`：

```cpp
m_positionFile = cfg.getString("POSITION_FILE", "");
```

构造函数：

```cpp
// ORSServer.cpp:142
updatePositionFromFile();
```

`updatePositionFromFile()`：

```text
读 POSITION_FILE
-> symbol,ONLong,todayLong,ONShort,todayShort
-> mapContractPos
```

### 4.3 正常停止写回

```cpp
// ORSServer.cpp:239-250
void ORSServer::Stop()
{
    writePositionToFile();
    ...
    DoLoggOff();
    exit(0);
}
```

`writePositionToFile()`：

```text
mapContractPos -> POSITION_FILE
```

所以公司 ORS 是：

```text
启动读文件 + 运行中更新内存 + 正常 Stop 写回文件
```

`kill -9` 不触发 `Stop()`，不会写回。

### 4.4 CTP 查询被禁用

`ORSServer.cpp:1477-1495`：

```cpp
void ORSServer::ReqQryPosition()
{
    return; // modify by pqr 20230213
#ifndef _USE_CTP_
    ...
    ReqQryInvestorPositionDetail(...)
#endif
}
```

`OnRspQryInvestorPositionDetail` 也在 `#ifndef _USE_CTP_` 分支，CTP 构建不编译；`China/build.py` 又明确使用 `-D_USE_CTP_`。

因此：

```text
公司 ORS 的 CTP 构建不查 CTP 持仓；position 来自 POSITION_FILE。
```

`SIGUSR2` 仍会：

```cpp
// ORSServer.cpp:2998-3003
ReqQryPosition();       // 空实现
updatePositionFromFile();
```

即重新读文件。

### 4.5 `position.csv` 的生产者

公司代码库里能看到 `yd_ors_u50/yesterdayPosition.py`：

```text
PostgreSQL -> tbunit_position
  -> 按 product/exchange/open_unit='ors' 聚合 buy/sell
  -> position.csv
```

输出格式：

```text
instrument,buy,0,sell,0
```

对应 ORS 的：

```text
ONLong=buy, todayLong=0, ONShort=sell, todayShort=0
```

即“昨仓基线”，不是 CTP 实时查询。该脚本在 `yd_ors_u50` 目录，不在 `ors/China` 目录内；具体部署是否使用它，需要按现场配置确认。

### 4.6 公司 ORS vs 146 ORS

| 项 | 146 ORS | 公司 ORS |
|---|---|---|
| 读 `position.csv` | 是，硬编码路径 | 是，`POSITION_FILE` 可配置 |
| 运行中更新 | 是 | 是 |
| 正常 Stop 写回 | 否 | 是 |
| CTP 周期查询 | 否 | 否（`ReqQryPosition` 空实现） |
| `SIGUSR2` 重读 | 否 | 是 |
| `kill -9` | 不影响文件 | 丢失本次内存更新 |
| CSV 生产者 | `reqPosAMd_sgitNew`（CTP detail） | 可能是 `yesterdayPosition.py`（PostgreSQL） |

核心相同点：**都读 `position.csv`，都把它作为内存 `mapContractPos` 的初始来源。**

---

## 5. tb_origin

### 5.1 活跃的 PairwiseArb 系列

`tb_origin` 的 `tbsrc` 有可编译/接入的 PairwiseArb 系列：

```text
PairwiseArbStrategy.cpp
PairwiseArbCSOStrategy.cpp
PairwiseArbStrategyCffex.cpp
PairwiseArbCSOStrategyMN.cpp
PairwiseArbStrategyMN.cpp
...
```

`PairwiseArbStrategy` 构造时读：

```text
../data/daily_init.<strategyID>
```

字段：

```text
StrategyID 2day avgPx name1 name2 ytd1 ytd2
```

恢复逻辑：

```text
leg1 netpos = ytd1 + 2day
leg2 netpos = ytd2
```

保存：

```cpp
// PairwiseArbStrategy.cpp:1051-1066
HandleSquareoffNow()
  -> SaveMatrix2("../data/daily_init.<strategyID>")
```

即只在 `HandleSquareoffNow()` 写，不是每次成交写，也不是 `kill -9` 时写。

### 5.2 策略级 position 文件

`tb_origin` 还写策略级 position 文件，但不是 ORS 的 `position.csv`：

```text
../position/<strategyID>
../position/<strategyID>.<instrument>
```

例子：

- `MMFPassiveStrategy.cpp:615-636`：`../position/<id>`，内容 `instrument,netpos,cost,lowest`。
- `OptionQuotingStrategy.cpp:749-818`：`../position/<id>.<instrument>`，`KEY=VALUE`。
- `SimpleHedgingStrategy.cpp:78-140`：`../position/<id>.<instrument>`。
- `PassiveHedgingStrategy.cpp:469,512`：`../position/<id>`。
- `PassiveHedgingETFStrategy.cpp:505,548`：`../position/<id>`。
- `MMFPassiveStrategyClose.cpp:37-94`：读引用策略的 `../position/<refID>`。
- `TwapStrategy.cpp:297-319`：文件写入代码被注释，主要写 DB。

这些文件是策略自己的仓位/成本/PnL 恢复，不是 ORS 账户仓。

### 5.3 没有字面 `position.csv`

在 `tb_origin` 的 `tbsrc` / `tbsrc_no_ine` 源码中没有裸文件名 `position.csv` 的写入。`.claude/CLAUDE.md` 提到“daily_init vs CTP position.csv 自动修正”，但当前 C++ 源码里没有找到对应读取/修正实现；可能是部署脚本、另一个分支，或文档描述的旧流程。

### 5.4 tb_origin vs 146 TB

| 项 | 146 TB | tb_origin |
|---|---|---|
| PairwiseArb | 源码存在，未编译/未接入工厂 | 活跃，多套变体 |
| 普通策略初始仓位 | 0 | 0 |
| `daily_init.<id>` | 无 | Pair 策略有 |
| `ytd1/2day/ytd2` | 无 | 有 |
| 策略级 position 文件 | Butterfly 旧文件 | 多个策略有 |
| `position.csv` | 不读/不写 | 不写 ORS 的 `position.csv` |

---

## 6. Qt5 GUI 的 Position 表

### 6.1 GUI 侧：`PNLCollector` 订阅 DataService

Qt5 `Position` 构造时为每个交易所建一个 `PNLCollector`：

```cpp
// 3/dalong/FromDaya/SkylineFL_GUI/Position.cpp:23-35
for (int i = 0; i < AppConfig::getInstance().exchangeSize(); i++) {
    ConnectionDetails connDetails;          // 默认 127.0.0.1:20000
    ExchangeDetails exChangeDetails = AppConfig::getInstance().getExchange(i);
    collectors.push_back(std::shared_ptr<PNLCollector>(
        new PNLCollector(connDetails, exChangeDetails)));
    collectors[i]->DoWork();
    connect(collectors[i].get(), SIGNAL(DataBatchReady(const QString&)),
            this, SLOT(updatePNLData(const QString&)));
}
```

`PNLCollector` 发送 `NetPnlCommand` / `PNLAddSymbols`，然后按 `NetPnlInfo` 结构体读取：

```cpp
// 3/dalong/infrastructure/TradingSystemsGUI/PNLCollector.cpp:20-30
NetPnlCommand* theCmd = new NetPnlCommand();
theCmd->setExchangeType(m_ExchangeDetails.m_ExchangeType);
theCmd->setCommandType(NetPnlCommandType);
theCmd->setClientId((char*)m_ClientId.c_str());
theCmd->m_type = NetPnlSubType::PNLAddSymbols;
...
// PNLCollector.cpp:42-56
while (m_qsocket->bytesAvailable() >= sizeof(NetPnlInfo)) {
    m_qsocket->read((char*)&theInfo, sizeof(NetPnlInfo));
    m_NetPnlInfos.push_back(theInfo);
}
emit DataBatchReady(m_ExchangeDetails.m_ExchangeName);
```

`ConnectionDetails` 默认是 `127.0.0.1:20000`（`3/dalong/infrastructure/TradingSystemsGUI/ConnectionDetails.h:14-18`），对应 DataService 的 `configServiceChinaNew.xml` `ServerPort=20000`。

注意：`3/GUI/SH/GuiSettings.xml` 里的 `ServerPort=15213` 是 **GUI 的 ZMQ 控制面端口**，不是 Position 表用的 DataService 端口；Position 表始终走 `ConnectionDetails` 默认 20000。

### 6.2 DataService 侧：从 ORS 成交 + 行情算出来

DataService 的 `NetPnlStore` 监听：

1. `ServiceOrderDataStore::OpenPositionMessage`：成交变化；
2. `ServiceMDDataStore::MarketUpdateSignal`：行情变化，重算未实现 PnL。

```cpp
// 3/dalong/infrastructure/DataService/src/netpnlstore.cpp:28-56
connectWithParam(store, this, &NetPnlStore::handleUpdate,
                 ServiceOrderDataStore::OpenPositionMessage, temp);
...
connectWithParam(mdStore, this, &NetPnlStore::updatePnlInfo,
                 ServiceMDDataStore::MarketUpdateSignal, md);
```

`NetPnlStore` 自己维护一个内存表：

```cpp
// netpnlstore.h:33-38,102
typedef unordered_map<string, NetPnlInfo*> PnlList;
typedef unordered_map<string, PnlList> PnlMap;   // account -> tradingSymbol -> NetPnlInfo
unordered_map<char, PnlMap> m_netpnlInfo;         // exchange -> account -> symbol
```

这张表**不是**从 ORS 的 `mapContractPos` 或 `position.csv` 同步的，而是由 `OpenPositionMessage` 里的 `OrderInfo` 增删改：

- 第一次看到某 account+symbol 的成交：`insertAsNew()` 建 `NetPnlInfo`；
- 后续成交：`updateExisting()` 累加 `m_netBuyQty/m_netBuyVal` 或 `m_netSellQty/m_netSellVal`，再算 `m_netQuantity`、均价、已实现/未实现 PnL；
- 行情变化：`updatePnlInfo()` 用最新价重算未实现 PnL。

`OpenPositionMessage` 在**成交确认** `updateTradeConfirm()` 末尾发出（不是新单/撤单都会发）：

```cpp
// 3/dalong/infrastructure/DataService/src/serviceorderdatastore.cpp:854-856
OrderInfo orderinfo(reqMsg, respmsg);
invokeSignal(OpenPositionMessage, orderinfo);
```

`NetPnlStore::getData(clientId, pnlInfos)` 只是从这张内存表里做过滤和拷贝：

```cpp
// netpnlstore.cpp:466-518
- 按 clientId 找 clientExchangeList（该 GUI 订阅的交易所）
- 对每个 exchange，从 PnlRegisteredSymbolStore 取已注册 symbol
- 遍历 m_netpnlInfo[exchange][account][symbol]
- 按 isValidForAccount() 过滤账户权限
- 只把 m_isChanged == true 的记录 push 到 pnlInfos
```

所以 `getData()` 取的是 **DataService 自己按成交累计出来的 `m_netpnlInfo`**，不是 ORS 的 position table，也不是 CSV。

这些 `reqMsg/respmsg` 来自 ORS 的请求/响应 SHM，但部署上是**两层 DataService**：

```text
ORS SHM 3872/4872
  -> Streaming DataService（configStream_CTP.xml，端口 1732）
  -> Service DataService（configServiceChinaNew.xml，端口 20000）
  -> GUI PNLCollector（127.0.0.1:20000）
```

Streaming 层的 ORS 配置：

```text
# 3/infra/dataservice_deploy/configStream_CTP.xml:21-32
ORSREQ  Key=3872  Size=100000  ClientStoreKey=727272
ORSRES  Key=4872  Size=100000
```

Service 层通过 `ServiceOrderDataSender` 连到 `China` 的 `1732`：

```text
# 3/infra/dataservice_deploy/configServiceChinaNew.xml:42-46
Exchange Name=China, Port=1732, ExchangeType=57
```

`OrdersDataSource` 注册 ORS response/request 回调：

```cpp
// 3/dalong/infrastructure/DataService/include/ordersdatasource.h:83-110
shmMgr.registerResponseClient(orsResponseShmKey, orsResponseShmSize);
...
connectWithParam(&shmMgr, this, &OrdersDataSource::HandleOrderResponse,
                 ShmMgr::ORSResponseAvailable, resDummy);
connectWithParam(&shmMgr, this, &OrdersDataSource::HandleORSRequests,
                 ShmMgr::ORSRequestAvailable, reqDummy);
```

所以 GUI 的 Position 表最终来源是：

```text
ORS 成交回报（TRADE_CONFIRM）+ 对应请求元数据（account/symbol/lot/price）
  -> DataService ServiceOrderDataStore::updateTradeConfirm
  -> NetPnlStore（结合行情算 PnL）
  -> NetPnlInfo
  -> GUI PNLCollector
  -> PositionModel
```

它不是：

- ORS 的 `mapContractPos` 直接导出；
- TB 的 `m_netpos`；
- `position.csv` 的读取。

**一个关键限制**：DataService 默认没有从 ORS/CTP 拉期初仓位，`LoadPositions` 也是空的；`NetPnlStore` 只从它启动后收到的 ORS 成交事件开始累计。DataService 如果在中途重启，重启前的成交不会自动回放，GUI 的 Position 表会缺这段仓位，直到下一次 `LoadPositions`（未启用）或人工对账。不要把 GUI 表当成“账户真实持仓”的完整快照。

### 6.3 “会定时更新吗？”

分两层：

| 层 | 机制 | 频率 |
|---|---|---|
| DataService | `NetPnlCommandHandler` 在订阅循环里调用 `getData()`，推 `NetPnlInfo` | 每 1000 ms 检查一次；只推 `m_isChanged=true` 的记录 |
| GUI | `PNLCollector::ReadSocket()` 收到 TCP 数据后 `emit DataBatchReady`；`Position::updatePNLData` -> `PositionModel::SetData` | 事件驱动，无自己的 QTimer |

DataService 的推送循环：

```cpp
// 3/dalong/infrastructure/DataService/src/netpnlcommandhandler.cpp:47-72
while (m_shouldLive) {
    std::vector<NetPnlInfo> pnlInfo;
    if (!store->getData(m_cmd->getClientId(), pnlInfo)) { ... }
    for (int i = 0; i < pnlInfo.size(); i++) {
        cmdstream.write((char*)&pnlInfo.at(i), sizeof(NetPnlInfo));
    }
    std::this_thread::sleep_for(std::chrono::milliseconds(1000));
}
```

`getData()` 只返回 `m_isChanged` 为 true 的记录：

```cpp
// 3/dalong/infrastructure/DataService/src/netpnlstore.cpp:505-511
if (symbIter->second->m_isChanged) {
    pnlInfos.push_back(*(symbIter->second));
}
```

同时，只要 ORS 有新的成交，`NetPnlStore::handleUpdate()` 就立即重算；行情变化也会触发 `updatePnlInfo()` 重算，并把 `m_isChanged` 置 true。代码里没有在推送后清这个 flag，所以**一旦某个 symbol 有了记录，通常会随后每秒重复推送**；完全没有记录的 symbol 不会出现。

实际表现是：

```text
有成交/行情变化 -> 数值先变，m_isChanged=true
DataService 每秒 getData 一次，推送有变化的记录
GUI 收到就刷新
```

`OpenOrderMsgHub` 的 600 ms `QTimer` 只用于挂单/成交表，不是 Position 表：

```cpp
// 3/dalong/FromDaya/SkylineFL_GUI/OpenOrderMsgHub.h:31
const static int UPDATE_FREQUENCY = 600;
```

### 6.4 `Position.csv` 是什么

Qt5 GUI 启动时：

```cpp
// Position.cpp:14
PosModel->AddFromCsv();

// PositionModel.cpp:232-265
std::ifstream file("Position.csv");
...
m_Data[m_Rows][SymbolCol] = symbol;
m_Data[m_Rows][GroupCol] = group;
m_Data[m_Rows][MultCol] = mult;
m_Data[m_Rows][FeesCol] = fees;
m_Data[m_Rows][PNLCol] = "0";
```

它只填：

```text
Symbol, Group, Mult, Fees
```

并把 PNL 置 0；不填 Account、数量、均价、NetPosition。真正的 `Account/AvgBuy/NetBuyQty/NetSellQty/AvgSell/NetPosition/PNL` 来自 `SetData(NetPnlInfo)`：

```cpp
// PositionModel.cpp:180-190
m_Data[inIndex][AccountCol]  = inInfo.m_accountId;
m_Data[inIndex][AvgBuyCol]   = inInfo.m_buyAvgPrice;
m_Data[inIndex][NetBuyQtyCol]= inInfo.m_netBuyQty;
m_Data[inIndex][NetSellQtyCol]=inInfo.m_netSellQty;
m_Data[inIndex][AvgSellCol]  = inInfo.m_sellAvgPrice;
m_Data[inIndex][NetPosCol]   = inInfo.m_netQuantity;
```

`AddToCsv()` 存在但从未调用：

```cpp
// Position.cpp:68
//PosModel->AddToCsv();
```

所以用户在表里改的 Group/Mult/Fees 关窗即丢，不会写回 `Position.csv`。

部署目录 `3/GUI/SH/Position.csv` 实际存在，8 行：

```text
ag1512,AG,15,1.5
ag1506,AG,15,1.5
au1506,AU,1000,5.5
au1512,AU,1000,5.5
cu1505,CU,5,6.25
cu1506,CU,5,6.25
cu1507,CU,5,6.25
GCJ5,AU,6.12,6
```

它是“合约/分组/乘数/费率”表，不是仓位表。旧文档里“`3/GUI/SH` 没有 `Position.csv`”的说法与磁盘不符。

### 6.5 DataService 有没有别的仓位文件入口？

有可选机制，但 146 部署没有启用：

```text
# 3/infra/dataservice_deploy/configStream_CTP.xml:10
<LoadPositions></LoadPositions>
```

`OrdersDataSource` 只有在 `loadPosFile` 非空时才创建 `BroughtFwdPosReader`：

```cpp
// ordersdatasource.h:113-118
if (!streamConfig->loadPosFile.empty()) {
    m_BroughtFwdPosReader =
        new BroughtFwdPosReader(streamConfig->loadPosFile, m_orderID);
}
```

`BroughtFwdPosReader` 会把 CSV 行伪造成 `NEW_ORDER_CONFIRM + TRADE_CONFIRM`，让 `NetPnlStore` 形成期初仓位。但 146 的 `LoadPositions` 是空的，所以没有走这条路。

### 6.6 GUI Position 表的已知口径问题

`PositionModel::SetData()` 只用 `m_symbol` 做行键：

```cpp
// PositionModel.cpp:148-168
QString Symbol = theInfo.m_symbol;
theFoundIt = m_MapSymbolRow.find(Symbol);
```

而 DataService 的 `NetPnlStore` 的 key 是 `exchange + account + tradingSymbol`。因此：

- 同一 symbol 在不同 account/交易所会被 GUI 合并成一行；
- 后到的 `NetPnlInfo` 覆盖前一行的 Account/数量/均价；
- 表里的 Account 列不能当作该 symbol 的稳定归属。

这不是“数据源错了”，而是 GUI 侧展示层丢了 key 维度。

---

## 7. 最终对比

```text
146 ORS
  读 position.csv（硬编码）
  运行中内存更新
  不写回
  外部 reqPosAMd 从 CTP detail 生成

公司 ORS
  读 POSITION_FILE（可配置）
  运行中内存更新
  正常 Stop 写回
  CTP 查询禁用
  SIGUSR2 重读
  文件可能由 yesterdayPosition.py 从 PostgreSQL 生成

146 TB
  普通策略 m_netpos=0
  --squareOff 例外
  Butterfly 旧仓位文件
  PairwiseArb 源码存在但未编译
  无 daily_init/ytd1/ytd2/2day

tb_origin
  普通策略 m_netpos=0
  多个策略写 ../position/<id>
  Pair 策略用 daily_init.<id> 恢复/保存
  不写 ORS 的 position.csv
```

## 8. 对旧调查文档的修正

本次按 146 代码/文件重新确认后，需要修正以下说法：

| 旧文档 | 旧说法 | 修正 |
|---|---|---|
| `05-build-deploy-ops.md:365` | `position.csv` 是 ORS 唯一持久化持仓，启动时读、运行中写 | ORS **启动读**，运行中**不写**；文件由 `reqPosAMd_sgitNew` 在 08:10/20:20 覆盖写 |
| `05-build-deploy-ops.md:749` | `kill -9 ors` 会丢“最后一次 position.csv 写入” | ORS 不写该文件；被杀影响的是在途报单/回报，不影响外部已生成的 CSV |
| `06-security-lineage.md:373` | ORS 只覆盖写 30 字节快照 | ORS 只读；外部工具覆盖写 |
| `03-qt-gui.md:340` / `:903` | `3/GUI/SH` 没有 `Position.csv`，持仓表启动为空 | `3/GUI/SH/Position.csv` 实际存在（138 B，8 行）；启动时先显示元数据行，位置/PNL 再由 DataService 流填充 |
| `03-qt-gui.md:678` | 持仓数据来自 `PNLCollector` 推送，不是定时轮询 | 补全：DataService **每 1 秒**推一次快照；GUI 自身无定时器，收到即更新 |

其余旧文档中的大结论仍成立：

- TB 不读 `position.csv`；
- 正常 TB 重启 `m_netpos=0`；
- GUI 的 `Position.csv` 不是仓位表；
- 这些 position 账本没有自动对账。

---

## 9. 关键风险

1. **146 ORS 文件只读**：`position.csv` 过期时，ORS 仍按旧仓位选开平。
2. **公司 ORS 文件可回写**：`kill -9` 会丢内存中的最新变化；正常停止才写回。
3. **146 TB 启动空仓**：账户有仓时，策略按 0 报价，`HandleSquareoff()` 可能不平仓。
4. **146 PairwiseArb 是死代码**：有源码但未编译，不能当成生产能力。
5. **tb_origin 的 daily_init 只在 `HandleSquareoffNow()` 写**：`kill -9` 不落盘。
6. **GUI Position 表不是账户真相**：DataService 从中途成交开始累计，`Position.csv` 只是元数据。

---

## 10. 证据索引

### 146 ORS

```text
146/3/dalong/infrastructure/China/src/ORSServer.cpp:115-144   读 position.csv
146/3/dalong/infrastructure/China/src/ORSServer.cpp:378-495   SetCombOffsetFlag
146/3/dalong/infrastructure/China/src/ORSServer.cpp:1070-1171 updatePosition
146/3/leon/SGITTools/reqPosAMd_sgit/TraderSpi.cpp:93-125      ReqQryInvestorPositionDetail
146/3/leon/SGITTools/reqPosAMd_sgit/TraderSpi.cpp:310-341     OnRtnTrade
146/3/leon/SGITTools/reqPosAMd_sgit/TraderSpi.cpp:370-381     writePositionfile
2/var/spool/cron/root:4,5,13,14                               拉取/启动顺序
```

### 146 TB

```text
146/3/TradeBot/TradeBot_China/Strategies/ExecutionStrategy.cpp:76,102-104  Reset -> m_netpos=0
146/3/TradeBot/TradeBot_China/main/main.cpp:907-944                       --squareOff
146/3/TradeBot/TradeBot_China/Strategies/ButterflyStrategy.cpp:64-91      positions<id>
146/3/TradeBot/TradeBot_China/Strategies/ButterflyStrategy.cpp:579-663    final_positions/final_PNL
146/3/TradeBot/TradeBot_China/Strategies/PairwiseArbStrategy.cpp:21,58-64 begin_prices_calendar
146/3/TradeBot/TradeBot_China/Strategies/Makefile:31-63                  无 PairwiseArb
146/3/TradeBot/TradeBot_China/main/main.cpp:698-812                     无 PairwiseArb 工厂分支
```

### 公司 ORS

```text
ors/China/src/ORSServer.cpp:108          POSITION_FILE
ors/China/src/ORSServer.cpp:142          updatePositionFromFile()
ors/China/src/ORSServer.cpp:145-183      读文件
ors/China/src/ORSServer.cpp:185-211      写文件
ors/China/src/ORSServer.cpp:239-250      Stop -> writePositionToFile
ors/China/src/ORSServer.cpp:1477-1495    ReqQryPosition 空实现
ors/China/src/ORSServer.cpp:1315-1376    OnRspQryInvestorPositionDetail（Sgit only）
ors/China/src/ORSServer.cpp:2998-3003    SIGUSR2 重读
ors/China/build.py:18                    -D_USE_CTP_
yd_ors_u50/yesterdayPosition.py:46-79    PostgreSQL -> position.csv
```

### tb_origin

```text
tb_origin/tbsrc/Strategies/PairwiseArbStrategy.cpp:24-57     LoadMatrix2 daily_init
tb_origin/tbsrc/Strategies/PairwiseArbStrategy.cpp:1051-1066 SaveMatrix2 daily_init
tb_origin/tbsrc/Strategies/PairwiseArbStrategy.cpp:170-202   LoadMatrix2
tb_origin/tbsrc/Strategies/PairwiseArbStrategy.cpp:1095-1112 SaveMatrix2
tb_origin/tbsrc/Strategies/MMFPassiveStrategy.cpp:615-636   ../position/<id>
tb_origin/tbsrc/Strategies/OptionQuotingStrategy.cpp:749-818 ../position/<id>.<instrument>
tb_origin/tbsrc/Strategies/SimpleHedgingStrategy.cpp:78-140  ../position/<id>.<instrument>
tb_origin/tbsrc/Strategies/PassiveHedgingStrategy.cpp:469,512 ../position/<id>
tb_origin/tbsrc/Strategies/PassiveHedgingETFStrategy.cpp:505,548 ../position/<id>
tb_origin/tbsrc/Strategies/MMFPassiveStrategyClose.cpp:37-94 读引用策略 position
tb_origin/tbsrc/Strategies/TwapStrategy.cpp:297-319         文件写入被注释
```

### Qt5 GUI

```text
146/3/dalong/FromDaya/SkylineFL_GUI/Position.cpp:14,23-35
146/3/dalong/FromDaya/SkylineFL_GUI/PNLCollector.cpp:20-56
146/3/dalong/infrastructure/DataService/src/netpnlcommandhandler.cpp:47-72
146/3/dalong/infrastructure/DataService/src/netpnlstore.cpp:28-56,466-518
146/3/dalong/FromDaya/SkylineFL_GUI/PositionModel.cpp:142-208,232-265
3/GUI/SH/Position.csv 8 行元数据表
3/GUI/SH/GuiSettings.xml:7 ServerPort=15213（ZMQ，不是 DataService）
```
