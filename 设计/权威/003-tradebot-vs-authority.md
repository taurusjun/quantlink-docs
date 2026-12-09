# 003 TradeBot 与权威对照

> 编号沿革：原 `006-tradebot-vs-authority.md` → `004` → `003`（2026-12-09 目录重整）。

- 状态：current
- 日期：2026-12-09
- 权威：`quantlink-legacy/company/tb_origin/tbsrc`
- 对象：`Strategies/PairwiseArbStrategy.cpp`、`Strategies/ExtraStrategy.cpp`、`main/TradeBotUtils.cpp`

## 1. 输入文件

| 输入 | 权威读取点 | 我们 | 状态 |
|---|---|---|---|
| 全局 INI（`EXCHANGES` + 每交易所段） | `main.cpp:455` `Configfile::LoadCfg` | `--config`，段内是 Aeron 流而不是 SHM key | 形状对齐，传输字段不同（本地事实） |
| control 行 | `TradeBotUtils.cpp:1872/1901` | `--control`，`ControlFile` | 腿 A `[0]/[2]`、腿 B `[7]/[8]` 对齐；**8 token 有差异**：权威视作双腿（腿 B 无交易所，`:1933`），我们要求 9 token，8 个会被判单腿并启动失败 |
| 模型文件 | `TradeBotUtils.cpp:2065` | control 的 token[1]，`ModelFile`+`ModelParams` | 对齐（合约行 + 大写参数） |
| 手续费 `fee.csv` | `TradeBotUtils.cpp:2460` `LoadTCost2`（`:2478-2486` 按位置取 `[1..5]`、前缀匹配，无表头） | `FEE_FILE`，`FeeFile`（按列名、要求表头、精确匹配） | 语义对齐（费率/按手、缺行即失败）；**解析方式不同**：无表头的权威文件我们会解析失败，有表头的生产文件两侧都能用 |
| 合约规格 | `common/Instrument.cpp:1577`（`/home/hft/tbdata/contractfile`），tick/lot 在 `:1596-1597` | product-master `instruments.csv` | 来源不同、语义相同（tick/乘数/交易所，且与 control 交叉校验） |
| `daily_init.<id>` | `PairwiseArbStrategy.cpp:24/155` | `DailyInitFormat`，`daily_init.<策略ID>` | 列名对齐；`2day` 见 D8 |

## 1.1 哪些结论可当依据

静态源码分析的结论，按 owner 分工可直接引用；运行时事实另论。

| 文档 | 能证明什么 | 不能证明什么 |
|---|---|---|
| `ref/001` ORS 基线 | 三份 ORS 源码的差异（历史记录） | 未做过独立复核；不要作为 ORS 行为的唯一依据 |
| `001` 配置语义 | 某个配置项/业务项由谁读、怎么用、有无例外（带行号） | 配置**值**（control/model/fee/daily_init 实体不在仓库） |
| `002` 方法可达性 | 某方法是否存在、是否可达、属于哪个策略（87 个，行号 0 错） | 行为的细节语义（那是 001/003 的事） |
| `003` 我们的差距 | 我们与权威的差异、未实现项、fail-closed 清单 | 我们代码的最新状态（改动后需回填） |
| `ref/002`（归档） | 早期研究痕迹 | 不作为依据 |

已知无法从源码判定的项：所有依赖运行时配置/外部文件的**具体值**（control 行内容、model 参数值、fee 费率、daily_init 数值、合约代码随日期生成）、以及 **CTP 实盘是否会给出部分撤单确认**。这些只能靠 190 实测补齐，不能靠读代码定论。

## 2. 模型参数

权威 `ThresholdSet` 的赋值在 `TradeBotUtils.cpp:2700-3200`；下面只列 `PairwiseArbStrategy.cpp`/`ExtraStrategy.cpp` 实际用到的键。

### 已对齐（16）

| 模型键 | 权威用法 | 我们的字段 |
|---|---|---|
| `BEGIN_PLACE` | 放置起点（`:1168`、`:1285`） | `beginPlace` |
| `LONG_PLACE` / `SHORT_PLACE` | 库存偏斜的上下限（`:1286-1299`） | `longPlace`/`shortPlace` |
| `BEGIN_REMOVE` | 撤单起点（`:249`） | `beginRemove` |
| `LONG_REMOVE` / `SHORT_REMOVE` | 偏斜撤单上下限 | `longRemove`/`shortRemove` |
| `SIZE` / `MAX_SIZE` | 单层量 / 上限（`MAX_SIZE*lotSize` 作偏斜分母 `:1275`） | `bidSize`/`askSize` 与 `bidMaxSize`/`askMaxSize` 的兜底 |
| `BID_SIZE` / `ASK_SIZE` / `BID_MAX_SIZE` / `ASK_MAX_SIZE` | 分量参数 | 同名字段 |
| `MAX_QUOTE_LEVEL` | 报价层数（`:166`） | `maxQuoteLevel` |
| `SUPPORTING_ORDERS` | 支撑单（`:1200+`） | `supportingOrders` |
| `ALPHA` | 价差 EWMA 系数 | `alpha` |
| `AVG_SPREAD_AWAY` | 价差偏离停止（`:872`） | `maxSpreadAwayTicks` |
| `FIX_SIZE` | VWAP 计算固定量 | `fixSize` |
| `SLOP` | 价差余量 | `slopTicks` |
| `HEDGE_THRES` | 对冲触发量 `HEDGE_THRES*lotSize`（`:131`） | `hedgeThresholdLots` |

### 差异（2）

| 键 | 权威 | 我们 | 影响 |
|---|---|---|---|
| `FADE_TICKS` | 模型文件读取，控制 VWAP 深度价格 | **未读**，固定默认 1 | 模型里改了不生效 |
| 偏斜分母 | `MAX_SIZE * lotSize`（`:1275`） | `max(BID_MAX_SIZE, ASK_MAX_SIZE)`，未乘 lotSize（`QuoteParams.skewScale(true,…)`） | 两者不同时偏斜幅度不同 |

### 未实现（7）

`BEGIN_SIZE`、`PERCENT_SIZE`/`USE_PERCENT`/`PERCENT_LEVEL`（百分比下单）、`QUOTE_MAX_QTY`、
`PRICE_RATIO`、`AGGFLAT_BOOKSIZE`/`AGGFLAT_BOOKFRAC`、`USE_AHEAD_PERCENT`、`MAX_DRAWN_DOWN`。

## 3. 语义

| 行为 | 权威 | 我们 | 状态 |
|---|---|---|---|
| 价差基准 | 腿 B 的 `vwap_bid/vwap_ask`（AMQIS-170，`:1314-1339`） | `DepthPrice` 按 `FIX_SIZE`/`FADE_TICKS` 算深度价 | 对齐 |
| 放置条件 | `LongSpreadRatio < avg − bidPlace`（`:350`） | `longSpread < effective − bidPlace` | 对齐 |
| 撤单条件 | `LongSpreadRatio > avg − bidRemove`（`:255`） | 同 | 对齐 |
| 库存偏斜 | `BEGIN + (LONG−BEGIN)*net/maxPos`（`:1286-1299`） | `InventorySkew` 同式（含 net<0 分支） | 对齐（分母见上表） |
| 对手盘前量 | `m_quantAhead > lotSize` 时让价（`:1166-1180`） | `QueuePosition` + `useInvisibleBook` | 对齐 |
| 对冲 | 腿 B IOC，`HEDGE_THRES*lotSize` 触发 | `HedgePlanner` + IOC | 对齐 |
| 拒单上限 | `REJECT_LIMIT 200`（`:7`） | `rejectLimit` 默认 200 | 对齐 |
| 停止条件 | 价差偏离、拒单上限、回撤、收盘 | 价差偏离、拒单上限、腿 B 拒单、收盘；**无回撤** | 差异（D3） |
| 对冲期间 | **撤掉腿 A 全部挂单**（`:229-241`，leg B 有 CROSS/MATCH 单即撤） | 仍在 `HEDGING` 阶段跑报价循环，只靠 `CancelStale` | 差异（D2） |
| 快照 | `SaveMatrix2(daily_init.<id>)` | 原子写 + meta + sha256 | 增强（设计选择） |
| 日志 | `TBLOG` 文本 | JSONL | 设计选择，不属缺陷 |

## 4. 差异清单（按风险排序）

| # | 差异 | 风险 |
|---|---|---|
| D1 | ~~模型文件里我们不认识的参数被静默忽略（fail-open）~~ **已修**（fasttrade `见提交`）：已实现的键照常映射；权威 pair 路径同样不读的键（`UPNL_LOSS`/`STOP_LOSS`/`CROSS`/`PRICE_RATIO`/`BEGIN_SIZE`/`QUOTE_MAX_QTY` 等 12 个）在启动时各报一条 `config_notice`；其余（`MAX_DRAWN_DOWN`/`USE_PERCENT`/`AGGFLAT_*`/`USE_AHEAD_PERCENT`）一旦启用就 startup 失败 | 已消除 |
| D2 | ~~对冲期间继续报腿 A~~、~~对冲单挂单~~ **两次都读错了**。权威 `:229-241` 撤的是 `CROSS`/`MATCH` 单，不是腿 A 报价单；而 `CROSS` 在 `CommonClient::SendNewOrder`（`main/CommonClient.cpp:998-1001`）被映射成 **`FAK`（立即成交否则撤销）**，其他类型才是 `DAY`。所以对冲单**本来就不挂单**，我们的 `IOC` 与权威等价；`:229-241` 是对已死 `CROSS` 单的兜底（`MATCH` 在本 build 里没有任何发送点） | 无差异（原实现正确） |
| D3 | ~~无回撤止损~~ **我最初读错了**：权威 `:1427` 在 `UpdateNetPnl` 里只**记日志 + SendMonitorStratDetail 告警**，并不停策略。现在已实现为同语义的 `fasttrade.risk.drawdown` 事实（每次越界报一次，恢复后重新布防），模型键 `MAX_DRAWN_DOWN` 已映射 | 已对齐 |
| D4 | ~~`FADE_TICKS` 未从模型读~~ **已修**：作为模型键映射到 `fadeTicks` | 已消除 |
| D5 | ~~偏斜分母~~ **我改错了、已回滚**：`SetThresholds`（`:1266-1277`）分两支，两条腿都 `sendInLots` 时用 `max(BID_MAX_SIZE,ASK_MAX_SIZE)`；SFE/CFFEX/DCE/ZCE/GFEX/INE 全部 `m_sendInLots=true`（`common/Instrument.cpp`）。`MAX_SIZE*lotSize` 只适用非 sendInLots 品种 | 无差异（原实现正确） |
| D6 | 百分比下单族（`USE_PERCENT`/`PERCENT_SIZE`/`PERCENT_LEVEL`）未实现 | 中：模型开启即行为不一致（被 D1 放大） |
| D7 | `BEGIN_SIZE`、`QUOTE_MAX_QTY`、`PRICE_RATIO`、`AGGFLAT_*`、`USE_AHEAD_PERCENT` 未实现 | 低-中：视模型是否使用 |
| D8 | `daily_init` 的 `2day` 恒 0，读取时拒绝非 0 | 低：我们明确不做两日仓位迁移，但遇到真实旧文件会拒绝启动（已文档化） |
| D9 | 日志格式：权威 TBLOG 文本，我们 JSONL | 无（工作区要求） |

## 4.1 独立复核（2026-12-09）

三份文档分别交给独立 agent 逐条核对权威源码（`001`/`002`/本文），结论写在这里备查。
本节只记「差异与我们的处置」；权威侧事实的 owner 是 `001`/`002`，不在此复述。

| 文档 | 核对条数 | 正确 | 错误 | 无法验证 |
|---|---|---|---|---|
| `001-pairwise-business-tb-mapping` | 52 | 35 | 9（归并 4 个根因） | 8（配置实体不在仓库） |
| `003-method-coverage` | 87 方法 + 正文 | 方法行号 0 错 | 状态勘误 14（5 条实质）+ 内部矛盾 4 | — |
| 本文 | 27 | 10 | 16（其中 11 条实质） | 1 |

由复核推翻/修正的我的结论（都已改代码或改文档）：

1. **对冲单时长：`IOC`≠`FAK`**。我只追了权威侧 `CROSS→FAK`，没追我们 ORS：
   `OrderService.cpp:152-159` 把 `IOC` 翻成 `VC_CV + MinVolume=数量`（全成或撤），
   `:163-170` 才把 `FAK` 翻成 `VC_AV + MinVolume=1`（可部分成交）。已改 `OrderDuration.FAK`。
2. **偏斜分母**：改错了，已回滚（见 D5）。
3. **盘前量让价是假对齐**：`QuoteContext.queue` 恒为 `Map.of()`，`useInvisibleBook`
   从未被写入 → 让价分支永不触发。现改为：INI 里 `USE_INVISIBLE_BOOK=1` 直接启动失败，
   避免"文档说对齐、实际没接线"。
4. **拒单上限语义差**：权威超限是 `m_onCancel/m_onFlat/m_Active=false`
   （`ExecutionStrategy.cpp:483-489`，撤单+平仓+退出）；我们 `StopPlan` 只有
   `cancelOrders()` 被消费，`hedgeToZero`/`flattenLegA` 无人使用 → 只撤单不平仓。
5. **收盘停机没接线**：`CloseSchedule` 全仓无调用点，`StopReason.END_OF_DAY` 无触发；
   control 的 token 5/6（起止时间）我们解析时直接丢弃。
6. **control 8 token**：权威 8 个 token 即视为双腿（腿 B 无交易所，`:1933`），
   我们要求 9 个，8 个会被当单腿直接启动失败。
7. **fee.csv 无表头**：权威按位置取列（`TradeBotUtils.cpp:2478-2486`）且按前缀匹配；
   我们按列名、要求表头。生产文件有表头所以能用，但「同列名」的说法不成立。
8. **`STAT_DURATION_SMALL` 门禁是多余的**：`SET_HIGH` 只被 `SetLinearThresholds` 与基类
   `SetThresholds` 读，PairArb 两个都不执行 → 该键在本策略上不可达。原实现"配置即拒绝启动"
   已删除（fasttrade `41f6a4d`），与权威一致。
9. **基类 `ORSCallBack` 是活的**（可达性事实见 `002` #18）：我们走自己的 SDK 回调，
   行为等价；该行原先标 unreachable，已改。
10. **上期所在"撤单确认带数量"一侧**（名单事实见 `002` #6）：CTP 撤单确认是全撤，我们的
   全额撤语义对 CTP 各所等价；但设计里不能写"SHFE 不受影响"——已改 010 §13。

## 4.2 本轮改动（代码/文档）

| 结论 | 处置 |
|---|---|
| 对冲单 IOC → FAK | fasttrade `1cf88b9` |
| 偏斜分母回滚（sendInLots 分支） | fasttrade `0244377` |
| `USE_INVISIBLE_BOOK=1` 启动失败 | fasttrade `0244377` |
| `STAT_DURATION_SMALL` 门禁删除 | fasttrade `41f6a4d` + 010 §4.1/§12.44 |
| `FADE_TICKS`/`MAX_DRAWN_DOWN` 映射 | fasttrade `62c1fac`/`5bb66c4` |
| 对冲阈值按 `SIZE`、`SIZE/MAX_SIZE` 入参 | fasttrade `30b56f4` |
| 002 对冲价格按 `m_agg_repeat` 递增 | `32577dc` |
| `002` 状态 14 条勘误 | `a279549` |

## 5. 为什么会有这些缺口

机械提取（`tools/extract-authority-keys.sh`）得出：权威 pair 路径实际读 **30 个**模型键，
当前分类是 **21 已实现 / 3 只写不读 / 6 未实现**（`MAX_DRAWN_DOWN` 本轮由未实现变为已实现）。

原因不是「实现得少」，而是**验收口径错了**：

1. 移植按**行为路径**组织（放置、撤单、对冲、停止），没有先按**参数表**列清单；
   走过一条路径就以为覆盖了它，没检查它读了哪些键。
2. 在此之前模型文件没有接进来，参数来自我们手挑的 `tb.properties`——等于先定义了
   一个子集，子集之外的键根本没有入口暴露。
3. 漏掉的 7 个都是**开关型可选功能**（百分比下单、聚合平仓、回撤止损、盘前量百分比），
   默认关，跑过的模型都没启用，所以任何一次实跑都不会暴露它们。
4. 另有 8 个键（`UPNL_LOSS`/`STOP_LOSS`/`MAX_LOSS`/`PIL_FACTOR`/`OPP_QTY`/`DELTA_*`/
   `MIN_TRADE_TICK`/`CROSS`）只出现在共享模型文件里，权威 pair 路径不读——第一次统计
   把它们算成缺口，数字被放大。

**三次读错、两次改错的地方**（写进这里提醒后来者）：

- `:229-241` 上方的注释写"如果第二条腿有对冲未成交的单子，第一条腿全部撤单"，但代码撤的是
  腿 A 自己的 `CROSS`/`MATCH` 单——注释与代码不一致，我信了注释；
- `MAX_DRAWN_DOWN` 看起来像止损，实际只是日志 + 监控告警，不改策略状态；
- 对冲单：我先按 `CROSS` 这个名字推断"挂单"，还照此改成了 `DAY`+每轮撤——错的。正解在
  传输层：`CROSS→FAK`。**教训：枚举名只是策略层标签，决定行为的是它到请求字段的映射，
  必须一路追到 `SendNewOrder` 才算数。**

- 正确结论：对冲单 **FAK**（不是 IOC、不挂单、不撤）；我们原来用 IOC，
  在 ORS 里是"全成或撤"，等于整笔对冲被取消 —— 第三次修正，已改代码。

防复发：键清单由脚本从权威源码生成并入库（`authority-pair-model-keys.txt`），
`ModelParamsTest` 断言 30 个键全部有分类结论，未分类即测试失败。

## 6. 剩余

- D5 偏斜分母（`MAX_SIZE*lotSize` vs `max(BID_MAX_SIZE,ASK_MAX_SIZE)`）待改；
- 6 个未实现键维持「启用即失败」；
- 夜盘实测待验证对冲挂单后的成交率。

## 7. 建议顺序

1. ~~**D1**：模型参数白名单~~ 已完成（含 `FADE_TICKS` 读取）；
2. **D2**：对冲期间先撤腿 A（对齐 `:229-241`）；
3. **D3**：回撤止损 `MAX_DRAWN_DOWN`；
4. **D4/D5**：参数保真（`FADE_TICKS`、偏斜分母）。

D6/D7 属于「未实现的功能」，按 D1 的纪律：模型用了就失败，不要假装支持。
