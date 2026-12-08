# 当前状态

最后更新：2026-12-06

## 当前目标

190 unified deploy 已完成 build / install / data gate。TradeBot 设计已定稿（`009`/`010` + 骨架设计，2026-12-06 评审通过），下一步进入实现。

## 已完成

- `quantlink-new` 只保留当前系统；`quantlink-fin`、`quantlink-trading`、`146` 已移入 `quantlink-legacy`。
- `quantlink-trading` 的架构档案并入 `docs/trading-architecture/`。
- `quantlink-docs` 只保留 `设计/v1..v4`；调查文档已归入项目/legacy。
- `quantlink-docs/设计/v4/` 新增 TradeBot 设计族：`007` 设计依据、`008` PairArb 权威行为研究、`009` 策略架构、`010` PairArb Java 设计；`ref/003` 控制面调研、`ref/004` 外部架构调研。
- contract / ORS / SDK 三仓落地 UUIDv7 `eventId`：`OrsResponse.eventId`（`eb16d02`）、ORS `ensureEventId()` 仅空时生成（`a39d051`）、SDK 暴露 `validBids/validAsks` 与 `eventId`（`a36312b`）。
- TradeBot 设计评审（2026-12-07，基准 `tb_origin`）完成：7 项阻断。`daily_init` 交接、`2day`、开平语义、费率四项已定并落地；R1–R5 已按权威修订；第二轮评审又发现 R3 方向错误、R2/R4 夸大，并新增 11 处偏差，已修 R6–R16（四条对冲路径、IOC 不可撤、`NORMAL` 补敞口到 0、流控缺陷、收盘路径、`pnl` 口径、perYield 排除、启动敞口校验）。S1–S5 已补齐并经第三轮专审修正（R17–R27）：退避单位改为毫秒、退避按单记录标注为偏离、撤单拒绝补记加 `quantity` 与确定性 `eventId`、`rmsQtyCap` 只截 `FLAT` 且定义 `0` 哨兵、`Resume` 残量表、`dirty` 生命周期、"交易日"定义为交易所交易日、agent 三处解析器分别约束、runbook 改用 hash 判据。第四轮全面评审（逐节覆盖）又给 9 项阻断 + 40 项非阻断，B1–B9 与 22 项非阻断已修（契约同步、双侧均价、阈值单位、HEDGE 标记化、线程模型、RISK 归因、`.prev` 语义等）；剩余 D1–D7 见 revision plan。
- `eventId` 生成一次/重发复用的契约测试补齐：ORS `src/infra/EventId.{h,cpp}` + `tests/unit/EventIdTest.cpp`（`ctp_event_id`），contract `OrsContractTest` 增加重发重编码、空值、超长三例；190 通过（ORS 20/20、contract 9/9）。
- `quantlink-data` 纳入 `quantlink-deploy`：wheelhouse、venv、systemd units/timers、SQL migrations、`/opt/quantlink/data`。
- 190 release：`contract-1.0.0_simvenue-0.2.5_fasttrade-0.2.0_ors-v4_aeron-1.54.0_20261130T141145Z`。
- 190 install rc=0；Aeron / SimVenue active。
- 190 data product-master 成功：`product-master-20261201-night-220521`，133 products / 17437 instruments / 17962 contractfile rows。
- 190 data gate night 通过：`gate ok product-master-20261201-night-220521`。
- data timers 已 start；下次触发 2026-12-01 06:15 / 08:30 / 08:45 / 20:30 / 20:45。
- `quantlink-data` SQL migration 打包修复：`QUANTLINK_DATA_SQL_DIR`，wheel force reinstall。
- 146/3 codegraph 索引完成：12,274 files / 233,297 nodes / 500MB。
- 146/2 子目录索引完成：TradeBot 520 files / bld 4,822 / dalong 3,377。
- quantlink-fin codegraph 重建完成：775 files / 28,378 nodes / 47,003 edges / 69MB；SimpleHedgingStrategy 查询正常。
- backup/home/hft codegraph：tbadmin 140 files、tbadmin_agent 249、tbadmin-py 153、TBMonitor 158、py 11、tbdata_py 2；HftManager 查询正常。

## V4 范围

- `quantlink-fasttrade` 负责 Access + TradeBot。
- 当前实现只有 `access-sdk`（`AccessClient`/`AccessConfig`/`AccessListener`）；TradeBot 代码为 0。
- TradeBot 设计定稿：`009`（策略自持账本、路由、SPI）、`010`（PairArb 领域模型）、`fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md`（骨架，已按 009/010 重写）；2026-12-06 评审通过。
- 工作区入口 `AGENTS.md` 补齐：读序、硬规则、memory 契约，以及「所有测试在 190 执行」。
- 不恢复 `4c25b17` 删除的 Java `fasttrade-tradebot` MVP；FastTrade E2E 等 TradeBot 实现后再做。

## 阻塞

- TradeBot 实现前 2 个未验证项（`010` §14）：`tbadmin_agent` 是否接受含 `px1/px2/max_pnl/pnl` 的完整 header；ORS 是否真的不发 `FROZEN`/`MODIFY_*`。（`eventId` 两项已实现并有测试；`daily_init` 交易日归属已由 sidecar meta 解决）
- FastTrade E2E：TradeBot 未实现；release 只有 `access-sdk`。
- CTP VenueSession 4100/4110 实盘验证：等交易时段。
- 24h soak 最终 PASS：需要新的完整交易日窗口。
- SimShengli 平仓账本归属：等开盘后复测。
- 146 全量 root index：8GB 机器上 OOM；已索引 `146/3` 和 `146/2` 的 `TradeBot/bld/dalong`；`146/2` 的 `usr/opt/includeBak` 未索引。

## 各 repo 状态

| repo | 当前状态 | 当前文档 |
|---|---|---|
| `quantlink-venue-contract` | 1.0.0（含 UUIDv7 `eventId`） | `docs/plan.md`、`docs/contract-fields.md` |
| `quantlink-java-logging` | 1.0.0 | repo README |
| `quantlink-ors-sdk` | 4.0.0 | repo README |
| `quantlink-ors` | v4 | `docs/v3/` |
| `quantlink-simvenue` | 0.2.5 | `docs/independence-plan.md` |
| `quantlink-fasttrade` | 0.2.0 | `docs/v3/`、`docs/v4/`（TradeBot 设计） |
| `quantlink-data` | 0.1.0 | `docs/status.md` |
| `quantlink-deploy` | data integrated | `docs/version-matrix.md` |
| `quantlink-docs` | v4 current | `设计/v4/` |

## 下一步

1. 按 `设计/v4/plans/2026-12-07-tradebot-revision.md` 执行 P1–P6（SDK/ORS 平台能力）；R 系列与 S 系列已完成（2026-12-08）。
2. 在 190/agent 环境验证 `daily_init` 两个解析器的兼容性（S5）。
3. 实现前闭环 `010` §14 剩余 2 个未验证项（`tbadmin_agent` header、`FROZEN`/`MODIFY_*`）。
4. 按骨架设计 §16 顺序实现 TradeBot（`ExecutionCommandGateway` → `Strategy` SPI → PairArb 账本 → 多策略隔离）。
5. FastTrade E2E 在 TradeBot 实现后再做。
6. 如需要，再按子目录索引 `146/2/usr`、`opt`、`includeBak`；主代码已覆盖。
7. CTP VenueSession / 24h soak / SimShengli 等窗口；更新版本矩阵和 handoff。

## 最后验证

```text
local: 9 个 current repo clean
local: versions/1.0.0.env 7 个 ref 匹配 HEAD
local: deploy.sh / gen_contract_cpp.sh bash -n OK
local: fasttrade 只有 access-sdk（3 个 main 类），无 TradeBot 代码
local: contract OrsResponse.eventId UUIDv7（eb16d02）
local: ors ensureEventId() 仅空时生成（a39d051）
local: sdk 暴露 validBids/validAsks + eventId（a36312b）
190:   build OK
190:   install rc=0
190:   quantlink-aeron active
190:   quantlink-simvenue@ors-simnow active
190:   data gate night OK
190:   data timers active
190:   ORS ctest 20/20 通过（含 ctp_event_id）
190:   venue-contract gradle test 9/9 通过
146/3: codegraph status 12,274 files
146/2/TradeBot: 520 files
146/2/bld: 4,822 files
146/2/dalong: 3,377 files
```

不要把凭据、完整日志、CSV 或原始 CTP 行写进本文件。
