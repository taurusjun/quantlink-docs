# 2026-12-08 TradeBot 外部数据依赖与 quantlink-data 对接

- 状态：待评审
- 范围：fasttrade（TradeBot）静态输入 ↔ quantlink-data 产出
- 不包含：策略状态（`daily_init.*` 由 TradeBot 自己写）、订单/持仓（ORS/RMS）

## 1. TradeBot 现在的外部数据

| # | 数据 | 现在从哪来 | 权威对应物 | 问题 |
|---|---|---|---|---|
| 1 | **交易日** | `--trading-day`，缺省 `LocalDate.now()` | 交易所日历；夜盘 21:00 后属次一交易日 | 无日历来源，夜盘跨零点会算错 |
| 2 | **合约乘数** `multiplier` | `tradebot.properties` 手填 | `contractfile` / `instruments.csv` 的 `volume_multiple` | 手工维护，改合约必改配置 |
| 3 | **最小变动** `tickSize` | 同上 | `contractfile` 的 `TICKSIZE` | 同上 |
| 4 | **合约单位** `lotSize` | 同上 | `contractfile` 的 `LOTSIZE` | 同上 |
| 5 | **四项费率** | `tradebot.properties` 手填 | `/home/hft/tbdata/fee.csv`（`LoadTCost2`） | 没有生产方；手填易漂移 |
| 6 | **两腿合约代码** | 手填 `legASymbol/legBSymbol` | `product-master` 的 active 合约 + `config/name.csv` 别名 | 换月要人工改配置 |
| 7 | **legacy baseName** | 未使用（`010` §9.3 需要写 `m_origbaseName1/2`） | `contractfile` 名称 / `name.csv` | 字段缺失，交接文件用 symbol 代替 |
| 8 | 期权映射 / 组合合约 | 不支持 | `OptionsParams` / `CombinedInstruments` | 明确不在范围 |
| 9 | `daily_init.<sid>` + meta | TradeBot 自己写 | — | 策略状态，不属外部数据 |

## 2. quantlink-data 已经能提供什么

| 产出 | 位置（仓库） | 内容 | 状态 |
|---|---|---|---|
| `products.csv` / `instruments.csv` | `src/quantlink_data/master/` | 品种/合约：`volume_multiple`、`price_tick`、交易所、是否在交易 | 已实现 |
| `contractfile` | `src/quantlink_data/contractfile/` | 每行 `NAME_F_month_EXCH piers TICKSIZE LOTSIZE EXCHANGE 0 FUTCOM` | 已实现（期货 13 个月 + 期权显式映射） |
| `trading_days.txt` | `tools/trading_calendar/` | 每行 `YYYYMMDD`，升序；`--check` 校验覆盖与缺口 | 已实现 |
| `current` 单指针发布 | `master/publish.py` + `current` 软链 | 原子切换，失败回滚 | 已实现 |
| T-15 门禁 | `gate.py`、`quantlink-data-gate@.service` | 缺文件/日历过期/DB 非 ready 不放行 | 已实现 |
| **`fee.csv`** | `docs/deps/.../006-script-tasks.md` §2 | `fee-snapshot` 任务：不是 CTP 数据，产出 `fee.csv` → DB（可选） | **只设计了，没有实现** |

## 3. 对接方案

### 3.1 一个发布目录、一个指针

quantlink-data 在 `current/` 下发布 TradeBot 需要的全部静态输入：

```text
/var/lib/quantlink/data/current/
  contractfile            # 合约规格（tick / lotSize / exchange）
  products.csv            # multiplier、交易所、active
  instruments.csv
  trading_days.txt        # 交易日历
  fee.csv                 # 四项费率（新增任务）
  bundle.json             # forTradingDay / seq / 每个文件的 sha256
```

`bundle.json` 与 `daily_init.meta` 同构：**交易日归属靠数据自己声明**，TradeBot 不猜日期。

### 3.2 TradeBot 侧的加载契约

```java
record MarketDataBundle(
    LocalDate forTradingDay,
    Map<String, InstrumentSpec> instruments,   // tick/lot/multiplier
    Map<String, FeeRates> fees,                // 4 项
    Set<LocalDate> tradingDays) {}

interface MarketDataProvider {
    MarketDataBundle load(LocalDate today);    // 校验失败抛 BundleFailure，不返回半成品
}
```

规则：

- **fail-closed**：`bundle.json` 缺失、sha256 不符、`forTradingDay != today`、合约不在 bundle、费率缺失 → 策略 `FAILED`；
- **不回退**：不再从 `tradebot.properties` 读 `multiplier/tickSize/lotSize/fee`；属性只保留策略参数（报价阈值、对冲参数）；
- **只读**：TradeBot 不写 `current/`，写操作只发生在 `--data-dir`（`daily_init`）；
- **gate 顺序**：沿用 `quantlink-data-gate`（T-15）→ ORS（08:45）→ TradeBot（08:50）；TradeBot 启动时**再自检** bundle，防止 gate 之后被人改文件。

### 3.3 需要 quantlink-data 补的三件事

| # | 任务 | 说明 |
|---|---|---|
| D1 | **fee-snapshot 落地** | 按 006 §2 实现：源是人工维护的费率表（交易所公布/经纪商确认），产出 `fee.csv`，列序对齐权威 `[instrument, exchange, buyExchTx, sellExchTx, buyExchContractTx, sellExchContractTx]`；缺失即 fail-closed |
| D2 | **bundle 发布** | `product-master` 发布后追加：拷 `trading_days.txt`、生成 `bundle.json`（含各文件 sha256 与 `forTradingDay`），与 `current` 一起原子切换 |
| D3 | **calendar 进 current** | 现在 `trading_days.txt` 只在工具目录；纳入发布，使 TradeBot 与 gate 读同一份 |

### 3.4 fasttrade 侧要改的

| # | 改动 | 影响 |
|---|---|---|
| F1 | `PairArbConfig` 不再解析 `multiplier/tickSize/lotSize/fee*` | 属性文件变小，误配面变小 |
| F2 | 新增 `BundleLoader`（读 `current/`，校验 sha256 与 `forTradingDay`） | 启动失败信息更明确 |
| F3 | `DailySnapshot` 的 baseName 用 bundle 里的正式名 | 交接文件与 agent 解析器一致 |
| F4 | `--trading-day` 只作覆盖开关，默认取 bundle 的 `forTradingDay` | 夜盘不再靠日历加一天 |

## 4. 边界与风险

| 风险 | 处理 |
|---|---|
| fee 数据本身来源不明（交易所调整、经纪商差异） | 由运维维护源表，`fee-snapshot` 只做校验/发布；变化留审计 |
| TradeBot 与 gate 读到的不是同一份 | 都读 `current/`，bundle 带 sha256 |
| 换月（legA 合约到期） | 属策略选择，不在本方案；bundle 只保证给出 active 集合与规格 |
| 期权/组合合约 | 明确不做；bundle 不含这两类 |
| 夜盘交易日归属 | 由 `bundle.forTradingDay` 声明，TradeBot 不自行推算 |

## 5. 落地顺序

```text
1. quantlink-data：D3（calendar 进 current）+ D2（bundle.json）
2. fasttrade：F2 BundleLoader + F1 配置收敛（先双读，bundle 优先，属性告警）
3. quantlink-data：D1 fee-snapshot
4. fasttrade：F1 收尾（删属性回退）、F3/F4
```

第 1、2 步不依赖 fee 数据，可以先做；第 3 步需要运维给出费率源表。
