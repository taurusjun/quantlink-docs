# v4 设计

- 状态：DRAFT（2026-12-06）
- TradeBot 设计族：`009`/`010` 定稿（2026-12-06），2026-12-07 独立评审发现 7 项阻断，按 `plans/2026-12-07-tradebot-revision.md` 修订中；`007` 依据、`ref/003`/`004` 调研不改设计结论；`权威/ref/002`（原 008）研究已归档
- 当前架构：`001-v4-architecture.md`
- Contract v4 方案：`002-contract-v4.md`
- ORS v4 实施方案：`003-ors-v4.md`
- Java ORS SDK：`004-ors-sdk.md`
- ORS 代码整理：`005-ors-code-cleanup.md`
- 数据任务：`006-script-tasks.md`
- TradeBot 设计依据：`007-tradebot-design-basis.md`
- 权威代码分析：见独立目录 `设计/权威/`（入口 `README.md`），编号即阅读顺序：`001` ORS 基线、`002` 业务表映射、`003` 方法覆盖、`004` 差距清单；`005` 行为研究已归档（非依据）
- TradeBot 策略架构：`009-tradebot-strategy-architecture.md`
- PairArbStrategy Java 设计：`010-pairarb-strategy-java-design.md`
- ORS 实施计划：`plans/2026-11-26-ors-implementation.md`
- TradeBot 修订计划：`plans/2026-12-07-tradebot-revision.md`
- TradeBot 实施计划：`plans/2026-12-08-tradebot-implementation.md`
- 190 E2E 部署计划：`plans/2026-12-08-190-e2e-deployment.md`
- TradeBot 外部数据对接：`plans/2026-12-08-tradebot-external-data.md`
- ORS 手工撤单工具：`plans/2026-12-08-ors-cancel-live-tool.md`
- ORS 崩溃可观测性：`plans/2026-12-08-ors-crash-observability.md`
- 公司 RMS 与我们的差异：`plans/2026-12-08-company-rms-vs-ours.md`
- TradeBot 可视化/控制面调研：`ref/003-tradebot-visualization-control-plane.md`
- PairArb / 配对交易外部代码架构调研：`ref/004-pairarb-industry-architecture-research.md`
- Deploy 当前设计：`deploy/version-matrix.md`
- 日志当前设计：`logging/`
- SimVenue 当前设计：`simvenue/`
- 合同当前设计：`venue-contract/`
- 历史：`../v3/` 保留，不再作为实现基线

```text
TradeBot + 多策略
  -> ORS SDK（L1）
  -> Aeron
  -> ORS（公司 ORS 核心）
  -> CTP
```

核心边界：

```text
ORS 持有订单状态、RMS、账户/持仓和撤单语义
SDK 只做 Aeron、消息关联和 orderID
L2 取消
TradeBot 只保留策略级订单/成交/仓位/PnL/风险，不读取 CTP 账户/持仓
TradeBot 的 ACCOUNT 只是执行标签，不是 CTP 账户
LocalAgent 数据获取另行设计
```
