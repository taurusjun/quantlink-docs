# 文档地图

最后更新：2026-12-11

## 入口

| 文档 | 用途 |
|---|---|
| [`../AGENTS.md`](../AGENTS.md) | 工作区唯一入口：读序、硬规则、memory |
| [`STATUS.md`](STATUS.md) | 跨 repo 当前状态、阻塞、下一步 |
| [`DECISIONS.md`](DECISIONS.md) | 跨 repo 决策与原因 |
| [`LEGACY.md`](LEGACY.md) | legacy 路径映射 |
| [`handoffs/TEMPLATE.md`](handoffs/TEMPLATE.md) | session 交接模板 |
| [`handoffs/2026-12-09-authority-docs-01-03-consistency-review.md`](handoffs/2026-12-09-authority-docs-01-03-consistency-review.md) | 权威文档 01–03 与权威代码一致性审查结论与修订清单 |
| [`handoffs/2026-12-09-selfcontained-session-test.md`](handoffs/2026-12-09-selfcontained-session-test.md) | 会话测试随发布安装；夜盘交易日归属、ORS 启动在途单门禁、清挂单凭据三处修复与 190 复验 |
| [`handoffs/2026-12-10-two-sessions-and-response-path.md`](handoffs/2026-12-10-two-sessions-and-response-path.md) | 一天两段的四个连锁缺陷、控制行分段、在途单覆盖开关、两端回报诊断；回报未到达与账户遗留仓两个未决 |
| [`handoffs/2026-12-11-g12-cross-pricing.md`](handoffs/2026-12-11-g12-cross-pricing.md) | G12 交叉定价改为配置即拒绝、0 价重取按权威实现、覆盖清单与行号校正 |

## 当前系统

| repo | 角色 | 当前设计/文档 | codegraph |
|---|---|---|---|
| `quantlink-venue-contract` | 共享合同 | `docs/plan.md` | 无 |
| `quantlink-java-logging` | 日志库 | repo README | 无 |
| `quantlink-ors-sdk` | ORS SDK | repo README | 无 |
| `quantlink-ors` | L0 ORS/CTP | `docs/v3/` | 无 |
| `quantlink-simvenue` | 模拟交易所 | `docs/independence-plan.md` | 无 |
| `quantlink-fasttrade` | Access + TradeBot（TradeBot 设计已出，未实现） | `docs/v3/`、`docs/v4/` | 无 |
| `quantlink-data` | master data | `docs/status.md`、`docs/index.md` | 无 |
| `quantlink-deploy` | 统一构建/部署 | `docs/version-matrix.md` | 无 |
| `quantlink-docs` | 设计索引 | `设计/v4/` | 无 |

## 当前设计

| 文档 | 状态 |
|---|---|
| `quantlink-docs/设计/v4/` | current |
| `quantlink-docs/设计/权威/` | current；可当依据的权威分析（001 配置语义 / 002 方法可达性 / 003 差距），入口 `README.md`；`ref/` 下为参考与归档 |
| `quantlink-docs/设计/v1..v3/` | superseded，只读 |
| `quantlink-ors/docs/v3/` | current L0 设计 |
| `quantlink-fasttrade/docs/v3/` | current L1/L2/L3 |
| `quantlink-data/docs/` | current data 设计/状态 |

## 历史资料

| 资料 | 路径 |
|---|---|
| fin | `quantlink-legacy/quantlink-fin` |
| 旧 trading | `quantlink-legacy/quantlink-trading` |
| trading 架构 | `quantlink-legacy/quantlink-trading/docs/trading-architecture` |
| 146 代码 | `quantlink-legacy/146/codes` |
| 146 调查 | `quantlink-legacy/146/docs` |
| 公司资料 | `quantlink-legacy/company` |

## 检索顺序

```text
STATUS -> INDEX -> DECISIONS -> latest handoff
-> repo current design/status
-> codegraph
-> rg
```

## 维护规则

- 新增入口文档必须在这里登记一行。
- 文档状态只使用 `current` / `superseded` / `archive`。
- 历史资料不复制进当前 repo；只链接 legacy。
