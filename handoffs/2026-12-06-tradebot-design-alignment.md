# 2026-12-06 TradeBot 设计对齐

## 任务

通读 v4 TradeBot 设计（`007`–`010`、`ref/003`、`ref/004`），修正设计漂移：账本归属、成交幂等键、`strategyId` 归属、命名不一致，并同步 STATUS/DECISIONS/INDEX/handoff。

## 分支 / 提交

```text
quantlink-docs: main
quantlink-fasttrade: main
```

## 文档

```text
Spec:
  设计/v4/009-tradebot-strategy-architecture.md
  设计/v4/010-pairarb-strategy-java-design.md
Plan:
  quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md
设计:
  设计/v4/007-tradebot-design-basis.md
  设计/v4/002-contract-v4.md
  设计/v4/ref/004-pairarb-industry-architecture-research.md
```

## 写作用域

```text
quantlink-docs/
  设计/v4/001-v4-architecture.md
  设计/v4/002-contract-v4.md
  设计/v4/003-ors-v4.md
  设计/v4/004-ors-sdk.md
  设计/v4/007-tradebot-design-basis.md
  设计/权威/ref/005-pairwise-arb-research.md
  设计/v4/010-pairarb-strategy-java-design.md
  设计/v4/ref/003-tradebot-visualization-control-plane.md
  设计/v4/ref/004-pairarb-industry-architecture-research.md
  设计/v4/README.md
  STATUS.md
  INDEX.md
  DECISIONS.md
  handoffs/2026-12-06-tradebot-design-alignment.md
quantlink-fasttrade/
  docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md   # 整体重写
```

## 已完成

- `009`/`010`/骨架设计于 2026-12-06 定稿（评审通过），DECISIONS 新增「TradeBot 设计定稿」。
- 工作区入口 `AGENTS.md` 补齐（读序、硬规则、memory 契约），并把「所有测试在 190 执行」写成硬规则第 8 条 + 独立章节（含 CTP/Java 路径与 ORS、venue-contract 的复跑命令）。
- `eventId` 契约测试补齐：ORS `src/infra/EventId.{h,cpp}` + `tests/unit/EventIdTest.cpp`（`ctp_event_id`），contract `OrsContractTest` 三例；190 上 ORS 20/20、contract 9/9 通过；变异验证确认测试能捕获「重发生成」。
- 骨架设计按 009/010 重写：删除 `StrategyRuntime` 持有账本与 `StrategyDecision`；策略自持订单/成交/仓位/PnL；`TradeBotApp` 只做组合根与事件循环；新增状态所有权表、§0 修正说明。
- 成交幂等键由事件序号改为 `eventId`（UUIDv7，ORS 生成、重发复用）。
- 下单时限字段 `TimeInForce` → `OrderDuration`；用途枚举 `QUOTE_LEG1/HEDGE_LEG2` → `QUOTE_LEG_A/HEDGE_LEG_B`，补 `FLAT`。
- `StateSnapshotStore`（同步、不可丢）与 `FactOutbox`（异步、可丢）拆成两条通道，明确不可互相替代。
- 骨架 §1 改为描述真实代码现状（只有 `access-sdk` 三个类，TradeBot 无代码），不再引用已删除的 `TradeBotMain`/`OrderManager`。
- 骨架删除对已删除文档 `009-tradebot-strategy-runtime-design.md` 的引用。
- `007` §3.3 由“已知契约冲突”改为“已决”；§5/§6/§8.1 同步（`StateSnapshotStore` 交接、`clientOrderId -> strategyId` 路由、`strategyId` 归属）。
- `002-contract-v4.md` §12/§13 改为已决：`strategyId` 是 `OrsRequest` 字段，request-only，`OrsResponse` 不回填。
- `010` §6.1 去掉 `CROSS/MATCH` 旧术语，明确 leg A 只有 `QUOTE_LEG_A`/`FLAT`。
- `ref/004` 全文 `LegBook` → `LegLedger`；`ExecutionPort` → `ExecutionCommandGateway`；对比表 `PairSpreadModel` → `SpreadState + QuotePolicy/HedgePolicy`。
- `001` §2/§3/§6.3/§7 不再写「TradeBot 保持 tb_origin 不变」，改为「对外边界不变 + 内部模型由 009/010 重设计」；L3 分层图替换 `StrategyRuntime`。
- `003`/`004` 的 `OrderIDStrategyMap` 统一为 `clientOrderId -> strategyId` 路由。
- `008`（现 `权威/ref/005`）§9.2/§9.3/§10 的研究草案对齐 010：删除 `StrategyDecision`/`StrategyRuntime`/`PairState`/`OrderRepository`/`ExposureCalculator`/`PnlCalculator`，`PairwiseStrategy` → `PairArbStrategy`，接口改为 `void` 回调。
- `ref/003` 的三个平面与控制链路图替换 `StrategyRuntime`/`OrderManager`/`PositionBook` 为 `Strategy`/`OrderRouter`。
- DECISIONS 新增 3 条（策略自持账本、`eventId` 幂等、`strategyId` 归属）。

## 测试证据

```text
命令: grep -rn "StrategyRuntime|StrategyDecision|LegBook|OrderIDStrategyMap" 设计/v4/*.md quantlink-fasttrade/docs/v4
结果: 当前设计文档仅剩 3 处有意保留的对照说明（骨架设计 §0 的“上一版”表、010 §6.1 的“不保留 CROSS/MATCH”、ref/004 的“不另设 StrategyRuntime”）；
      历史目录（设计/v1..v3、venue-contract/superpowers、.archify）未改

命令: git status --short（两个 repo）
结果: 仅本 session 修改的文件

命令（190, root@101.43.54.190）:
  cmake -S . -B build -DCTP_HOME=... -DSPDLOG_INCLUDE_DIR=... -DCONTRACT_GENERATED_DIR=...
  cmake --build build -j && ctest --test-dir build --output-on-failure
结果: ORS 20/20 通过（新增 ctp_event_id）

命令（190）:
  ./gradlew test
结果: venue-contract 9/9 通过（新增 eventIdIsStableAcrossResend / emptyEventIdStaysEmpty / eventIdLongerThanWireFieldIsRejected）

变异验证: 把 ensureEventIdString 的“非空则保留”改成恒生成 -> ctp_event_id 失败（event id was regenerated on the second call）
```

## 未决问题

- `010` §14 三个实现前验证项未闭环：`tbadmin_agent` header、`daily_init` 交易日归属、`FROZEN`/`MODIFY_*` 是否真不发。
- `ref/003` 的控制面/读模型与 `StateSnapshotStore` 的 DB 归属（谁写 `tbhft_strategy.posdetail`）尚未在部署层面对齐。
- 真正的中断重发/重连补发路径尚不存在；现有测试锁的是“同一 `ResponseMsg` 不会被重新生成”，新增补发路径时必须复用原 `eventId`。

## 下一步

1. 评审 `009`/`010`/骨架设计，重点账本归属、`eventId` 幂等、`daily_init` 交接。
2. 闭环 `010` §14 三个验证项。
3. 评审通过后按骨架设计实现：`ExecutionCommandGateway` → `Strategy` SPI → PairArb 账本 → 多策略隔离。
4. ~~补 `eventId` 重发的契约测试~~ 已完成（190 通过）。

## 阻塞

- 原因：设计评审未完成。
- 解除条件：`009`/`010`/骨架设计批准。
- 需要谁：设计负责人 + ORS/TradeBot 实现方。
