[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/mix-05-cross-asset-rotation.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-05-cross-asset-rotation/)

# BCR-WP-077 · Pollux

**MIX-05 · Low-Fee Cross-Asset F5 Breadth + Black Candle M6 BTC→Alt Lead-Lag Rotation**

*Pollux — The Breadth-and-Lead-Lag Rotator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-077` |
| **Designation** | **Pollux** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h aligned multi-asset panel (f5_cross_asset_breadth_v1 + m6_cross_market_lead_lag_v1 + own_btc_crash_hazard_v1) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/mix-05-cross-asset-rotation.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-05-cross-asset-rotation/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-05` orchestrates multi-asset spot rotation by combining three complementary safeguards: (1) **`F5CrossAssetBreadth`** to verify broad market expansion ($B_t \ge 0.50, M_{\text{peer},t} > 0$) and select anti-churn efficiency-momentum leaders (`min_dwell = 24`, `1.15x` challenger margin), (2) **`M6CrossMarketPhaseLeadLag`** to veto rotation whenever circular lead-lag breaks into negative divergence ($Z_{\text{dir}} \le -1.25$), and (3) **`OwnBTCCrashHazard4h1h`** (`btc_hazard_fire_p99`) + ensemble `CRASH` to trigger an immediate 100% cash shield.

## 2. Algorithm Specification

### 2.1 Inputs

- Base `RouterDecision` + `peer_closes` (evaluated by `self.f5_breadth`) + optional `leader_close` (evaluated by `self.m6_lead_lag`) + `btc_hazard_fire_p99`.

### 2.2 Rotation & Shield Rules

- **Cash Shield Trigger**: Fires if ANY of: `btc_hazard_fire_p99 == TRUE`, `dominant_regime == CRASH`, or `f5_breadth.flags["market_cash_shield"] == TRUE`.
- **Lead-Lag Permission**: `lead_ok = True` if `lead_out` is absent/`UNKNOWN`, else `z_lead_dir > -1.25`.
- **Shielded / Divergent**: `CROSS_ASSET_ROTATION = SKIP`, `cash_reserve = 1.0`, `selected_rotation_leaders =`, `recommended_partial_trim_frac = 1.0`.
- **Active Rotation**: `CROSS_ASSET_ROTATION = ALLOW`, `selected_rotation_leaders = f5_breadth.current_leaders`, `directional_breakout = min(1.0, size_mult * m96_scale)`, `initial_stop_width_mult = 1.10`.
- **Protective-exit priority**: Unconditional `ContextPermission.ALLOW`.

## 3. Mathematical Formulation

$$
\text{shield}_t = \mathbf{1}(\text{btc\_hazard}_{Q99,t}) \;\lor\; \mathbf{1}(r_t = \text{CRASH}) \;\lor\; \mathbf{1}(B_t < 0.50 \lor M_{\text{peer},t} \le 0), \tag{1}
$$

$$
\text{lead\_ok}_t = \mathbf{1}(\text{M6 known} \Rightarrow Z_{\text{dir},t} > -1.25), \tag{2}
$$

$$
w_{\text{rot},t} = \begin{cases} \min(1.0,\; m_{\text{size},t}\,s_{M96,t}) & \text{if } \neg \text{shield}_t \land \text{lead\_ok}_t,\\ 0 & \text{otherwise,}\end{cases} \qquad L_t = \begin{cases} L_t^{(F5)} & \text{if } w_{\text{rot},t} > 0,\\ \emptyset & \text{otherwise.}\end{cases} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $\text{shield}_t$ | `cash_shield` | Triple-source systemic rotation halt |
| $Z_{\text{dir},t}$ | `z_lead_dir` | `M6` circular odd-kernel directional lead-lag $z$-score |
| $L_t^{(F5)}$ | `self.f5_breadth.current_leaders` | Anti-churn top-$K$ efficiency-momentum leaders |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Liu, Tsyvinski & Wu (2022) — *Common Risk Factors in Cryptocurrency*
2. Diebold & Yılmaz (2012) — *Better to Give Than to Receive*
3. Momentum in the Cryptocurrency Market under Realistic Assumptions
4. Antonacci, G. (2014). *Dual Momentum Investing*. McGraw-Hill.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pollux,
  author      = {{Black Candle Research}},
  title       = {Pollux: MIX-05 · Low-Fee Cross-Asset F5 Breadth + Black Candle M6 BTC→Alt Lead-Lag Rotation},
  institution = {Black Candle Research},
  number      = {BCR-WP-077},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-05-cross-asset-rotation/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-076 Ouroboros](./mix-04-capital-recycling.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-078 Penelope →](./mix-06-adaptive-holding.md)
