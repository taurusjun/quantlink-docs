# quantlink-docs

quantlink 当前设计索引与历史设计归档。

- 更新日期：2026-11-30
- 当前设计：`设计/v4/`
- 历史设计：`设计/v1/`、`设计/v2/`、`设计/v3/`（只读）
- 历史系统、调查和旧代码：`/Volumes/DevDisk/git/quantlink-legacy`

## 入口

| 文档 | 用途 |
|---|---|
| [`STATUS.md`](STATUS.md) | 当前状态、阻塞、下一步 |
| [`INDEX.md`](INDEX.md) | repo/文档地图 |
| [`DECISIONS.md`](DECISIONS.md) | 跨 repo 决策 |
| [`LEGACY.md`](LEGACY.md) | legacy 路径 |
| [`handoffs/`](handoffs/) | session 交接 |

## 目录

```text
quantlink-docs/
└── 设计/
    ├── v1/                历史设计，只读
    ├── v2/                历史设计，只读
    ├── v3/                历史设计，只读
    └── v4/                当前设计，唯一 current
        ├── 001-v4-architecture.md
        ├── 002-contract-v4.md
        ├── 003-ors-v4.md
        ├── 004-ors-sdk.md
        ├── 005-ors-code-cleanup.md
        ├── 006-script-tasks.md
        ├── deploy/          deploy 当前设计
        ├── logging/         日志当前设计
        ├── simvenue/        SimVenue 当前设计
        ├── venue-contract/  合同当前设计
        ├── plans/
        └── ref/
```

## 来源

| 位置 | 说明 |
|---|---|
| `设计/v4/` | 本仓维护，当前设计真源 |
| `设计/v1..v3/` | 历史设计副本，只读；修改先改原仓库 |
| `quantlink-legacy/146/docs` | 146 调查报告 |
| `quantlink-legacy/quantlink-fin/docs` | 现有系统 fin 的设计与调查 |
| `quantlink-legacy/quantlink-trading/docs` | 旧 trading 代码与架构档案 |
| `quantlink-fasttrade/docs/baselines` | FastTrade 校准基线 |

legacy 路径详见 [`LEGACY.md`](LEGACY.md)。

## 使用规则

1. `设计/v4/` 是当前设计真源，直接在本仓修改。
2. `设计/v1..v3/` 只读；需要旧行为时按新设计重写，不复制旧代码。
3. 调查文档归入对应项目或 `quantlink-legacy`，本仓不再保留 `调查/` 副本。
4. `设计/当前` 已并入 `设计/v4`，不再单独维护。
5. 不提交 `.DS_Store`、`node_modules`、构建产物。
