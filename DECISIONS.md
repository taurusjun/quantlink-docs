# 跨 repo 决策记录

追加式；已批准决策不覆盖，变更写新条目并标 `supersedes`。

格式：

```text
## YYYY-MM-DD — 标题
状态：accepted / superseded by ...
背景：
决定：
替代方案：
影响：
链接：
```

---

## 2026-11-09 — 不兼容、不迁移

状态：accepted

背景：`quantlink-new` 是在旧系统和公司原始资料基础上重新设计，不是旧部署的迁移。

决定：新代码只按新设计实现；不添加旧字段、旧配置、旧格式、旧路径的兼容分支；旧数据不迁移，直接按新结构重建。

替代方案：双写、旧 schema shim、legacy adapter。全部拒绝。

影响：旧系统移入 `quantlink-legacy`，只读参考；需要旧行为时按新设计重写并写 ADR。

链接：`../AGENTS.md`、`quantlink-legacy/README.md`

---

## 2026-11-09 — 管理面不计算派生数据

状态：accepted

背景：控制面曾出现请求时计算 PnL/指标/持仓的倾向。

决定：PnL、指标、账户权益、持仓、Greeks、对账、风险利用率和组合聚合必须来自 runtime/ORS/adapter 或调度数据任务；管理面只配置、授权、生命周期、读取已计算结果、转发 WS、存查历史。

替代方案：控制面请求时计算。拒绝。

影响：热路径无 HTTP/JDBC；控制面宕机不影响交易。

链接：`quantlink-legacy/quantlink-fin/AGENTS.md`、`quantlink-fasttrade/docs/v3/`

---

## 2026-11-09 — 1 strategy = 1 runner，1 account = 1 ORS

状态：accepted

背景：旧系统一策略一进程，但账户/柜台/runner 归属容易混。

决定：一个策略对应一个 runner；一个账户对应一个 RuntimeAgent 和一个 ORS；策略必须与 ORS 同主机。

替代方案：多策略共享 runner、账户复用。拒绝。

影响：部署、账本、PnL、收盘归属都按 strategy/account/instrument 隔离。

链接：`quantlink-fasttrade/docs/v3/001-layer-boundaries.md`

---

## 2026-11-14 — V3 事件驱动运行时

状态：accepted

背景：轮询和 HTTP 回退破坏热路径时延与确定性。

决定：Aeron poll 限制在 I/O 层；策略层使用单线程 `StrategyEventLoop` 回调；决策链路无 5 秒轮询；Ports 契约和投递语义固定。

替代方案：继续轮询/HTTP 回退。拒绝。

影响：runtime/runner 改造分 M0a、M0b、M2、M3 推进；M0b/M2/M3 需重新 review。

链接：`quantlink-legacy/quantlink-fin/docs/architecture/v3-event-driven-runtime.md`、`quantlink-legacy/quantlink-fin/docs/reviews/2026-11-14-v3-architecture-review-r3.md`

---

## 2026-11-30 — 工作区只保留当前系统

状态：accepted

背景：`quantlink-new` 混有 fin、旧 trading、146 和历史调查，导致 agent 和构建边界不清。

决定：`quantlink-new` 只保留当前系统、构建输入和 `quantlink-deploy`；fin/trading/146 移入 `/Volumes/DevDisk/git/quantlink-legacy`，只读。

替代方案：保留兼容软链、继续混放。拒绝。

影响：`quantlink-deploy` 只从当前 repo 构建；旧路径失效是预期。

链接：`LEGACY.md`、`quantlink-legacy/README.md`

---

## 2026-11-30 — 调查文档归项目/legacy，设计只留 v1..v4

状态：accepted

背景：`quantlink-docs` 同时存调查副本和设计副本，和项目真源漂移。

决定：`quantlink-docs` 只保留 `设计/v1..v4`；146/fin/fasttrade/trading-architecture 调查归入各自项目或 legacy；`设计/当前` 并入 `设计/v4`。

替代方案：保留中央调查副本。拒绝。

影响：`quantlink-docs` 是设计索引，不再做调查仓库。

链接：`README.md`、`LEGACY.md`

---

## 2026-11-30 — quantlink-data 纳入统一部署

状态：accepted

背景：data 有独立 systemd units 和 `/opt/quantlink-data` 路径，和统一 deploy 分离。

决定：`quantlink-deploy` 构建 data wheelhouse，目标机创建 venv，统一安装到 `/opt/quantlink/data`、`/etc/quantlink/data`、`/var/lib/quantlink/data`、`/var/log/quantlink/data`；systemd timers 由 deploy enable。

替代方案：保留独立手工安装。拒绝。

影响：`versions/1.0.0.env` 增加 `DATA_*` 和 `TARGET_PYTHON`；190 build/install 需验证。

链接：`quantlink-deploy/README.md`、`quantlink-deploy/docs/version-matrix.md`、`quantlink-data/deploy/README.md`

---

## 2026-11-30 — 记忆层用仓库原生文件

状态：accepted

背景：新 session 接不上进度，设计和代码检索分散；不引入外部记忆服务。

决定：用 `AGENTS.md` 读序 + `quantlink-docs/STATUS.md` + `INDEX.md` + `DECISIONS.md` + `handoffs/`；codegraph 负责代码结构，`rg` 只做精确确认。

替代方案：ai-memory、Basic Memory、向量库。暂不采用。

影响：session 结束必须更新 STATUS 和 handoff；新增文档登记 INDEX。

链接：`../AGENTS.md`、`STATUS.md`、`INDEX.md`

---

## 2026-11-30 — trading 架构档案随 trading 归档

状态：accepted

背景：`quantlink-trading-architecture` 是旧 trading 的架构调查，原先独立存放。

决定：并入 `quantlink-legacy/quantlink-trading/docs/trading-architecture/`，随旧仓库保留；`.codegraph` 保留用于历史查询。

替代方案：继续作为独立目录。拒绝。

影响：旧 trading 仓库增加 docs 提交；当前系统不依赖。

链接：`LEGACY.md`

---

## 2026-11-30 — FastTrade TradeBot 尚待设计

状态：accepted

背景：`fasttrade-tradebot` 是 2026-11-24 删除的 Java 单策略 MVP（`4c25b17`）。`quantlink-fasttrade` 的边界是 **Access + TradeBot**；当前实现只有 `access-sdk`，TradeBot 还没有设计/实现。

决定：保留 `quantlink-fasttrade` 的 Access + TradeBot 边界；不恢复已删除的 Java MVP 作为最终实现；TradeBot 重新设计后再做实现和 E2E。

替代方案：从 git 历史恢复 MVP，或直接复用 `tb_origin` TradeBot 作为最终实现。V4 不采用。

影响：FastTrade E2E 阻塞在 TradeBot 设计，不是部署打包；release 暂时只有 `access-sdk`。

链接：`4c25b17`、`设计/v4/001-v4-architecture.md`、`设计/v4/004-ors-sdk.md`

---

## 2026-11-30 — data live contractfile 使用可写路径

状态：accepted

背景：`product-master` 以 `quantlink` 用户运行，`/home/hft/tbdata` 和旧 trading 的 contractfile 目标对 `quantlink` 不可写；发布到旧路径会 `PermissionError`，且 current 已切换后无法回滚。

决定：新 data 的 live contractfile 改为 `/var/lib/quantlink/data/contractfile`；旧 `/home/hft/tbdata/contractfile` 保留给旧 trading，不混用。SimNow data 使用 `tcp://182.254.243.31:30001`，`40001` 返回的 trading day 过期。

替代方案：给旧路径加 ACL/改 owner。暂不采用，避免影响旧系统。

影响：新 ORS/TradeBot 消费方必须读取新路径；下次 deploy 不再覆盖已有生产配置。

链接：`quantlink-data/config/product-master.ini.example`、`quantlink-data/deploy/README.md`
