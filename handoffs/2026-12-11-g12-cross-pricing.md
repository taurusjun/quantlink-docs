# 2026-12-11 G12 主动价交叉定价

## 任务

权威在主动价路径上有一条「价格为 0 时重新定价」的分支，并在同一个 `level == 0` 块里按 10 个模型键决定交叉价或让一 tick。我们没有实现分支、把 `CROSS` 静默忽略，且 0 价照原样发 FAK。本轮决定两件事：分支继续不实现、改为出现即拒绝启动；0 价重取按权威实现。

前两轮评审已定三项：覆盖清单对齐权威（先补 `003` §2.1 与 `001` §6）；0 价重取对齐权威并记录；错误信息不带文件行号。

## 分支 / 提交

```text
quantlink-fasttrade  dev @ 9ae7db7（ModelParams、HedgeIntent、HedgePlanner、OrderBook、PairArbStrategy；清单与脚本；spec）
quantlink-docs       dev @ 本文件（001 §6、003 §2.1、004、STATUS、INDEX）
```

## 写作用域

- `quantlink-fasttrade/tradebot/src/{main,test}/java/.../{app,hedge,leg,pairarb}`
- `quantlink-fasttrade/tradebot/src/test/resources/authority-pair-model-keys.txt`
- `quantlink-fasttrade/tools/extract-authority-keys.sh`
- `quantlink-fasttrade/docs/superpowers/specs/2026-12-11-g12-cross-pricing-design.md`
- `quantlink-docs/设计/权威/{001,003,004}`、`STATUS.md`、`INDEX.md`

## 已完成

### 1. 权威基线

`003` §2.1 参与决策的键 22 → 31，补 `CLOSE_CROSS`、`MAX_CROSS`、`MAX_LONG_CROSS`、`MAX_SHORT_CROSS`、`CROSS_TICKS`、`CROSS_TARGET`、`IMPROVE`、`CLOSE_IMPROVE`、`CLOSE_PNL`；`001` §6 的 CROSS 行补齐同族 10 个键、解析点与键序副作用（`MAX_CROSS` 覆盖两个 `MAX_*_CROSS`，`CROSS` 在 `CLOSE_CROSS` 未解析时覆盖它）。`002` 不需要改。

### 2. 配置门禁

`CROSS` 不再登记为 inert：它和其余 9 个交叉/改进定价键一样落到 `enablesUnsupportedBehaviour` 的 `default: true`，模型出现即 `IllegalArgumentException`，信息含 `key=value`。不与权威默认值比较——`CLOSE_PNL 1` 是 no-op、`MAX_CROSS` 与 `CROSS` 有键序覆盖，等于默认值不能保证无行为差。

覆盖清单从 30 项改为 41 项，以 `003` §2.1 ∪ §2.2 ∪ §2.3 为准；`USE_PERCENT`、`USE_AHEAD_PERCENT` 是派生标志不计入。`tools/extract-authority-keys.sh` 从「生成」改成「校验」：只检查它能看见的键，不写文件，头注释写明三个盲区（不扫 `ExecutionStrategy.cpp`、抓不到点访问、抓不到只经派生标志生效的键）。

### 3. 0 价重取

权威取价函数的第一句是 `ordType = STANDARD; price = 该侧最优价`，会覆盖调用方传的 `CROSS`，所以重取后的单从 CROSS→FAK 变成 STANDARD→DAY。三处价格点都按此实现：

| 价格点 | 重取用哪条腿 | 守卫 |
|---|---|---|
| `HedgePlanner.intent()`（正常对冲） | 腿 B | 腿 B 同价同向未终结单 |
| `PairArbStrategy.exitHedge()` | 腿 B | 腿 B |
| `PairArbStrategy.exitFlatten()` | 腿 A | 腿 A |

`HedgeIntent` 增加 `repriced`；`OrderBook.hasOpenAtPrice` 按方向与价位查未终结单（权威的价位表不区分订单用途）；`fasttrade.hedge.decision` 与退出事件记录 `repriced` 与最终价。对冲重试计数在重复价守卫之前推进，对齐权威先 `++repeat` 再判重复价。

不对齐的两档已记录：`price < 0` 两侧都照发（权威只判 `== 0`）；盘口无效两侧都不发（我们提前返回，权威在 `ExtraStrategy.cpp:154-158` 因价仍为 0 返回 false）。

### 4. 文档

`004`：G12 改写为「分支未实现 + 配置即拒绝」，补 pair 入口与分支行号；0 价重取实现后删除 G13（`004` 口径只收仍然存在的行为差）。D15 补 `CROSS` 与 9 个键、更新门禁表与行号。`§3` 重整为「已定论 / 仍需实测」两组：0 价重取的触发频率与挂单后果留第 11 项待实测；与价格相关的 RMS 规则订阅与阈值已从 190 配置核实，移入已定论。

## 测试证据

```text
190 fasttrade :tradebot:test                     192 tests / 0 failures
190 fasttrade-tradebot --check（现网 model.pair 19 键）  rc=0，strategy_count=1 symbols=2
190 含 CROSS 5 的模型 --check                     rc=1，信息 model file asks for behaviour this build does not implement: [CROSS=5]
local tools/extract-authority-keys.sh            校验通过：28 可见 / 41 已核定
```

新增测试：`ModelParamsTest` 的 12 组键值全部拒绝；`HedgePlannerTest` 的 0 价卖侧重取到 ask 与普通对冲仍为 FAK；`PairArbStrategyTest` 的 0 价对冲重取为 DAY 且同价不重复、退出对冲重取、退出平仓重取；`LegLedgerTest` 的按价位查询。既有 `FAK` 断言保持不变。

190 配置核对：`/etc/quantlink/fasttrade/model.pair` 19 键不含任何一个交叉/改进定价键；`/var/lib/quantlink/data/config/rms/strategy.china.rms.xml` 未启用 `X_PERCENT_AWAY_FROM_LTP_CHECK` 与 `NEGATIVE_PRICE_OR_QUANTITY_CHECK`，启用 `CANCEL_CONFIRMS_COUNT_CHECK`（上限 1000），所以重取后的 DAY 单会进入撤单确认计数，价 0 不会被价格规则拒绝。

## 未决问题

- **0 价重取从未在实盘触发**：条件是 `bidB == repeat × SLOP × tick` 的精确数值巧合，ag 不可达，低价或大 tick 合约可达。重取后的 DAY 单会占用 `Hedge()` 的 `< 2` 在途预算，且不参与 CROSS/MATCH 撤单循环，上线前应在隔离环境构造一次（`004` §3 第 11 项）。
- **`002` 的引用不可核**：它用 `Pair.cpp` / `Pair.h` 这一不存在的文件名，行号也相对当前 tbsrc 副本有偏移。本轮只校正了 G12 直接相关的引用（`ExecutionStrategy.cpp` 与 `PairwiseArbStrategy.cpp` 的对冲、平仓、waiting-stop 调用点与键读取点），`002` 需要专项复核。
- 模型里写了 `CROSS` 的环境会从「启动成功、忽略」变成「启动失败」。190 现网不受影响；其他环境上线前要 grep 一遍 model 文件。

## 下一步

1. 在低价/大 tick 合约上构造 0 价重取，统计 `repriced` 次数与 DAY 单存续时间，回填 `004` §3 第 11 项。
2. `002` 的文件名与行号专项复核。
3. 账户遗留仓与回报链路两项仍按 `handoffs/2026-12-10-two-sessions-and-response-path.md` 推进。

## 阻塞

- 无环境阻塞；0 价重取的实测需要一个能停住盘口的隔离合约或模拟环境。
