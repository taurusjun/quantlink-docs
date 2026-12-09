# 001 Pairwise 业务表与 tb_origin 映射（v4）

> 编号沿革：原 `002-pairwise-business-tb-mapping.md` → `001`（2026-12-09 目录重整）。

- 状态：参考记录
- 日期：2026-12-01
- 目的：把 Pairwise 的业务需求翻译成可核对的配置/代码项
- 范围：`TradeBot_China` 历史运行配置 + `tb_origin` 的 `PairwiseArbStrategy`
- 不是：当前生产配置、最终业务规则或 Java 实现方案

## 1. 结论

`tb_origin` 没有一张集中式的“业务表”。  
Pairwise 的业务参数分散在：

```text
control 文件       Pair、交易时段
model 文件         差价阈值、报价量、仓位、风控参数
StrategyConfig     执行标签 ACCOUNT、全局仓位/订单上限
fee.csv            手续费、合约乘数
daily_init        持仓、平均差价恢复
代码               保护、超时、拒单上限、收盘逻辑
```

其中 `ACCOUNT` 是 tb_origin 的 TB 执行标签，不是 CTP 账户。CTP 账户、BrokerID/InvestorID、RMS 和账户持仓都在 ORS 侧；TradeBot 不读取账户持仓/资金。

本文用 `TradeBot_China` 的实际 Pair 配置做样例，并把“配置值”和“代码实际行为”分开记录。

两个待确认项已经在 `tb_origin` 代码中核准：

1. `ASK_MAX_SIZE = 0` 不是“ask 完全禁用”，而是“第一条腿不允许净开空；只能卖出已有净多”。
2. `UPNL_LOSS / STOP_LOSS / MAX_LOSS` 在基础 `PairwiseArbStrategy` 主链里没有被执行；`CheckSquareoff` 被 Pairwise 的 `MDCallBack` 绕过了。

## 2. 实际参考配置

### 2.1 Control

```text
TradeBot_China/bin/controls/day/control.ag2502.ag2504.par.txt.92201
```

```text
ag_F_2_SFE ./models/model.ag2502.ag2504.par.txt.92201 SFE 16 TB_PAIR_STRAT 0100 0700 ag_F_4_SFE
```

对应实际合约：

```text
A = ag2502
B = ag2504
```

夜盘控制文件：

```text
TradeBot_China/bin/controls/night/control.ag2502.ag2504.par.txt.92201
```

```text
ag_F_2_SFE ./models/model.ag2502.ag2504.par.txt.92201 SFE 16 TB_PAIR_STRAT 1300 1830 ag_F_4_SFE
```

### 2.2 Model

```text
TradeBot_China/bin/models/model.ag2502.ag2504.par.txt.92201
```

关键值：

```text
MAX_QUOTE_LEVEL 3
SIZE 4
MAX_SIZE 16

BID_SIZE 4
BID_MAX_SIZE 32
ASK_SIZE 4
ASK_MAX_SIZE 0

BEGIN_PLACE 5.006894
LONG_PLACE 7.510341
SHORT_PLACE 2.503447

BEGIN_REMOVE 2.0027576
LONG_REMOVE 3.0041364
SHORT_REMOVE 1.0013788

CROSS 3
SUPPORTING_ORDERS 2

UPNL_LOSS 100000
STOP_LOSS 100000
MAX_LOSS 100000

PRICE_RATIO 1
HEDGE_THRES 1
HEDGE_SIZE_RATIO 1
ALPHA 0.0000240672
AVG_SPREAD_AWAY 20
```

### 2.3 全局策略配置

```text
TradeBot_China/bin/config/StrategyConfig.cfg
```

```text
ACCOUNT=OWN
MAX_POS_SIZE=1000
MAX_ORDERS=5000
```

### 2.4 Fee

```text
TradeBot_China/data/fee.csv
```

`ag2502` / `ag2504` 行：

```text
SHFE,ag2502,1.005e-05,1.005e-05,0.0,0.0,15,...
SHFE,ag2504,1.005e-05,1.005e-05,0.0,0.0,15,...
```

含义：

```text
买卖手续费率：1.005e-05 × 成交金额（每边）
按手数费用：0
合约乘数：15
```

### 2.5 历史恢复状态

```text
TradeBot_China/data/daily_init.92201
```

```text
StrategyID 2day avgPx m_origbaseName1 m_origbaseName2 ytd1 ytd2
92201 0 -24.441424 ag_F_2_SFE ag_F_4_SFE -2 2
```

只作为历史恢复状态参考：

```text
平均差价初始值：-24.441424
2day：0
A 历史净仓：-2
B 历史净仓：+2
```

这份历史文件不能单独证明当前配置的 `ASK_MAX_SIZE` 语义，见 §4.1。

## 3. 业务表

| 业务项 | 实际填法 | 性质/来源 |
|---|---|---|
| A 腿 | `ag2502` | control |
| B 腿 | `ag2504` | control |
| 策略类型 | `TB_PAIR_STRAT` | control |
| 报价腿 | A | 代码：`m_firstStrat` |
| 保护腿 | B | 代码：`m_secondStrat` |
| 数量比例 | 1:1 | 由 `Exposure()` 净仓相抵得出（`PairwiseArbStrategy.cpp:641-646`）；合约乘数来自 `contractfile`（`common/Instrument.cpp:1596-1597`），**不在 fee.csv** |
| 正常差价 | `mid(A) - mid(B)` 的慢速平均 | 代码 `currSpreadRatio` |
| 平均差价初值 | `-24.441424` | 历史 `daily_init`，不代表当前配置 |
| 平均差价更新 | `ALPHA = 0.0000240672` | 约 28,800 次首腿更新减半，不是固定分钟 |
| 外部偏移 | `tValue` | 运行时可调，模型文件没有 |
| 基础入场阈值 | `BEGIN_PLACE = 5.006894` | model |
| 多头偏斜上限 | `LONG_PLACE = 7.510341` | model |
| 空头偏斜下限 | `SHORT_PLACE = 2.503447` | model |
| 撤报价基准 | `BEGIN_REMOVE = 2.0027576` | 撤报价，不是平仓 |
| 多头撤报价 | `LONG_REMOVE = 3.0041364` | 撤报价，不是平仓 |
| 空头撤报价 | `SHORT_REMOVE = 1.0013788` | 撤报价，不是平仓 |
| 单次报价量 | `BID_SIZE / ASK_SIZE = 4` | model |
| 单边最大仓位 | `BID_MAX_SIZE = 32`，`ASK_MAX_SIZE = 0` | 见 §4.1 |
| 策略内部规模 | `MAX_SIZE = 16` | 阈值缩放参数，不等于最终单边上限 |
| 报价档位 | `MAX_QUOTE_LEVEL = 3` | model |
| 最大支持订单数 | `SUPPORTING_ORDERS = 2` | 报价侧在途订单限制 |
| 对冲触发 | 第一腿成交、敞口阈值、时间条件 | 代码 |
| 对冲阈值 | `HEDGE_THRES = 1`，当前约 4 手 | `HEDGE_THRES × max(SIZE,BID_SIZE,ASK_SIZE)`，`:131` |
| 对冲方式 | 主动成交 `CROSS`，在 `CommonClient::SendNewOrder`（`main/CommonClient.cpp:998-1001`）被映射为 **`FAK`（立即成交否则撤销）**，所以对冲单不挂单 | 代码 |
| 对冲价格 | 第二腿 `bidPx[0] − (++m_agg_repeat)·SLOP·tick`（卖）/ `askPx[0] + (++m_agg_repeat)·SLOP·tick`（买）：每轮第一次 1 tick，同轮内再对冲按 2、3…tick 递增且基础 Pairwise 无上限；`m_agg_repeat` 在 `SendOrder` 末尾归零（`:407`） | `:805`/`:824`，`SLOP` 默认 1 |
| 对冲最大在途单 | 2 个 | 代码硬编码 |
| 价差失效 | `AVG_SPREAD_AWAY = 20` | 偏离 `20 × tickSize` 时停止 |
| 最大拒单 | 200 | 代码硬编码 |
| 最大亏损配置 | `UPNL_LOSS/STOP_LOSS/MAX_LOSS = 100000` | 配置存在，但当前 Pairwise 主链不执行 |
| 回撤告警 | `MAX_DRAWN_DOWN`（配置未设） | 仅**日志 + 监控告警**（`:1427`），不停单、不改状态 |
| 深度价 | `FADE_TICKS` | 模型键，`calculate_vwap_px()`（`:1314`/`:1333`）用它把末档再退 n 个 tick |
| 交易时段 | 日盘 `0100-0700`，夜盘 `1300-1830` | control |
| 收盘停止 | 收盘前 3 分钟撤单/停止，前 1 分钟强制停止 | 代码 |
| 手续费 | 买卖各 `1.005e-05 × 成交金额`，按手费用 0，乘数 15 | fee.csv |
| 隔夜 | `daily_init` 有历史持仓 | 代码没有强制平仓保证 |
| 审计 | TBLOG、监控、`daily_init` | 没有结构化事件流 |

## 4. 两个待确认项的代码结论

### 4.1 `ASK_MAX_SIZE = 0` 的语义

可以从 `tb_origin` 代码确认。

`PairwiseArbStrategy::SetThresholds`：

```cpp
m_firstStrat->m_tholdBidMaxPos = m_thold->BID_MAX_SIZE;
m_firstStrat->m_tholdAskMaxPos = m_thold->ASK_MAX_SIZE;
```

`PairwiseArbStrategy::SendOrder` 的卖出分支：

```cpp
if (m_firstStrat->m_netpos * -1 < m_firstStrat->m_tholdAskMaxPos)
```

当 `ASK_MAX_SIZE = 0` 时：

```text
netpos > 0（净多）:
  -netpos < 0 -> true
  允许卖出，用于减少已有净多

netpos = 0（空仓）:
  0 < 0 -> false
  不允许新开空

netpos < 0（净空）:
  正数 < 0 -> false
  不允许继续开空
```

所以准确语义是：

```text
ASK_MAX_SIZE = 0
  = 第一条腿不允许净开空
  = 允许卖出已有净多
  = 不是“ask 完全禁用”
```

不是：

```text
完全不能卖
```

成交数量还有：

```cpp
int qty_at_most =
    (int)(m_thold->ASK_MAX_SIZE
          + m_firstStrat->m_netpos
          - m_firstStrat->m_sellOpenQty);
```

当 `netpos > 0` 时，这个数量是可用于减多的数量；当 `netpos <= 0` 时，不会通过这个分支新开空。

需要注意：

```text
daily_init.92201 的 ytd1 = -2
```

这说明历史文件里第一条腿曾经是净空。  
它可能来自不同配置、不同版本或人工持仓，不能反过来证明当前 `ASK_MAX_SIZE=0` 允许开空。应以当前代码语义为准。

### 4.2 `UPNL_LOSS / STOP_LOSS / MAX_LOSS` 是否执行

`ExecutionStrategy::CheckSquareoff` 是这些限制的执行点：

```cpp
// ExecutionStrategy.cpp:2177
void ExecutionStrategy::CheckSquareoff(MarketUpdateNew *up)
{
    ...
    if (m_netPNL < m_thold->MAX_LOSS * -1) ...
    if (m_unrealisedPNL < m_thold->UPNL_LOSS * -1 ||
        m_netPNL < m_thold->STOP_LOSS * -1) ...
}
```

但 `CheckSquareoff` 只在基类行情回调中调用：

```cpp
// ExecutionStrategy.cpp:809
void ExecutionStrategy::MDCallBack(MarketUpdateNew *up)
{
    ...
    CheckSquareoff(up);
}
```

基础 `PairwiseArbStrategy` 重写了 `MDCallBack`：

```cpp
// PairwiseArbStrategy.cpp:839
void PairwiseArbStrategy::MDCallBack(MarketUpdateNew *up)
{
    ...
    m_firstStrat->MDCallBack(up);
    m_secondStrat->MDCallBack(up);
    ...
}
```

它没有调用 `ExecutionStrategy::MDCallBack`，所以不会走 `CheckSquareoff`。

两腿的 `ExtraStrategy::MDCallBack` 里调用被注释：

```cpp
// ExtraStrategy.cpp:511
// CheckSquareoff( up ) ;
```

全文件搜索 `CheckSquareoff(` 只看到：

```text
ExecutionStrategy.cpp:809  基类 MDCallBack
ExecutionStrategy.cpp:2177 定义
ExtraStrategy.cpp:511      注释
```

因此基础 `PairwiseArbStrategy` 的实际结论是：

```text
UPNL_LOSS  配置存在，但主链不执行
STOP_LOSS  配置存在，但主链不执行
MAX_LOSS   配置存在，但主链不执行
```

`AVG_SPREAD_AWAY` 和收盘时间限制仍然在 Pairwise 自己的 `MDCallBack` 里执行：

```cpp
if (abs(currSpreadRatio - avgSpreadRatio) >
    tickSize * AVG_SPREAD_AWAY)
{
    HandleSquareoffNow();
}
...
EndTimeAggEpich();
EndTimeEpoch();
```

所以不能把 model 里的 `MAX_LOSS=100000` 当成已经生效的止损。  
如果业务需要止损，必须明确由哪一层执行，并在新实现中补上。

## 5. 配置里存在但当前 Pairwise 主链未使用的值

模型文件还有：

```text
CROSS 3
PRICE_RATIO 1
HEDGE_SIZE_RATIO 1
PIL_FACTOR 0
OPP_QTY 1000
```

在基础 `PairwiseArbStrategy` 中没有看到它们参与实际报价/对冲计算：

- `CROSS` 没有明确用于基础 Pairwise 的对冲价格；对冲价格主要用 `SLOP`。
- `PRICE_RATIO` 主要在日志里出现。
- `HEDGE_SIZE_RATIO` 没有明显参与对冲数量计算。
- `PIL_FACTOR`、`OPP_QTY` 在当前基础 Pairwise 中没有明显使用点。

可以保留为历史参数，但不能把它们当作当前业务规则。

## 5.1 2026-12-09 复核

配置语义已在 §3 落地（新增/修正：`CROSS → FAK` 的行、`MAX_DRAWN_DOWN` 只告警、`FADE_TICKS`
是模型键、对冲价格按 `m_agg_repeat` 递增、`HEDGE_THRES × max(SIZE,BID_SIZE,ASK_SIZE)`）。

本节的参数覆盖分类与差距结论不在这里复述——按 `README.md` 的归属规则：

- 模型键覆盖分类（30 键：21 已实现 / 3 惰性 / 6 未实现）与输入文件对照 → `003`；
- 方法可达性（含 `SetCheckCancelQuantity`、`GetInstrumentStats`）→ `002`。

## 6. 不能从配置还原的业务问题

以下内容必须由交易员/策略负责人确认：

```text
为什么选 ag2502/ag2504
为什么 ALPHA 是 0.0000240672
为什么基础入场是 5.006894
ASK_MAX_SIZE=0 是否是“只做多第一条腿”的业务决定
MAX_LOSS/UPNL/STOP 应由谁执行
保护腿失败后的业务动作
是否允许隔夜
收盘是否必须平仓
手续费之外的实际滑点假设
审计保留多久
```

## 7. 代码事实来源

```text
tb_origin/tbsrc/Strategies/PairwiseArbStrategy.cpp
  SendOrder:204
  ORSCallBackNomal:569
  ShouldHedge:741
  Hedge:797
  MDCallBack:839
  SetThresholds:1260
  calculate_vwap_px:1307

tb_origin/tbsrc/Strategies/ExecutionStrategy.cpp
  MDCallBack:783
  CheckSquareoff:2177

tb_origin/tbsrc/Strategies/ExtraStrategy.cpp
  SendOrder:9
  MDCallBack:489
  CheckSquareoff 注释:511

TradeBot_China/bin/controls/day/control.ag2502.ag2504.par.txt.92201
TradeBot_China/bin/controls/night/control.ag2502.ag2504.par.txt.92201
TradeBot_China/bin/models/model.ag2502.ag2504.par.txt.92201
TradeBot_China/bin/config/StrategyConfig.cfg
TradeBot_China/data/fee.csv
TradeBot_China/data/daily_init.92201
```
