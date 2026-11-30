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

## 进行中

- 190 `./deploy.sh build`：后台执行，日志 `/root/quantlink-new/deploy-build.log`。
- 构建通过后：install、data gate、SimVenue/ORS E2E。

## 阻塞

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

1. 等 190 build 结束；失败先修构建，不改运行面。
2. build 通过后 install；确认 `quantlink-data-*` timers 已 enable。
3. 在 CTP/DB 可用窗口跑 `quantlink-data gate --session day`。
4. 跑 SimVenue/ORS E2E；记录 release 和版本矩阵。
5. 最后更新 `STATUS.md` 和 handoff。

## 最后验证

```text
local: 9 个 current repo clean
local: versions/1.0.0.env 7 个 ref 匹配 HEAD
local: deploy.sh / gen_contract_cpp.sh bash -n OK
190:   /root/quantlink-new 7 个 repo clean，HEAD 匹配
190:   build 运行中
```

不要把凭据、完整日志、CSV 或原始 CTP 行写进本文件。
