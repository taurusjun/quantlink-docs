# 004 PairArb / 配对交易：外部代码架构调研

- 状态：DRAFT / research
- 日期：2026-12-05
- 范围：QuantConnect LEAN、NautilusTrader、Hummingbot、ArbitrageLab
- 目的：看这些项目如何划分策略、订单、仓位、PnL、执行和状态，给 `010-pairarb-strategy-java-design.md` 提供外部参照
- 不是：推荐直接套用某个框架；市场、语言、部署和数据模型都不同

## 1. 结论

这四类项目的分层不一样，但有一个共同点：

```text
配对信号 / 策略决策
  != 订单生命周期
  != 仓位和 PnL 账本
  != 交易引擎
```

区别在于“账本放在哪”：

| 项目 | 配对逻辑放在哪 | 订单/仓位/PnL 归谁 | 适合借鉴什么 |
|---|---|---|---|
| QuantConnect LEAN | AlphaModel | 引擎的 Portfolio/Execution | 配对 Insight、Alpha/执行分层 |
| NautilusTrader | Strategy / Actor | 引擎的 Cache/Portfolio/ExecutionEngine | 事件边界、集中状态、可重放 |
| Hummingbot | Controller | Executor + Connector | Controller/Executor 分工、dominant/hedge 两腿 |
| ArbitrageLab | 研究/统计模块 | 不负责运行时 | 价差、协整、对冲比例模型 |

对 `010` 的直接结论：

- **10 的“策略聚合拥有 LegLedger”更接近 Hummingbot 的 Controller + 两腿执行，而不是 LEAN/Nautilus 的引擎集中账本。**
- LEAN 的“配对只是一个 Alpha”适合研究，不适合需要精确控制两腿成交、撤单、PnL 的 TradeBot。
- Nautilus 的集中 Cache/Portfolio 很强，但它的 Portfolio 是账户/venue 级；010 要的是策略级、每腿级 PnL，不能直接照搬。
- Hummingbot 的 Controller/Executor 分工最接近 PairArb 的“策略决定两腿，执行器管理订单生命周期”，但它的 executor 比 010 的 `LegLedger` 更重。

---

## 2. QuantConnect LEAN

### 2.1 代码位置

- 仓库：<https://github.com/QuantConnect/Lean>
- 配对 Alpha：`Algorithm.Framework/Alphas/BasePairsTradingAlphaModel.cs`
- Pearson 配对 Alpha：`Algorithm.Framework/Alphas/PearsonCorrelationPairsTradingAlphaModel.py`
- Framework 管线：`Algorithm/QCAlgorithm.Framework.cs`
- Alpha 接口：`Algorithm/Alphas/AlphaModel.cs`
- Portfolio / Risk / Execution 接口：
  - `Algorithm/Portfolio/PortfolioConstructionModel.cs`
  - `Algorithm.Framework/Risk/`
  - `Algorithm.Framework/Execution/`

### 2.2 架构

LEAN 的 Algorithm Framework 是四段式：

```text
Universe Selection
  -> AlphaModel (Insight)
  -> PortfolioConstructionModel (PortfolioTarget)
  -> RiskManagementModel
  -> ExecutionModel (orders)
```

`QCAlgorithm.Framework.cs` 负责把各段接起来。

配对模型本身只产生信号：

```text
BasePairsTradingAlphaModel
  PairData
    _asset1Price
    _asset2Price
    _ratio = asset1 / asset2
    _mean = EMA(500)
    _upperThreshold = mean * (1 + threshold)
    _lowerThreshold = mean * (1 - threshold)
    _state = FlatRatio / LongRatio / ShortRatio

  GetInsightGroup()
    ratio > upper  -> Short asset1 + Long asset2
    ratio < lower  -> Long asset1 + Short asset2
    两条 Insight 使用同一个 GroupId
```

它不创建订单，不知道成交、仓位、PnL、撤单或停策略。  
这些由 PortfolioConstruction / Risk / Execution 处理。

### 2.3 优点

- 配对信号和交易执行彻底分开，容易回测和替换。
- `Insight.Group` 让两条腿天然成组。
- 风控、仓位构建、执行可以独立替换。
- 同一个 Alpha 可以跑回测和实盘。

### 2.4 不适合 010 的地方

- 它没有“两腿各自的订单状态机、撤单拒绝、停止收敛”。
- `Portfolio` 是账户/组合级，不是策略级每腿 PnL。
- 策略无法直接控制“leg1 成交后立刻发 leg2 IOC”的细节。
- 对高频、低延迟、精确订单生命周期不够直接。

### 2.5 对 010 的启示

- 保留 `PairSpreadModel` / `QuotePolicy` 作为信号层。
- 不把 `PairArbStrategy` 降成只产 Insight 的 Alpha；010 必须拥有两腿账本和执行。
- 可以借鉴 `GroupId` 把两条腿绑定成一组。

---

## 3. NautilusTrader

### 3.1 代码/文档位置

- 仓库：<https://github.com/nautechsystems/nautilus_trader>
- 架构文档：<https://nautilustrader.io/docs/latest/concepts/architecture/>
- Strategy 文档：<https://nautilustrader.io/docs/latest/concepts/strategies/>
- Cache 文档：<https://nautilustrader.io/docs/latest/concepts/cache/>
- Portfolio 文档：<https://nautilustrader.io/docs/latest/concepts/portfolio/>

### 3.2 架构

Nautilus 是事件驱动内核：

```text
Trader
  ├─ DataEngine
  ├─ ExecutionEngine
  ├─ Cache
  ├─ Portfolio
  └─ Actors / Strategies
```

关键对象：

- `DataActor`：接收数据、订阅、定时器、状态。
- `Strategy`：继承 DataActor，增加 order management。
- `Cache`：存 instrument、account、order、position 等；策略只读。
- `Portfolio`：账户余额、净仓、保证金、已实现/未实现 PnL、exposure。
- `ExecutionEngine`：把订单命令路由到 venue，回报写回 Cache。
- `Portfolio` 从 account/order/position/quote/bar 事件更新。

订单生命周期：

```text
Strategy
  -> submit order command
  -> ExecutionEngine
  -> ExecutionClient / venue
  -> Accepted / Filled / Canceled / Rejected / Expired
  -> Cache 更新订单状态
  -> Strategy 收到事件
  -> Fill 同时更新 Position / Portfolio
```

### 3.3 优点

- 引擎拥有订单/仓位/PnL，策略不重复记账。
- 事件流清晰，回测和实盘同一套策略接口。
- Cache/Portfolio 可查询，策略不需要自己维护全局账本。
- 支持 actor/strategy 状态持久化（`save_state/load_state`）。

### 3.4 不适合 010 的地方

- 它的 Portfolio 是账户/组合级，不是“策略 A 的 leg A PnL / leg B PnL”这种细粒度。
- 策略对订单生命周期的控制比 010 的 `LegLedger` 更抽象；高频 IOC、撤单重试、两腿同步要额外封装。
- 如果直接照搬，010 的每腿 PnL 会被“账户级 Portfolio”吞掉。

### 3.5 对 010 的启示

- 借事件边界和“策略只读状态、执行引擎拥有订单”的思路。
- 不借账户级 Portfolio 作为策略 PnL 账本；010 要保留 `LegLedger.PnlBook`。
- 010 的 `ExecutionPort` 相当于 Nautilus 的 `ExecutionEngine` 边界，但更窄。

---

## 4. Hummingbot

### 4.1 代码位置

- 仓库：<https://github.com/hummingbot/hummingbot>
- 统计套利 Controller：`controllers/generic/stat_arb.py`
- Controller 基类：`hummingbot/strategy_v2/controllers/controller_base.py`
- Executor：`hummingbot/strategy_v2/executors/`
- 架构文档：<https://hummingbot.org/strategies/v2-strategies/>

### 4.2 架构

Hummingbot Strategy V2 是：

```text
Script / Controller
  -> Controller 读取 MarketDataProvider
  -> Controller 产生 ExecutorAction
  -> Executor 管理订单生命周期
  -> Connector 发单/撤单
```

`StatArb` Controller 的核心状态：

```text
StatArbConfig
  connector_pair_dominant
  connector_pair_hedge
  interval
  lookback_period
  entry_threshold
  take_profit
  tp_global
  sl_global
  quoter_spread
  quoter_cooldown
  quoter_refresh
  max_orders_placed_per_side
  max_orders_filled_per_side
  max_position_deviation
  pos_hedge_ratio
  leverage
  position_mode
```

`StatArb` 维护：

```text
processed_data
  dominant_price
  hedge_price
  spread
  z_score
  signal
  position_dominant
  position_hedge
  active_orders_dominant
  active_orders_hedge
  pair_pnl
```

`determine_executor_actions()` 做：

```text
1. 全局 TP/SL 检查
2. 根据 z-score 生成 long dominant / short hedge 或反向信号
3. 创建 dominant/hedge PositionExecutor
4. 平掉反向仓位
5. 保持仓位 / 刷新 executor
```

Controller 不直接发单。  
它只输出 `CreateExecutorAction` / `StopExecutorAction`，由 Executor 管理订单。

### 4.3 优点

- Controller/Executor 分工清楚：策略决定“做什么”，executor 负责“怎么挂、怎么撤、怎么结束”。
- dominant/hedge 两腿明确。
- 维护两腿 position、active orders、pair pnl，和 PairArb 很接近。
- 配置里已有最大挂单数、最大成交数、腿偏差、冷却、刷新、全局 TP/SL。

### 4.4 不适合 010 的地方

- Hummingbot 是 crypto connector 模型，订单/仓位/交易所语义和 CTP/ORS 不同。
- Executor 是通用组件，可能比 010 的 `LegLedger` 更重。
- 它依赖 `MarketDataProvider` 和 central positions；010 的 TradeBot 不需要 crypto 的连接器层。
- 它的 `pair_pnl` 是 Controller 层汇总，仍需要核对与每腿账本的关系。

### 4.5 对 010 的启示

- 010 的 `PairArbStrategy` 对应 Controller。
- 010 的 `LegLedger` 对应“每条腿的 executor + position + PnL”，但更贴近交易账本。
- 可以借 `dominant/hedge`、`max_position_deviation`、`quoter cooldown/refresh`、`tp_global/sl_global` 这些参数分类。
- 不要直接引入 Hummingbot 的整个 Executor 框架。

---

## 5. ArbitrageLab

### 5.1 代码位置

- 仓库：<https://github.com/hudson-and-thames/arbitragelab>
- 模块：
  - `arbitragelab/cointegration_approach/`
  - `arbitragelab/hedge_ratios/`
  - `arbitragelab/spread_selection/`
  - `arbitragelab/optimal_mean_reversion/`
  - `arbitragelab/trading/`
  - `arbitragelab/tearsheet/`

### 5.2 架构

ArbitrageLab 是研究/统计库，不是交易运行时：

```text
价格序列
  -> 协整检验 / 距离法 / 协整回归
  -> hedge ratio
  -> spread 构建
  -> spread selection / mean reversion
  -> trading signal / tearsheet
```

它提供：

- Engle-Granger / Johansen 等协整方法
- hedge ratio 估计
- spread 选择
- 均值回归模型
- 回测/tearsheet 辅助

它不负责：

- 订单状态
- 撤单
- 两腿执行
- 停止生命周期
- 实盘 PnL 账本

### 5.3 对 010 的启示

- 只把 ArbitrageLab 当作 `PairSpreadModel` / 研究层参考。
- 010 的第一版 PairArb 是固定 pair + spread EWMA；不需要引入协整库。
- 以后要做 pair 筛选、动态 hedge ratio，再把研究模型接到 `PairSpreadModel` 端口。

---

## 6. 横向对比

| 维度 | LEAN | Nautilus | Hummingbot | ArbitrageLab | 010 |
|---|---|---|---|---|---|
| 配对信号 | AlphaModel | Strategy | Controller | 研究模块 | `SpreadState` + `QuotePolicy`/`HedgePolicy` |
| 两腿表示 | Insight Group | 用户自定义 | dominant/hedge | spread/hedge ratio | Pair + Leg A/B |
| 订单生命周期 | ExecutionModel | ExecutionEngine | Executor | 无 | LegLedger.OrderBook |
| 仓位/PnL | Portfolio | Portfolio | Executor/Controller | 研究输出 | 每腿 LegLedger.PnlBook |
| 撤单状态 | 引擎处理 | 引擎处理 | Executor 处理 | 无 | OrderState |
| 停止/退出 | 引擎/Algorithm | 引擎/Strategy | Executor/Controller | 无 | Phase 收敛 |
| 状态持久化 | 引擎 | Cache/Portfolio + save_state | Executor 状态 | 无 | daily_init / snapshot |
| 适合 010 的借鉴 | 信号分组 | 事件边界 | Controller/Executor | 统计模型 | — |

---

## 7. 对 010 的建议

1. **保留 `PairArbStrategy` 聚合 + `LegLedger`。**  
   Hummingbot 的 Controller/Executor 分工支持这个方向；LEAN 的 Alpha 太薄，Nautilus 的 Portfolio 太账户级。

2. **把“决策”和“订单生命周期”分开，但不要引入新框架。**  
   `PairArbStrategy` 决定 dominant/hedge；`LegLedger.OrderBook` 管订单；`ExecutionCommandGateway` 发单。  
   这就是 Hummingbot Controller/Executor 的轻量版。注意 010 的边界仍是“策略一个状态边界”：策略内的 `QuotePolicy`/`HedgePolicy` 只产出决策，账本更新与发单都由 `PairArbStrategy` 在同一次回调里完成，不另设由外部持有的 `StrategyRuntime` 账本。

3. **继续保留每腿 PnL。**  
   Nautilus 的 Portfolio 是账户级，LEAN 的 Portfolio 是组合级；010 需要 leg A/B 的独立 PnL，不能合并成一个策略级数。

4. **借 Hummingbot 的参数分类。**  
   `max_position_deviation`、`pos_hedge_ratio`、`quoter_spread`、`quoter_cooldown`、`quoter_refresh`、`max_orders_placed_per_side`、`max_orders_filled_per_side` 可以作为 010 的 `PairArbConfig` 字段参考。

5. **不要引入 LEAN/Nautilus 的完整引擎。**  
   010 是 TradeBot 内部策略运行时，不是通用多资产平台。引入完整 Portfolio/ExecutionEngine 会把 ORS 边界和 TradeBot 策略账本再次混在一起。

## 8. 来源

```text
QuantConnect LEAN
  https://github.com/QuantConnect/Lean
  Algorithm.Framework/Alphas/BasePairsTradingAlphaModel.cs
  Algorithm.Framework/Alphas/PearsonCorrelationPairsTradingAlphaModel.py
  Algorithm/QCAlgorithm.Framework.cs
  https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/overview

NautilusTrader
  https://github.com/nautechsystems/nautilus_trader
  https://nautilustrader.io/docs/latest/concepts/architecture/
  https://nautilustrader.io/docs/latest/concepts/strategies/
  https://nautilustrader.io/docs/latest/concepts/cache/
  https://nautilustrader.io/docs/latest/concepts/portfolio/

Hummingbot
  https://github.com/hummingbot/hummingbot
  controllers/generic/stat_arb.py
  hummingbot/strategy_v2/controllers/controller_base.py
  hummingbot/strategy_v2/executors/
  https://hummingbot.org/strategies/v2-strategies/

ArbitrageLab
  https://github.com/hudson-and-thames/arbitragelab
  arbitragelab/hedge_ratios/
  arbitragelab/cointegration_approach/
  arbitragelab/spread_selection/
  arbitragelab/trading/
```

以上代码路径和文档读取日期：2026-12-05。  
外部项目会继续演进，本文只记录当前架构判断，不锁定 commit。
