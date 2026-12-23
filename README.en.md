[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **春和景明** · Program: Cohort 1 (Legacy 2026-01) (`A7`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# A-Share Concept & Industry Heat Reversal Factor Skill (A7)

An A-share cross-sectional factor research package (`开发产物/` for development/backtesting and `生产产物/` for read-only outputs) that quantifies Shenwan Level-1 industry/concept crowding heat to test short-term overheating reversal signals, complete with lookahead detection and backtest evaluation.

## Key Highlights

- Computes industry/concept crowding heat and reversal scores across A-share equities (`开发产物/scripts/factor.py`).
- Includes hourglass/lookahead integrity checks (`validate.py`) and cross-sectional backtest scripts (`backtest.py`).
- Separates development scripts from read-only production artifact queries (`生产产物/SKILL.md`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`开发产物/SKILL.md`](开发产物/SKILL.md)
- [`生产产物/SKILL.md`](生产产物/SKILL.md)

### Top-Level Files & Directories

- `开发产物/`
- `生产产物/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: A-share daily equity market data and Shenwan Level-1 industry classifications via PandaData (`开发产物/references/data_guide.md`).
- **Assumptions**: Elevated relative sector turnover/activity proxies short-term speculative crowding that tends to mean-revert over subsequent sessions.
- **Parameters**: Heat lookback window, cross-sectional normalization/winsorization bounds, holding period, and transaction cost rates.
- **Limitations**: Sustained thematic bull trends can cause prolonged drawdowns in overheating-reversal factors before mean reversion occurs.
- **Risk Boundary**: Cross-sectional factor research only; does not account for short-selling restrictions in A-shares or constitute investment advice.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **春和景明** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
