# TradeBot 读 control 文件取合约与交易所

- 状态：current
- 日期：2026-12-09
- 相关：`2026-12-09-ors-exchange-type.md`、`009-tradebot-strategy-architecture.md`

## 问题

委托里的 `exchangeType` 必须由客户端填。我们把腿写进了 `tb.properties`
（`strategy.pair.legASymbol/legBSymbol`），却没有承载交易所的位置，于是在
`PairArbStrategy.submitOrder` 里硬编码 `(short) 0`，导致：

- ag（SHFE）被当非 SHFE：平今发成 `CombOffsetFlag '1'`，交易所全拒；
- 撤单 `ExchangeID` 为空，CTP 回 `New not found`。

权威没有这个问题，因为它的合约和交易所都在 control 文件里。

## 权威的 control 格式（唯一依据）

`main/TradeBotUtils.cpp:1872 LoadControlList` → 逐行读 controlList，每个路径交给
`LoadControlFile`；后者只读**一行**、要求至少 7 个 token：

| 位置 | 字段 | 含义 |
|---|---|---|
| 0 | `m_baseName` | 腿 A 合约 |
| 1 | `m_modelFile` | 模型文件 |
| 2 | `m_exchange` | 腿 A 交易所（`SFE`/`CFFEX`/`DCE`/`ZCE`/`GFEX`/`INE`/…） |
| 3 | `m_id` | 策略 ID |
| 4 | `m_execStrat` | 执行策略名 |
| 5 | `m_startTime` | 起 |
| 6 | `m_endTime` | 止 |
| 7 | `m_secondName` | 腿 B 合约（8 个 token 时） |
| 8 | `m_secondExchange` | 腿 B 交易所（9 个 token 时） |

交易所名到内部代码的映射在 `main/CommonClient.cpp:908-931`：
`SFE→CHINA_SHFE`、`CFFEX→CHINA_CFFEX`、`DCE→CHINA_DCE`、`ZCE`/`CZCE→CHINA_ZCE`、
`GFEX→CHINA_GFEX`、`SH→CHINA_SH`、`SZ→CHINA_SZ`、`INE→CHINA_INE`。

## 设计

### 解析位置

TradeBot 自己读（与权威一致：TB 是控制面的持有者），ORM 不代劳：

```text
--control <file>        一个实例一份 control 文件（1 strategy = 1 runner）
```

没有 `--control` 或文件缺失 → **启动失败**（fail-closed），不回退到
`tb.properties` 里的腿，也不默认 0。

### 内容规则

- 忽略空行与 `#` 开头的注释行；
- 必须恰好一行有效内容，token 数 ∈ {7, 8, 9}，否则失败并报出实际 token 数；
- token 3（策略 ID）必须与 `strategy.pair.orsStrategyId` 一致，否则失败；
- token 0/7 是两条腿的合约；若 `tb.properties` 也给了 `legASymbol/legBSymbol`，
  必须与 control 行一致，否则失败（不允许两个真源各说一套）；
- token 2/8 的交易所名按权威表映射成 ORS 代码（57/58/59/60/61/70/71/72），
  未知名字 → 启动失败，不猜。

### 下单与撤单

解析出的交易所代码随 `OrsOrderRequest.exchangeType` / `OrsCancelRequest.exchangeType`
一起发出。ORS 侧保留 `a0ac443` 的解析兜底：客户端填对时不触发，填错时留
`ors.order.exchange_resolved` 痕迹。

### 部署

`quantlink-tradebot-run.sh` 增加 `TB_CONTROL`（默认
`/etc/quantlink/fasttrade/control.<strategy>.cfg`），随 `--control` 传入；
release 里随 fasttrade 目录放置模板。SimNow 测试用的 control 文件放
`/root/tbtest/simnow/control.pair.cfg`。

## 影响

- 不再有任何硬编码的交易所值；
- `tb.properties` 仍是参数源（报价/对冲参数），合约与交易所从 control 来；
- 未改变：账本、快照、RMS、响应过滤。

## 追加：其余输入文件（同日）

核对权威后确认 control 只是四个输入之一，`tb.properties` 顶替了另外三个：

| 输入 | 权威读取点 | 内容 | 我们现在的做法 |
|---|---|---|---|
| 全局 INI | `main.cpp:443 Configfile::LoadCfg` | `EXCHANGES=` + 每交易所一段（权威段内是 SHM key） | `--config`，段内改放 `ACCOUNT_ID/VENUE_ID/ENVIRONMENT/AERON_DIR/六个 STREAM/MASTER_DIR` |
| control 行 | `LoadControlList:1872`/`LoadControlFile:1901` | 两腿合约与交易所、模型文件路径、策略 ID | `--control`，已实现 |
| 模型文件 | `LoadModelFile:2065` | 合约行 + `BEGIN_PLACE/LONG_PLACE/BID_SIZE/ALPHA/AVG_SPREAD_AWAY/SLOP/HEDGE_THRES…` | control 的 token[1]，`ModelParams` 映射到策略内部名 |
| 手续费 | `LoadTCost:2499`（`ExchTransCharges`）、`LoadTCost2:2463`（`fee.csv`） | 按手/按金额费率 | 尚未接（当前默认 0），列为下一步 |
| 合约规格 | 权威来自合约定义文件 | 最小变动价位、合约乘数 | product-master `instruments.csv`（已有、已 gate） |
| 当日状态 | `daily_init.<id>` | 11 列 | 已按权威实现；策略键改为 control 的策略 ID（`daily_init.1`） |

`tb.properties` 已删除：报价参数来自模型文件，账户与传输来自 INI，合约事实来自 product-master。
同名参数出现在两处会直接 startup 失败，不做静默覆盖。

## 验证（190）

| 场景 | 期望 |
|---|---|
| 正常 control（ag2612/SFE + ag2706/SFE） | 启动成功，委托 `exchange_id=SHFE` |
| control 缺腿 B | 启动失败，错误信息含 token 数 |
| control 缺 `--control` | 启动失败 |
| 未知交易所名（如 `XYZ`） | 启动失败 |
| control 与 properties 腿不一致 | 启动失败 |
| 单测 | 解析/映射/失败路径在 190 全绿（154 个） |
| `--check`（安装后的二进制） | `config ok: bot=simnow-link strategies=1 symbols=2` |
| 模型缺 BEGIN_PLACE | 启动失败 |
| 模型未列 control 的腿 | 启动失败 |
| product-master 与 control 交易所不一致 | 启动失败 |
