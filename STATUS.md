# 当前状态

最后更新：2026-11-30

## 当前目标

190 unified deploy 已完成 build / install / data gate；剩余 FastTrade E2E 等 TradeBot 设计。

## 已完成

- `quantlink-new` 只保留当前系统；`quantlink-fin`、`quantlink-trading`、`146` 已移入 `quantlink-legacy`。
- `quantlink-trading` 的架构档案并入 `docs/trading-architecture/`。
- `quantlink-docs` 只保留 `设计/v1..v4`；调查文档已归入项目/legacy。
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
- 当前实现只有 `access-sdk`；TradeBot 尚未设计/实现。
- 不恢复 `4c25b17` 删除的 Java `fasttrade-tradebot` MVP；FastTrade E2E 等 TradeBot 设计后再做。

## 阻塞

- FastTrade E2E：TradeBot 尚未设计/实现；release 只有 `access-sdk`。
- CTP VenueSession 4100/4110 实盘验证：等交易时段。
- 24h soak 最终 PASS：需要新的完整交易日窗口。
- SimShengli 平仓账本归属：等开盘后复测。
- 146 全量 root index：8GB 机器上 OOM；已索引 `146/3` 和 `146/2` 的 `TradeBot/bld/dalong`；`146/2` 的 `usr/opt/includeBak` 未索引。

## 各 repo 状态

| repo | 当前状态 | 当前文档 |
|---|---|---|
| `quantlink-venue-contract` | 1.0.0 | `docs/plan.md` |
| `quantlink-java-logging` | 1.0.0 | repo README |
| `quantlink-ors-sdk` | 4.0.0 | repo README |
| `quantlink-ors` | v4 | `docs/v3/` |
| `quantlink-simvenue` | 0.2.5 | `docs/independence-plan.md` |
| `quantlink-fasttrade` | 0.2.0 | `docs/v3/` |
| `quantlink-data` | 0.1.0 | `docs/status.md` |
| `quantlink-deploy` | data integrated | `docs/version-matrix.md` |
| `quantlink-docs` | v4 current | `设计/v4/` |

## 下一步

1. FastTrade TradeBot 设计/实现后再做 E2E。
2. 如需要，再按子目录索引 `146/2/usr`、`opt`、`includeBak`；主代码已覆盖。
3. CTP VenueSession / 24h soak / SimShengli 等窗口。
4. 更新版本矩阵和 handoff。

## 最后验证

```text
local: 9 个 current repo clean
local: versions/1.0.0.env 7 个 ref 匹配 HEAD
local: deploy.sh / gen_contract_cpp.sh bash -n OK
190:   build OK
190:   install rc=0
190:   quantlink-aeron active
190:   quantlink-simvenue@ors-simnow active
190:   data gate night OK
190:   data timers active
146/3: codegraph status 12,274 files
146/2/TradeBot: 520 files
146/2/bld: 4,822 files
146/2/dalong: 3,377 files
```

不要把凭据、完整日志、CSV 或原始 CTP 行写进本文件。
