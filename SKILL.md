---
name: skill-lsy-a7-concept-heat-factor
description: Develop, compute, validate, and backtest an A-share sector/concept heat overheating-reversal alpha factor based on Shenwan Level-1 industry activity. Use when researching industry crowding and short-term overheating reversal factors in A-shares.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lsy-a7-concept-heat-factor
  repository_url: https://github.com/quantskills/skill-lsy-a7-concept-heat-factor
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / 春和景明
  catalog:
    category: "02"
    subcategory: 02.factor-generation
  workflow:
    primary_stage: factor-generation
    workflow_stages:
    - data-ingestion
    - factor-generation
    - backtesting
    - evaluation
  tags:
  - a-share
  - concept-heat
  - sector-reversal
  - alpha-factor
  - shenwan
  requires: []
  summary_zh: 基于申万一级行业活跃度构建并验证 A 股概念/行业过热反转 Alpha 因子，包含未来函数检测与回测评估。
  summary_en: Develops and validates an A-share sector and concept overheating-reversal alpha factor using Shenwan industry activity.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# 概念热度因子 (`skill-lsy-a7-concept-heat-factor`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LEGACY-2026-01` · 任务编号：`A7` · 成员作者：**春和景明**

## 定位与适用场景

- **中文简介**：基于申万一级行业活跃度构建并验证 A 股概念/行业过热反转 Alpha 因子，包含未来函数检测与回测评估。
- **English Summary**: Develops and validates an A-share sector and concept overheating-reversal alpha factor using Shenwan industry activity.
- **触发与适用场景**：Develop, compute, validate, and backtest an A-share sector/concept heat overheating-reversal alpha factor based on Shenwan Level-1 industry activity. Use when researching industry crowding and short-term overheating reversal factors in A-shares.

## 仓库入口与结构

本仓库包含以下子模块/执行说明，运行时请以本根目录声明为统一入口并按需加载对应子说明：

- [`开发产物/SKILL.md`](开发产物/SKILL.md)
- [`生产产物/SKILL.md`](生产产物/SKILL.md)

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)

主要目录：`开发产物/`、`生产产物/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：A-share daily equity market data and Shenwan Level-1 industry classifications via PandaData (`开发产物/references/data_guide.md`).
- **核心假设（Assumptions）**：Elevated relative sector turnover/activity proxies short-term speculative crowding that tends to mean-revert over subsequent sessions.
- **关键参数（Parameters）**：Heat lookback window, cross-sectional normalization/winsorization bounds, holding period, and transaction cost rates.
- **适用限制（Limitations）**：Sustained thematic bull trends can cause prolonged drawdowns in overheating-reversal factors before mean reversion occurs.
- **风险边界（Risk Boundary）**：Cross-sectional factor research only; does not account for short-selling restrictions in A-shares or constitute investment advice.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **春和景明** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
