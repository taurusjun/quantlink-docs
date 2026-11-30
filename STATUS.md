# 当前状态

最后更新：2026-11-30

## 当前目标

完成 190 窗口的 unified deploy 验证：

```text
deploy build
-> install
-> data gate
-> SimVenue / ORS E2E
```

## 已完成

- `quantlink-new` 只保留当前系统；`quantlink-fin`、`quantlink-trading`、`146` 已移入 `quantlink-legacy`。
- `quantlink-trading` 的架构档案并入 `docs/trading-architecture/`。
- `quantlink-docs` 只保留 `设计/v1..v4`；调查文档已归入项目/legacy。
- `quantlink-data` 纳入 `quantlink-deploy`：wheelhouse、venv、systemd units/timers、`/opt/quantlink/data`。
- 190 构建目录 `/root/quantlink-new` 已同步，所有 repo HEAD 与 `versions/1.0.0.env` 一致。
- 190 build 通过：`contract-1.0.0_simvenue-0.2.5_fasttrade-0.2.0_ors-v4_aeron-1.54.0_20261130T131937Z`。
- 190 install 通过（rc=0）；`/opt/quantlink/current` 已指向新 release；Aeron/SimVenue active。
- data venv/CLI 安装成功；5 个 data timers 已 enable。

## V4 范围

- `quantlink-fasttrade` 负责 Access + TradeBot。
- 当前实现只有 `access-sdk`；TradeBot 尚未设计/实现。
- 不恢复 `4c25b17` 删除的 Java `fasttrade-tradebot` MVP；FastTrade E2E 等 TradeBot 设计后再做。

## 进行中

- 146 codegraph 索引：后台运行，日志 `codegraph-146.log`。
- data live gate：等待真实配置和 controls。

## 阻塞

- data gate：`/etc/quantlink/data/product-master.ini` 仍是模板，缺 `product-master.env`，`controls/instruments.txt` 为空；需要真实 CTP/DB 配置和 controls 清单。
- 190 还留有上次 live 测试配置 `/tmp/quantlink-data-live.ini`（SimNow，临时路径）；可据此生成生产配置，但需要确认 CTP/DB 和 controls。
- data timers 已 enable 但 inactive；配置未就绪前不要 start。
- FastTrade E2E：TradeBot 尚未设计/实现；release 只有 `access-sdk`；等设计后再做。
- CTP VenueSession 4100/4110 实盘验证：等交易时段。
- 24h soak 最终 PASS：需要新的完整交易日窗口。
- SimShengli 平仓账本归属：等开盘后复测。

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

1. 提供真实 `product-master.ini`、`product-master.env` 和 `controls/instruments.txt`。
2. 配置就绪后 start data timers，跑 `quantlink-data gate --session day`。
3. 补 FastTrade TradeBot 的 release 打包和 `verify-release.sh`，再跑 SimVenue/FastTrade E2E。
4. 等 146 codegraph 索引完成，记录状态。
5. 更新 `STATUS.md`、handoff 和版本矩阵。

## 最后验证

```text
local: 9 个 current repo clean
local: versions/1.0.0.env 7 个 ref 匹配 HEAD
local: deploy.sh / gen_contract_cpp.sh bash -n OK
190:   build OK，release 20261130T131937Z
190:   install rc=0，current 指向新 release
190:   quantlink-aeron active
190:   quantlink-simvenue@ors-simnow active
190:   quantlink-data CLI rc=0
190:   data timers enabled，但 inactive
190:   release 无 fasttrade/bin/fasttrade-tradebot
```

不要把凭据、完整日志、CSV 或原始 CTP 行写进本文件。
