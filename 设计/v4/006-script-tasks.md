# Script Tasks：v4 数据任务与静态依赖

- 状态：DRAFT（2026-11-28）
- 范围：quantlink-ors / fasttrade 交易前的数据任务
- 业务基线：
  - 公司 ORS：`/Volumes/DevDisk/fin/fromCompany/gitrepo/ors/China`
  - 公司 TB：`/Volumes/DevDisk/fin/fromCompany/tbsrc-main_20250225`
- 原则：
  - 先按公司 ORS/TB 的实际文件依赖盘点
  - 再决定 quantlink-ors / fasttrade 继承哪些、替换哪些
  - 不把 tb_origin、146、设计稿里的假设混入公司基线
  - 数据任务与 ORS/TB 启动分离，开盘前 T-30 分钟独立运行

---

## 1. 结论

公司 ORS 和公司 TB 的启动依赖不是同一批文件。

```text
公司 ORS：
  config
  RMS XML
  POSITION_FILE      （账户持仓状态）
  CONTRACT_FILE      （合约 dump 输出，不是 TB contractfile）

公司 TB：
  contractfile       （TB 内部合约规格，必需）
  fee.csv            （手续费，必需）
  RolloverOverrideFile（换月映射，必需）
  OptionsParams      （期权参数）
  CombinedInstruments（组合合约）
  daily_init.*       （策略状态，不是静态数据）
  models/controls/params/config（策略定义）
```

数据任务分为：

```text
1. position-snapshot
   独立 ORS 查询 CTP 持仓
   -> position.csv
   -> DB

2. product-master
   独立 ORS 查询 CTP 合约
   -> products.csv / instruments.csv
   -> DB
   -> contractfile（TB 兼容 adapter）

3. fee-snapshot
   不是 ORS/CTP 数据
   -> fee.csv
   -> DB（可选）
```

交易 ORS v4 仍然按 `003-ors-v4.md` 的边界，自己查询 CTP 初始化，不读取这些旁路文件。

---

## 2. 公司 ORS 实际依赖

### 2.1 启动配置

`ORSServer` 构造函数读取：

```text
RMS_CONFIG_FILE
RMS_FIRMWIDE_CONFIG_FILE
REQUEST_SHMKEY / REQUEST_SHMSIZE
RESPONSE_SHMKEY / RESPONSE_SHMSIZE
MAX_CLIENTS / CLIENT_STORE_KEY
CONTRACT_FILE
POSITION_FILE
API_LOG_DIR
```

以及登录/交易配置：

```text
FRONT_ADDR_ORS
FRONT_ADDR_MD
MULTICAST_ADDR
BROKER_ID
INVESTOR_ID / INVESTOR_ID_SHFE / ...
PASSWORD / NEWPASSWORD
AUTH_CODE / APP_ID
```

### 2.2 文件分类

| 文件/配置 | 性质 | 公司 ORS 行为 |
|---|---|---|
| `RMS_CONFIG_FILE` | 静态风控配置 | 必填，构造 RMS |
| `RMS_FIRMWIDE_CONFIG_FILE` | 静态风控配置 | 必填 |
| `POSITION_FILE` | 账户持仓状态 | 启动读取；Stop 时写回 |
| `CONTRACT_FILE` | 合约 dump 输出 | 启动时写 `<CONTRACT_FILE>_YYYY_MM_DD`，只写不读 |
| `API_LOG_DIR` | CTP flow 目录 | 运行目录，不是静态数据 |
| `CLOSE_ON_FIRST` | 平仓顺序配置 | 交易配置 |
| `SUB_SLG_CONTRACTS_PATH` | 配置项 | CTP 构建没有实际使用 |

关键结论：

```text
公司 ORS 不加载 fee.csv
公司 ORS 不加载 TB 的 contractfile
公司 ORS 的 CONTRACT_FILE 不是 TB contractfile
```

### 2.3 `CONTRACT_FILE` 输出格式

公司 ORS 写：

```text
<CONTRACT_FILE>_YYYY_MM_DD
```

格式：

```text
ScripCode|RoundLot|DecimalLocator|ExpiryDate|ExchangeID|PriceTick|IsTrading
```

示例：

```text
au2612|1000|1|202612|SHFE|0.02|1
```

同时会写入 `OnRtnInstrumentStatus` 产生的品种级伪代码，例如：

```text
au|1|1|...|0.1|1
```

这些伪代码不能进入合约表，也不能作为 TB contractfile 直接使用。

---

## 3. 公司 TB 实际依赖

以 `tbsrc-main_20250225` 为准。

### 3.1 必需文件

| 文件 | 路径 | 性质 | 缺失/异常行为 |
|---|---|---|---|
| `contractfile` | `/home/hft/tbdata/contractfile` | 品种/合约规格 | `exit(1)` |
| `fee.csv` | `/home/hft/tbdata/fee.csv` | 手续费/合约费用参数 | `exit(1)`；找不到合约也退出 |
| `RolloverOverrideFile` | `/home/hft/tbdata/RolloverOverrideFile` | 换月映射 | 文件缺失 `exit(1)`；无匹配行则不覆盖 |
| `OptionsParams` | `../data/OptionsParams` | 期权策略参数 | 文件缺失 `exit(1)`；只在期权策略加载 |
| `CombinedInstruments` | `../data/CombinedInstruments` | TB 内部组合合约定义 | 文件缺失只报错并继续；组合定义缺失会使组合策略不可用 |
| `StrategyConfig.cfg` | `./config/StrategyConfig.cfg` | 账户/策略配置 | 文件缺失 `exit(1)` |
| models / controls / params | 相对目录 | 策略定义和参数 | 策略无法启动 |

### 3.2 状态文件

| 文件 | 路径 | 说明 | 缺失行为 |
|---|---|---|---|
| `daily_init` | `../data/daily_init` | 部分策略的初始状态 | 策略相关，可能报错/退出 |
| `daily_init.<strategyID>` | `../data/daily_init.*` | Pairwise 等策略的状态矩阵 | Pairwise 构造时为空 -> `exit(-1)` |
| 策略持仓/缓存 | 策略相关路径 | 不是静态参考数据 | 策略相关 |

### 3.3 旧版路径差异

`gitrepo/tbsrc` 的路径相对：

```text
contractfile         -> ../data/contractfile
fee.csv              -> ../data/fee.csv
RolloverOverrideFile -> ../data/RolloverOverrideFile
```

`tbsrc-main_20250225` 使用 `/home/hft/tbdata/...` 绝对路径。

逻辑依赖相同，路径不同；v4 设计应以最新公司 TB 为准。

### 3.4 三个 TB 配置文件的用途与缺失行为

#### `OptionsParams`

期权策略参数，不是市场数据，也不是 CTP 查询结果。

`OptionManager::LoadOptionsParams()`：

```cpp
ConfigfileTB *config = new ConfigfileTB(configParams->m_optionParamFile);
wideMode = config->GetInt("WIDE_MODE", 0);
safeMode = config->GetInt("SAFE_MODE", 0);
iocMode = config->GetInt("IOC_MODE", 1);
startDelay = config->GetInt("START_DELAY", 60);
maxDeltaAdj = config->GetDouble("MAX_DELTA_ADJ", 99999);
...
```

内容包括：

```text
WIDE_MODE / SAFE_MODE / IOC_MODE
START_DELAY
MAX_DELTA_ADJ / MAX_VEGA_ADJ
DELTA_BIAS / VEGA_BIAS / POSITION_BIAS
DELTA_PER_SYMBOL / DELTA_PER_SYMBOL_MULT
MIN_DELTA_TO_TRADE / MAX_DELTA_TO_TRADE
QUOTE_WIDTH / HEDGE_WIDTH / CROSS_TICKS
IV / VOL / BASIS 相关参数
```

性质：

```text
期权报价、delta/vega 对冲、IV 过滤、挂单宽度等策略参数
可手写，按策略配置管理
CTP TradeApi 无法提供
```

缺失行为：

```text
ConfigfileTB 构造函数打不开文件 -> exit(1)
```

注意：只有期权策略会加载这份文件；普通期货策略不依赖它。

#### `RolloverOverrideFile`

换月/合约替换映射。

格式：

```text
origBaseName  targetInstrument  startDate  endDate
```

示例：

```text
au_F_0_SFE  au2612  20261101  20261130
```

含义：

```text
在 startDate ~ endDate 之间，
把 baseName au_F_0_SFE 映射到真实合约 au2612。
```

代码逻辑：

```cpp
if (m_origbaseName == Tokens[0] &&
    m_currDate >= Tokens[2] &&
    m_currDate <= Tokens[3])
{
    strcpy(m_instrument, Tokens[1]);
    strcpy(m_symbol, Tokens[1]);
}
```

性质：

```text
换月业务规则
可手写，也可以由换月规则生成
CTP 不提供“何时换到哪个合约”的策略决定
```

缺失/异常行为：

```text
文件不存在 -> exit(1)
文件存在但没有匹配行 -> 不覆盖，使用原映射
日期区间不匹配 -> 不覆盖
```

#### `CombinedInstruments`

TB 内部组合合约定义，不是 CTP 组合合约。

格式：

```text
combinedName  leg1  leg2  MULTIPLY/other  multiplier  tickSize
```

示例：

```text
C_au_ag  au2612  ag2706  MULTIPLY  1000  0.02
```

字段：

```text
Tokens[0] combinedName
Tokens[1] leg1
Tokens[2] leg2
Tokens[3] MULTIPLY / other
Tokens[4] multiplierCombined
Tokens[5] tickSizeCombined
```

代码在发现 `C_` 开头的 Instrument 时读取：

```cpp
contractFile.open("../data/CombinedInstruments");
...
instru->m_instru1 = leg1;
instru->m_instru2 = leg2;
instru->m_tickSizeCombined = Tokens[5];
instru->m_multiplierCombined = Tokens[4];
instru->m_isMultiply = (Tokens[3] == "MULTIPLY");
```

性质：

```text
TB 自己的两腿组合行情定义
用于把两个 leg 的盘口合成一个 C_ 合约
可手写，必须和策略、乘数、tick 对齐
CTP 的组合合约/SPD 不等于这套 TB 内部映射
```

缺失/异常行为：

```text
文件不存在：
  打印 "Error in opening Combined Instrument File"
  继续运行
  组合定义 found=false
  打印 "Combined Instrument definition missing!!"

有 C_ 合约但找不到对应定义：
  该组合不会被正确初始化
  m_bUseCombined 不会置位
  相关组合策略不可用/行情合成缺失
```

因此 `CombinedInstruments` 缺失通常不会像 `contractfile`/`fee.csv` 那样让所有 TB 进程立即退出，但会让依赖组合的策略在运行时失败或没有组合行情。

### 3.5 缺失行为总表

| 数据 | 缺失/异常行为 |
|---|---|
| `contractfile` | `Instrument::FillContractSpecs()` 打不开 -> `exit(1)`；tick/lot 无效 -> `exit(1)`；部分辅助查询函数只打印错误 |
| `fee.csv` | `LoadTCost2()` 打不开 -> `exit(1)`；找不到当前合约费率 -> `exit(1)` |
| `RolloverOverrideFile` | 打不开 -> `exit(1)`；文件存在但无匹配行 -> 不覆盖，继续 |
| `OptionsParams` | `ConfigfileTB` 打不开 -> `exit(1)`；只在期权策略加载 |
| `CombinedInstruments` | 打不开 -> 打印错误后继续；`C_` 找不到定义 -> 打印错误，组合策略不可用 |
| `StrategyConfig.cfg` | `ConfigfileTB` 打不开 -> `exit(1)` |
| `daily_init.<strategyID>` | Pairwise 等策略加载为空 -> `exit(-1)`；其他策略按各自逻辑处理 |
| models / controls / params | 策略缺少定义/参数 -> 无法正确启动或运行 |
| 公司 ORS `POSITION_FILE` | 打不开 -> 记录 `Unable to load position file`，继续，持仓 map 为空 |
| 公司 ORS `CONTRACT_FILE` | 输出路径不可写 -> 合约 dump 写不进去；不是输入文件 |

---

## 4. `contractfile` 和 `instruments.csv` 的区别

### TB `contractfile`

公司 TB 读取的 `contractfile` 是：

```text
INSTRUMENT TICKSIZE LOTSIZE EXCHANGE PRICEFACTOR CONTRACTFACTOR
```

例如：

```text
au_F_0_SFE 0.02 1000 SFE 0 FUTCOM
au_F_1_SFE 0.02 1000 SFE 0 FUTCOM
...
```

它是 TB 内部的合成命名：

```text
品种 × 月份
```

不是 CTP 的真实 `InstrumentID`。

### v4 `instruments.csv`

规范字段、类型、示例和发布规则统一见 **9.4**，这里不再维护第二份 schema。

只保留一条边界：

```text
instruments.csv = CTP 真实 InstrumentID
contractfile    = TB 合成命名
```

### 关系

```text
instruments.csv = 规范数据
contractfile    = TB 旧消费者适配文件
```

不能从 `contractfile` 反推真实合约；也不要把 13 个月合成命名写回 `instruments` 表。

---

## 5. `fee.csv` 的实际来源

公司 TB 的 `fee.csv` 不是 TB 运行时自己算的。

`TB_bin/bin/setup.py` / `setup.arbi.py`：

```python
os.system('cp -rf /mnt/hft/data/fee.csv ../data')
df = pd.read_csv('/home/hft/TradeBot_China/data/fee.csv')
df.to_csv('/home/hft/TradeBot_China/data/fee.csv', index=False)
```

说明：

```text
上游：/mnt/hft/data/fee.csv
加工：TB_bin/bin/setup.py / setup.arbi.py
运行：TB 只读 /home/hft/tbdata/fee.csv
```

`fee.csv` 头部：

```text
exchange,instrument,fee_money_buy,fee_money_sell,
fee_volume_buy,fee_volume_sell,multiplier,prevSettle
```

它不是 ORS 依赖，不能从 CTP 持仓/合约直接推导。

---

## 6. 190 当前实际文件

```text
/home/hft/tbdata/contractfile
  -> /root/quantlink-trading/data_cpp/data/contractfile
  2026-10-05 静态快照

/home/hft/tbdata/fee.csv
  -> /root/quantlink-trading/data_cpp/data/fee.csv
  2026-11-27 更新

/home/hft/tbdata/RolloverOverrideFile
  -> data_cpp/data/RolloverOverrideFile

/home/hft/tbdata/OptionsParams
  -> data_cpp/data/OptionsParams
```

另外 `deploy_cpp/bin/data/` 下也有 `OptionsParams`、`RolloverOverrideFile`。

公司 TB 使用相对路径 `../data/...`，实际读取哪一份取决于启动 cwd；这是需要统一的风险点。

---

## 7. 数据任务设计

### 7.1 统一执行模型

```bash
ors_data_task --config /path/ors.cfg --task position
ors_data_task --config /path/ors.cfg --task product-master
```

要求：

```text
只使用 CTP TraderApi
不接 Aeron
不持有订单
不发单/撤单/订阅行情
不修改交易 ORS
与交易 ORS 不并发登录同一账户
```

### 7.2 调度

数据任务和 ORS/TB 启动分离，按开盘前 T-30 分钟运行：

```text
日盘：08:30 左右
夜盘：20:30 左右
```

顺序：

```text
T-30  数据任务运行
T-15  启动门禁校验 snapshot
T-10  TB / 交易 ORS 启动
```

不把数据任务挂在 ORS/TB 启动脚本里。

---

## 8. position-snapshot

### 8.1 数据来源

```text
CThostFtdcQryInvestorPositionField
ReqQryInvestorPosition
```

字段：

```text
InstrumentID
PosiDirection
PositionDate
Position
TodayPosition
YdPosition
```

当前昨仓：

```text
yesterday_position = max(0, Position - TodayPosition)
```

`YdPosition` 只保留原始值，不能作为当前可平昨仓。

### 8.2 输出

兼容文件：

```text
position.csv
instrument,on_long,today_long,on_short,today_short
```

规范表：

```sql
ors_position_snapshot (
  snapshot_id,
  account_id,
  trading_day,
  instrument_id,
  product_id,
  side,
  position_date,
  position,
  today_position,
  yesterday_position,
  yd_position,
  captured_at
)
```

注意：

```text
position.csv 是旁路快照
交易 ORS v4 不读取它作为交易状态
```

---

## 9. product-master（master data）

### 9.1 任务状态

```text
设计：完成
代码：未实现
```

独立 repo：`quantlink-data`。

当前状态：

```text
交易日历：已迁入 quantlink-data，自包含
product-master 代码：未实现
```

本任务是独立 CTP 查询进程，不是交易 ORS 的一部分。

### 9.2 目标

一次 CTP 合约查询，生成一份可复用的 master data 快照：

```text
CTP ReqQryInstrument
  -> products.csv
  -> instruments.csv
  -> DB snapshot
  -> contractfile adapter（仅 TB 需要时）
```

要求：

```text
只使用 CTP TraderApi
不接 Aeron
不持有订单
不发单/撤单
不订阅行情
不修改交易 ORS
不并发登录同一 CTP 账户
```

### 9.3 输入

```text
CTP 配置
tools/trading_calendar/trading_days.txt（项目自包含）
quantlink-data/config/name.csv（TB 合约别名，不是中文显示名）
TB controls/models 的 ticker 清单（adapter 校验用）
delist.txt（显式下市/移除清单，可选）
contractfile 目标路径
contractfile_publish = symlink | copy
```

`name.csv` 是 TB ticker 命名空间：

```text
chinese,product_id
GOLD,au
SILVER,ag
...
```

`chinese` 列的值是 `GOLD`、`SILVER`、`STEEL` 这类大写英文，必须与 `controls/*`、`models/*` 中的 ticker 一致；不能当中文展示名使用。

active ticker 集合固定取以下文件的并集，不按当前时段裁剪：

```text
controls/am
controls/day
controls/night
controls/pm
models/ 中引用的 ticker
```

解析规则：

```text
忽略空行和 # 注释
取每行第一个字段作为 ticker
```

这样 20:30 生成的 batch 仍然覆盖日盘/夜盘/am/pm 的全部 ticker。

CTP 查询：

```cpp
CThostFtdcQryInstrumentField req{};
ReqQryInstrument(&req, requestId);
```

一次查全量，不在任务里按合约逐个查询。

字段来源：

```text
CThostFtdcInstrumentField:
  InstrumentID
  ProductID
  ProductClass
  ExchangeID
  VolumeMultiple
  PriceTick
  ExpireDate
  IsTrading
  OptionsType
  StrikePrice
  UnderlyingInstrID
  UnderlyingMultiple
  CombinationType

CThostFtdcRspUserLoginField:
  TradingDay
```

`trading_day` 的最终值以 CTP 登录响应的 `TradingDay` 为准；本地日历只用于 T-30 预检。

`planned_trading_day` 是**该 session 所属的交易日**，不是自然日：

```text
日盘：当天
夜盘：自然日的下一个交易日
```

20:30 夜盘跑在 D-1，planned 必须是 D；不能写自然日 D-1。

### 9.4 输出

规范文件：

```text
snapshots/<batch_id>/products.csv
snapshots/<batch_id>/instruments.csv
current -> snapshots/<batch_id>
```

文件头：

```text
products.csv
batch_id,trading_day,captured_at,product_id,exchange_id,product_class,
volume_multiple,price_tick,is_trading,attribute_conflict

instruments.csv
batch_id,trading_day,captured_at,instrument_id,product_id,exchange_id,
product_class,volume_multiple,price_tick,expire_date,is_trading,
options_type,strike_price,underlying_instr_id,underlying_multiple,
combination_type
```

`exchange_id` 在 `instruments.csv` / DB 中保留 CTP 原值（例如 `INE`）；只有 `contractfile` adapter 映射成 TB 代码（`INE -> SFE`）。

`batch_id`：

```text
product-master-<trading_day>-<session>-<HHMMSS>
例如：product-master-20261130-day-083000
      product-master-20261130-night-203000
```

`session` 取 `day` / `night`；同一交易日允许 day 和 night 两个 ready batch。

`captured_at` 使用带时区的 ISO8601，例如：

```text
2026-11-29T08:30:00+08:00
```

`product_class` 保留 CTP 原始代码：

```text
1  期货
2  期权
3  组合
4  即期
5  期转现
6  现货期权
7  TAS
I  MI
```

未知代码不直接失败：记录 P1 并保留原值；只有配置中明确需要该 class 的策略才拒绝发布。

`is_trading` 写 `0/1`。

`expire_date` 规范化：

```text
"" / "0" / "00000000" -> 空
其他 -> YYYYMMDD
```

组合/即期/期转现/TAS/MI 允许为空；期货/期权必须是 `YYYYMMDD`。

### 9.5 v1 范围

`instruments.csv` 写入 CTP 返回的全部合约类型。

`products.csv` 覆盖期货、期权、组合：

```text
key = (exchange_id, product_id, product_class)
```

聚合规则：

```text
期货 ProductClass == '1':
  volume_multiple = 活动合约唯一 VolumeMultiple
  price_tick      = 活动合约唯一 PriceTick
  is_trading      = 任一期货合约 IsTrading == 1
  attribute_conflict = false

期权 ProductClass == '2' / '6':
  volume_multiple = UnderlyingMultiple
  price_tick      = 该产品所有合约 PriceTick 的最小值
  is_trading      = 任一期权合约 IsTrading == 1
  attribute_conflict = PriceTick 不唯一

组合 ProductClass == '3' / 其他:
  volume_multiple = null
  price_tick      = null
  is_trading      = 任一合约 IsTrading == 1
  attribute_conflict = true
```

`attribute_conflict=true` 只表示 product 级字段不是单一值，不代表 batch 失败；具体合约仍以 `instruments.csv` 为准。

即使某产品当前全部合约停牌/过期，也生成 product 行和 contractfile 行；否则 TB controls 里的挂单/对价会因缺行直接失败。

`instruments.csv` 保留 `UnderlyingMultiple`、`StrikePrice` 等合约级字段。

### 9.6 执行流程

```text
1. 本地交易日历预检
   计算 planned_trading_day + target_session
   非交易日：退出 0
   非交易日不发布新 batch，T-15 门禁也跳过
   节前夜盘找不到下一交易日：退出 0，不发布 batch，不告警

2. 登录 CTP TraderApi
   校验 RspUserLogin.TradingDay == planned_trading_day
   不一致：batch failed
   ReqQryInstrument 全量查询
   必须收到 bIsLast，且所有 pRspInfo.ErrorID == 0
   300s 超时（可配置）：batch failed，保留 current
   实测全量 17k 行约 46s，留足余量

3. 校验原始响应
   空结果 / 缺 InstrumentID / 缺 ProductID -> batch failed
   未知 ProductClass -> P1；策略需要该 class 时 batch failed
   记录 ctp_rows

4. 内存聚合
   products: 所有 ProductClass（期货/期权/组合）
   期货活动合约属性冲突 -> batch failed
   仅非活动期货冲突 -> P2 告警
   期权 PriceTick 不唯一 -> attribute_conflict，不阻断
   instruments: 全部 ProductClass

5. 写 staging
   snapshots/<batch_id>/products.csv
   snapshots/<batch_id>/instruments.csv
   snapshots/<batch_id>/*.sha256
   fsync

6. 写 DB staging
   ors_snapshot_batch status = building
   insert product/instrument rows

7. 生成 contractfile staging
   snapshots/<batch_id>/contractfile
   不直接覆盖 /home/hft/tbdata/contractfile
   记录 contractfile_status / rows / sha256

8. 全量校验
   行数、唯一键、引用、字段范围、product 属性冲突
   与上一个 ready batch 做完整性/回归对比

9. DB status = publishing

10. 发布
    contractfile_publish = symlink:
      current -> snapshots/<batch_id>
      /home/hft/tbdata/contractfile 必须预先指向 current/contractfile
      软链接不存在：batch failed
    contractfile_publish = copy:
      current -> snapshots/<batch_id>
      snapshot/contractfile -> live.tmp -> fsync -> rename live
      崩溃窗口内 live 与 current hash 不一致，门禁阻止 TB

11. DB 事务
    同一 (task, trading_day, session) 的旧 ready -> superseded
    当前 batch -> ready

12. 失败
    按 9.9 的回滚 / published_unconfirmed / sweep 规则处理
    不要在步骤里重复另一套状态机
```

### 9.7 数据规则

#### Product 聚合

```text
key = (exchange_id, product_id, product_class)
所有 ProductClass 都生成 product 行
```

期货：

```text
volume_multiple = 活动合约唯一 VolumeMultiple
price_tick      = 活动合约唯一 PriceTick
is_trading      = 任一期货合约 IsTrading == 1
```

同一期货产品**正在交易**合约出现属性不一致：

```text
P1 product_attribute_mismatch
batch failed
不发布新 current
```

同一期货产品**只有非交易/过期**合约出现属性不一致：

```text
P2 product_attribute_mismatch_inactive
按 InstrumentID 排序取第一个值
仅告警，不阻断
```

期权：

```text
volume_multiple = UnderlyingMultiple
price_tick      = 所有该产品期权合约 PriceTick 的最小值
is_trading      = 任一期权合约 IsTrading == 1
attribute_conflict = PriceTick 不唯一
```

期权 `PriceTick` 不一致是正常现象，不阻断 batch。

组合：

```text
volume_multiple = null
price_tick      = null
is_trading      = 任一组合合约 IsTrading == 1
attribute_conflict = true
```

不允许静默取第一个值（期货活动合约冲突时）。所有挂牌产品都有 product 行，即使当前全部停牌。

#### Instrument

```text
key = (exchange_id, instrument_id)
```

规则：

```text
InstrumentID 非空
ProductID 非空
ProductClass 已知（1/2/3/4/5/6/7/I）
期货/期权 VolumeMultiple > 0
期货/期权 PriceTick > 0
expire_date 规范化后为空或 YYYYMMDD
```

期权/组合字段：

```text
options_type         CTP OptionsType 原值
strike_price         CTP StrikePrice
underlying_instr_id  CTP UnderlyingInstrID
underlying_multiple  CTP UnderlyingMultiple
combination_type     CTP CombinationType
```

期货：

```text
options_type = 空
strike_price = 空
underlying_instr_id = 空
underlying_multiple = 空
combination_type = 空
```

未知 `ProductClass`：

```text
保留原值
P1 unknown_product_class
如果当前策略配置不需要该 class，继续
```

不从 `OnRtnInstrumentStatus` 推断期权/组合字段。

### 9.8 数据库

表可以重新设计，不要求沿用 `tbinstrument_info`。

最小表：

```sql
ors_snapshot_batch (
  batch_id            text primary key,
  task                text not null,
  trading_day         char(8) not null,
  session             char(4) not null,   -- day / night
  captured_at         timestamptz not null,
  status              text not null,   -- building / publishing / published_unconfirmed / ready / failed / superseded
  replaces_batch_id   text,
  product_rows        integer not null default 0,
  instrument_rows     integer not null default 0,
  ctp_rows            integer not null default 0,
  contractfile_status text,            -- disabled / building / ready / failed
  contractfile_rows   integer,
  contractfile_sha256 text,
  broker_id           text,
  front               text,
  error_code          text,
  error_message       text,
  created_at          timestamptz not null,
  published_at        timestamptz
);

create unique index ors_snapshot_batch_ready_session
  on ors_snapshot_batch (task, trading_day, session)
  where status = 'ready';

ors_product_snapshot (
  batch_id           text not null,
  exchange_id        text not null,
  product_id         text not null,
  product_class      char(1) not null,
  volume_multiple    integer,
  price_tick         numeric(18,8),
  is_trading         boolean not null,
  attribute_conflict boolean not null default false,
  primary key (batch_id, exchange_id, product_id, product_class)
);

ors_instrument_snapshot (
  batch_id             text not null,
  exchange_id          text not null,
  instrument_id        text not null,
  product_id           text not null,
  product_class        char(1) not null,
  volume_multiple      integer,
  price_tick           numeric(18,8),
  expire_date          char(8),
  is_trading           boolean not null,
  options_type         text,
  strike_price         numeric(18,8),
  underlying_instr_id  text,
  underlying_multiple  numeric(18,8),
  combination_type     text,
  primary key (batch_id, exchange_id, instrument_id)
);
```

保留策略：

```text
ready batch 至少保留 30 天
failed/publishing batch 至少保留 7 天
```

只有 `status = ready` 且被 `current` 引用的 batch 可以被下游使用。`ready` 只代表 CSV+DB 发布成功；TB 的 `contractfile` 依赖还要单独检查 `contractfile_status = ready`。

### 9.9 原子发布与 last-good

`current` 是唯一发布指针：

```text
snapshots/
  product-master-20261130-day-083000/
    products.csv
    instruments.csv
    contractfile
  product-master-20261130-night-203000/
current -> product-master-20261130-day-083000
```

`current` 只做一次原子切换，CSV、DB 行、contractfile 都在同一个 snapshot 目录里。

`contractfile_publish = symlink` 时，TB 的硬编码路径必须是链接：

```text
/home/hft/tbdata/contractfile -> <snapshots>/current/contractfile
```

这样切换 `current` 就同时发布 CSV 和 contractfile，不需要两个独立提交点。

`contractfile_publish = copy` 时，`current` 切换后再 copy/rename live 文件；中间存在 hash 不一致窗口，T-15 门禁必须直接校验 live 文件，不能放行。

`previous` 不再维护软链接；需要时从 DB 查：

```sql
select batch_id
from ors_snapshot_batch
where task = 'product-master'
  and status = 'ready'
  and batch_id <> $current_batch_id
order by published_at desc
limit 1;
```

发布顺序：

```text
1. staging 文件/contractfile 全部写完并校验
2. DB 行插入，status = building
3. DB status = publishing
4. 原子切换 current
5. DB 事务：同 (task, trading_day, session) 旧 ready -> superseded
   当前 batch -> ready
```

失败时：

```text
第 4 步前失败：
  current 不变
  DB status = failed

第 4 步后、第 5 步前 DB 更新失败：
  尝试 current 回退到 replaces_batch_id
  成功 -> DB status = failed
  回退失败 -> DB status = published_unconfirmed

第 4 步后、第 5 步前进程崩溃：
  T-15 门禁先跑 sweep（owner = gate，N = 2 分钟或 task lock 已释放）
  如果 current 指向的 batch_id == publishing 的 batch_id：
      重新校验 current
      通过 -> status = ready
      失败 -> current 回退到 replaces_batch_id，status = failed
  如果 current 仍指向旧 batch：
      status = failed
```

`published_unconfirmed` 只能由门禁重新校验后转成 `ready`，不能直接给下游使用。

不允许：

```text
把 failed/partial batch 设为 current
用过期 current 静默启动 TB
手工改 symlink 发布
```

回滚：

```text
ors_data_task --task product-master --publish <batch_id>
```

约束：

```text
只允许同一 trading_day + session 内的 batch
必须重新跑完整校验
```

复用主发布状态机：

```text
1. 当前 ready batch -> superseded
2. 目标 batch -> publishing
3. 切换 current
4. 目标 batch -> ready
```

`copy` 模式还要重复 live contractfile 的 copy/fsync/rename。

不允许跨交易日/跨 session 回滚；跨日恢复走重新采集。不能只切 symlink。

sweep 还要覆盖：

```text
status = ready 但 current 指向别的 batch
```


### 9.10 contractfile adapter

`contractfile` 不是规范数据源，不回写 `instruments` 表。

输出路径：

```text
/home/hft/tbdata/contractfile
```

#### 文件格式

公司 TB 生成器 `TB_bin/bin/ouput_instrement_info.py` 输出 6 列，带 header：

```text
INSTRUMENT TICKSIZE LOTSIZE EXCHANGE PRICEFACTOR CONTRACTFACTOR
```

TB `Instrument::FillContractSpecs()` 会先 `getline` 跳过第一行，然后按空格取：

```text
Tokens[0] INSTRUMENT
Tokens[1] TICKSIZE
Tokens[2] LOTSIZE
Tokens[3] EXCHANGE
Tokens[4] PRICEFACTOR
Tokens[5] CONTRACTFACTOR
```

#### 期货规则

对每个 `product_class == '1'` 的期货产品：

```text
alias = name.csv[product_id]（缺失则用 product_id）
exchange_map:
  SHFE -> SFE
  INE  -> SFE
  CZCE -> ZCE
  DCE  -> DCE
  CFFEX -> CFFEX
  GFEX -> GFEX
  unknown -> batch failed
month = 0..12（相对月份，不是日历月）
```

`month` 是 TB 的 13 个相对月份槽位，不是 `YYYYMM`；换月后索引会移动。

生成两组行：

```text
<alias>_F_<month>_<exchange>
<product_id>_F_<month>_<exchange>
```

字段：

```text
TICKSIZE       = products.price_tick
LOTSIZE        = products.volume_multiple
EXCHANGE       = exchange_map[exchange_id]
PRICEFACTOR    = 0
CONTRACTFACTOR = FUTCOM
```

精确重复行去重。

示例：

```text
au_F_0_SFE 0.02 1000 SFE 0 FUTCOM
ag_F_0_SFE 1 15 SFE 0 FUTCOM
```

`name.csv` 只负责 TB ticker 别名，不负责合约规格。

`alias` 不是中文显示名。它必须与 `controls/*`、`models/*` 中的 ticker 逐字一致；否则 TB `FillContractSpecs()` 的 `strcmp` 匹配失败，tick/lot 保持 `-1`，进程 `exit(1)`。

adapter 必须校验：

```text
每个 active control/model ticker 都能在 contractfile 找到完全相同的 INSTRUMENT
```

#### 期权规则

公司 TB 生成器对期权使用 `CONTRACTFACTOR=OPTCOM`，并按 `InstrumentID` 解析：

```text
^([a-zA-Z]+)(\d+)([a-zA-Z]+)(\d+)$
^([a-zA-Z]+)(\d+)\-([a-zA-Z]+)\-(\d+)$
```

实际 CTP 期权 ID 格式随交易所不同，而且参考脚本的期权命名与线上 `contractfile` 并不一致：

```text
脚本把年份写进月份槽位
线上文件实际使用月份 1..12
```

期权 contractfile 继续维护，但规则不能直接从参考脚本复刻。

要求：

```text
CONTRACTFACTOR = OPTCOM
TICKSIZE = instruments.price_tick
LOTSIZE  = instruments.volume_multiple
按交易所 + 品种维护期权命名规则
规则版本化，变更必须跑 golden-file 回归
每个期权 InstrumentID 必须能生成唯一 INSTRUMENT
生成不了的期权 -> batch failed，不静默跳过
```

golden-file 回归：

```text
取当前线上 contractfile 的期权行
与 instruments.csv 的期权 InstrumentID 对齐
验证 product / month / C-P / strike / exchange 解析一致
```

命名规则和映射表放在 adapter 配置里，不在代码里写死临时正则。

#### 其他输出

公司 TB 生成器还会输出：

```text
SimpleChinaInstruments
每行两个空格分隔字段：<alias> <product_id>
无 header
```

`tbsrc-main_20250225` 没有读取 `SimpleChinaInstruments` 的代码；默认不生成，只有确认下游消费者后再加。

#### 原子写

```text
contractfile_publish = symlink:
  contractfile staging 写入 snapshot 目录
  current 软链接指向 snapshot
  /home/hft/tbdata/contractfile -> current/contractfile

contractfile_publish = copy:
  snapshot/contractfile -> live.contractfile.tmp
  fsync
  rename live.contractfile
  崩溃窗口由门禁的 live sha256 校验兜底
```

adapter 必须校验每行：

```text
恰好 6 个 token
无引号
无内部空白
TICKSIZE > 0
LOTSIZE > 0
EXCHANGE ∈ {SFE, ZCE, DCE, CFFEX, GFEX}
```

adapter 失败：

```text
batch.status = ready（CSV+DB 已发布）
contractfile_status = failed
如果 TB 依赖 contractfile，启动门禁阻止 TB
```

如果现场不能把 `/home/hft/tbdata/contractfile` 做成 `current` 软链接，门禁必须直接校验 live 文件的 sha256/行数，不能用 snapshot 里的副本代替。

### 9.11 校验

必须通过：

查询完整性：

```text
收到 bIsLast
所有 pRspInfo.ErrorID == 0
300s 内完成（实测全量约 46s）
ctp_rows == instruments.csv 行数（当前写全部 CTP 行）
```

基础校验：

```text
instruments.csv 行数 > 0
products.csv 产品数 > 0（期货/期权/组合）
CSV 的 batch_id/trading_day/session 一致
(exchange_id, instrument_id) 无重复
(exchange_id, product_id, product_class) 无重复
每个 IsTrading==1 期货/期权 instrument 都能找到 product
期货/期权 VolumeMultiple > 0
期货/期权 PriceTick > 0
is_trading ∈ {0,1}
expire_date 为空或 YYYYMMDD
期货活动产品属性无冲突
期权 price_tick 不一致时 attribute_conflict=true
```

完整性/回归：

```text
配置涉及的交易所都出现（SFE/ZCE/DCE/CFFEX/GFEX）
instrument_rows 不低于上一个 ready batch 的 70%
active_instruments = IsTrading==1 且 expire_date >= trading_day
active_instruments 集合不缩小（delist.txt 除外）
active control/model 引用的 ProductID 都有 product 行
active control/model 引用的 ticker 都有 contractfile 行
```

不比较全部 `InstrumentID` / `ProductID`：合约到期、产品停牌会导致正常收缩。

比较上一 batch 时，必须用**当前 trading_day** 重新计算 active 集合：

```text
IsTrading == 1
且 (expire_date 为空 或 expire_date >= 当前 trading_day)
```

上一 batch 里已经到期、当前不再 active 的行不计入收缩。

`delist.txt` 格式：

```text
product,au,reason,until
instrument,au2612,reason,until
```

`until` 为空表示永久移除；否则到该交易日为止。


contractfile：

```text
header == INSTRUMENT TICKSIZE LOTSIZE EXCHANGE PRICEFACTOR CONTRACTFACTOR
每行恰好 6 个 token，无引号、无内部空白
TICKSIZE > 0
LOTSIZE > 0
EXCHANGE ∈ {SFE, ZCE, DCE, CFFEX, GFEX}
每个 active control/model ticker 都有完全同名的行
至少包含一个期货产品 × 13 个月
live /home/hft/tbdata/contractfile 的 sha256 == batch.contractfile_sha256
```

文件校验值：

```text
products.csv.sha256
instruments.csv.sha256
contractfile.sha256
```

`batch_id/trading_day` 一致性只检查 CSV；`contractfile` 用 sha256/行数证明来源。

### 9.12 启动门禁

T-15 门禁检查：

```text
先跑 publishing / published_unconfirmed sweep
current 存在
batch.status == ready
batch.trading_day == 目标交易日（CTP TradingDay）
batch.session == 目标 session（day / night）
captured_at ∈ [T-60min, T-0]
product_rows / instrument_rows 与 CSV 一致
products.csv / instruments.csv sha256 通过
contractfile_status == ready（TB 依赖时）
live /home/hft/tbdata/contractfile sha256 == batch.contractfile_sha256
live contractfile header / 行数 / 6 token 正确
active control/model ticker 全部存在
```

`captured_at` 窗口固定为会话开始前 60 分钟内；不是“随便一个近期时间”。

非交易日：

```text
product-master 退出 0
T-15 门禁跳过
不要求新 batch
```

失败：

```text
不启动 TB
不静默使用旧 current
P1 告警
```

### 9.13 调度与并发

```text
日盘：D 08:30  T-30 运行 product-master(session=day)
夜盘：D-1 20:30 T-30 运行 product-master(session=night)

T-15 门禁校验
T-10 启动 TB / 交易 ORS
```

不挂在 ORS/TB 启动脚本里。同一交易日允许一个 day batch 和一个 night batch 同时为 ready。

单实例锁：

```text
flock /var/run/quantlink/product-master.lock
或 DB advisory lock
拿不到锁：退出 0，不登录 CTP
```

CTP 账户：

```text
已确认：product-master 与交易 ORS 共用同一个 CTP 账户
```

因此必须串行：

```text
T-30 运行 product-master
数据任务启动前确认交易 ORS 未登录
检测到 ORS 已登录：不登录 CTP，batch failed，P1 告警
绝对不能把交易 ORS 踢下线
```

同账户串行不是“排班假设”，由文件锁 + ORS 登录状态检查保证。

交易日历：

```text
工具：quantlink-data/tools/trading_calendar/update_trading_days.py
默认文件：quantlink-data/tools/trading_calendar/trading_days.txt
生产文件：/etc/quantlink-data/trading_days.txt
自动检查：quantlink-data-calendar-check.timer（每天 06:15）
更新：--online 使用 timor.tech，失败回退内嵌 HOLIDAYS
巡检：--check 逐日检查内部缺口，失败 fail-closed
依赖：无，脚本和日历都在 quantlink-data 内
```

product-master 只读该文件，不自己爬日历。日历不覆盖目标日期时：

```text
product-master 不发布新 batch
P1 告警
```

### 9.14 验收

```text
1. 空 CTP 结果 / 无 bIsLast / 查询超时 -> batch failed，current 不变
2. 正常查询 -> products.csv / instruments.csv / DB 一致，ctp_rows == instrument_rows
3. 同一 IsTrading==1 期货产品属性冲突 -> P1，batch failed
4. current 单指针切换原子；失败按 9.9 回退或 published_unconfirmed，不静默污染 current
5. live contractfile sha256 == batch.contractfile_sha256
6. contractfile 可通过 TB FillContractSpecs 解析
7. contractfile 期货 13 个月 × alias/product_id 行完整，期权通过 golden-file 对齐
8. active control/model ticker 全部能在 contractfile 逐字匹配
9. 不读取 tbinstrument_info
10. 不修改交易 ORS / Aeron / 订单
11. 非交易日退出 0，不发布新 batch，门禁跳过
12. 同一交易日同一 session 重复执行不会产生两个 ready batch；day/night 可并存
13. --publish <batch_id> 仅限同一 trading_day + session，重新跑完整校验，并 demote 旧 ready -> superseded
14. products.csv 包含期货/期权/组合；期货活动冲突失败，期权 price_tick 冲突标 attribute_conflict
15. 期权 contractfile 通过 golden-file 回归，未识别期权 ID 时 batch failed
```

### 9.15 待确认

已确认：

```text
1. product-master 与交易 ORS 共用同一 CTP 账户 -> 必须串行
2. products.csv 覆盖期货/期权/组合产品级聚合
3. 期权 contractfile 命名规则继续维护
4. 交易日历使用 quantlink-data/tools/trading_calendar（自包含）
5. ready batch 保留 30 天，failed/publishing 保留 7 天（可配置）
```

`name.csv` / controls ticker：

```text
name.csv 由 TB 策略配置维护方维护
新增产品时同时补 name.csv
adapter 校验 controls/{am,day,night,pm} + models 的 ticker 并集
缺 ticker -> 门禁阻止 TB，不静默回退
```

剩余待确认：

```text
1. name.csv 的具体维护人
2. 期权 golden-file 规则变更由谁批准
```

已定：

```text
current 是文件发布指针
DB status 是批次状态
门禁必须同时校验 current 和 DB，不允许二选一
```

---

## 10. fee-snapshot

`fee.csv` 不是 ORS 任务，也不是 CTP 查询。

建议单独作为静态数据任务：

```text
fee-snapshot
  source: /mnt/hft/data/fee.csv 或费率配置/DB
  output: fee.csv
  optional DB: ors_fee_snapshot
```

要求：

```text
按 instrument 匹配
找不到费率 -> 告警/阻止 TB
不能静默使用旧费率
```

如果 fasttrade 可以改成从 DB 读费率，可以不生成 fee.csv；否则保留文件适配。

---

## 11. 启动门禁与 last-good

脚本失败时：

```text
不发布新 snapshot
保留上一个 ready 快照
告警
```

启动前门禁：

```text
snapshot 存在
status=ready
trading_day 正确
captured_at 未过期
文件/行数/家族完整
```

门禁失败：

```text
不启动 TB
```

不是等 TB 自己加载文件失败才阻止；TB 的 `exit(1)` 只是最后一道防线。

`last-good` 可以保留，但不能把 failed/partial 当 current，也不能在过期时静默使用。

---

## 12. 对 quantlink-ors / fasttrade 的映射

### quantlink-ors

需要：

```text
CTP 配置
RMS XML
INSTRUMENTS
```

不需要：

```text
fee.csv
contractfile
position.csv（v4 交易 ORS 自己查 CTP）
```

### fasttrade / TB

需要评估：

```text
contractfile         继续用，还是改读 instruments.csv/DB
fee.csv              继续用，还是改读 DB
OptionsParams        继续用
RolloverOverrideFile 继续用
CombinedInstruments  继续用
daily_init.*         状态，不由数据任务生成
models/controls/params/config 继续用
```

---

## 13. 待确认

1. quantlink-ors 数据任务与交易 ORS 是否共用同一个 CTP 账户？
   - 共用：必须串行，T-30 运行。
   - 独立数据账户：可独立调度。
2. fasttrade 是否继续依赖旧 `contractfile` 合成命名，还是改为读 `instruments.csv` / DB？
3. `fee.csv` 继续作为文件，还是改为 DB 读取？
4. `position.csv` 是否还要兼容旧消费者？
5. 190 上 `OptionsParams` / `RolloverOverrideFile` 两份副本以哪份为准？
