[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/mix-07-multiple-timeframes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-07-multiple-timeframes/)

# BCR-WP-079 · Geryon

**MIX-07 · Multi-Timeframe Structural Anchor (1d F6-03 + 4h F1-04/M2 + 1h hourly_A)**

*Geryon — The Three-Timeframe Structural Stack*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-079` |
| **Designation** | **Geryon** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | Hierarchical 1d + 4h + 1h (f603_vol_skew_v1 + f104_multiscale_er_v1 + own_btc_crash_hazard_v1) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/mix-07-multiple-timeframes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-07-multiple-timeframes/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-07` enforces strict separation of responsibilities across three timescales:

1. **Macro (`1d` `F6-03`)** sets the stepped portfolio exposure ceiling $\text{cap}_{\text{macro}} \in \{0.0, 0.5, 1.0\}$ from `EMA50/200` hysteresis and vol-skew.
2. **Swing (`4h` `F1-04` / `M2`)** determines whether path efficiency and directional semivolatility confirm an active bull swing (`swing_bull`), deploying full macro-capped modulated exposure versus half-sized maintenance exposure.
3. **Defense (`1h` / `4h` `own_btc_crash_hazard_v1`)** overrides both upper tiers immediately when `btc_hazard_fire_p99 == TRUE`, zeroing new directional allocation, tightening stops to `1.75x` ATR, and recommending a `50%` shock trim.

## 2. Algorithm Specification

### 2.1 Inputs

- Latest detector outputs `f603_vol_skew_v1`, `f104_multiscale_er_v1`, `btc_hazard_fire_p99`, ensemble `multipliers`, and `m96_scale`.

### 2.2 Hierarchical Sizing & Exit Rules

- **Macro ceiling**: `macro_cap = f603_out.exposure_cap` if `f603_out.is_known == TRUE`, else `post.multipliers.exposure_cap`.
- **Swing confirmation**: `swing_bull = (f104_out.regime == BULL) and (not hazard_fire) and (dominant_regime != CRASH)`.
- **Effective directional weight**:
- `swing_bull`: `macro_cap * size_mult * m96_scale`.
- Non-swing, non-hazard: `0.5 * macro_cap * m96_scale`.
- `hazard_fire`: `0.0` (100% cash reserve on new risk).
- **Exit plan**: On `hazard_fire`, `profit_lock_trail_atr_mult = 1.75`, `recommended_partial_trim_frac = 0.50`, `early_breakout_failure_guard = True`; else retains ensemble trail and `extend_fixed_hold_bars = swing_bull`.
- **Protective-exit priority**: Unconditional `ContextPermission.ALLOW`.

## 3. Mathematical Formulation

$$
\text{cap}_{\text{macro},t} = \begin{cases} w_{F603,t}^{\text{raw}} \in \{0.0, 0.5, 1.0\} & \text{if } F603 \text{ is known},\\ \text{cap}_t^{\text{ens}} & \text{otherwise,}\end{cases} \tag{1}
$$

$$
I_{\text{swing},t} = \mathbf{1}\!\big(r_{F104,t} = \text{BULL} \;\land\; \neg H_{Q99,t} \;\land\; r_t^{\text{ens}} \neq \text{CRASH}\big), \tag{2}
$$

$$
w_{\text{eff},t} = \begin{cases} \text{clip}\!\big(\text{cap}_{\text{macro},t}\,m_{\text{size},t}\,s_{M96,t},\; 0,\; 1\big) & \text{if } I_{\text{swing},t} = 1,\\ \text{clip}\!\big(0.5\,\text{cap}_{\text{macro},t}\,s_{M96,t},\; 0,\; 1\big) & \text{if } I_{\text{swing},t} = 0 \land \neg H_{Q99,t},\\ 0 & \text{if } H_{Q99,t} = 1.\end{cases} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $\text{cap}_{\text{macro},t}$ | `macro_cap` | Stepped daily `F6-03` exposure ceiling |
| $I_{\text{swing},t}$ | `swing_bull` | 4h `F1-04` bull swing confirmation under clear hazard |
| $H_{Q99,t}$ | `hazard_fire` | Own-BTC purged `Q99` crash hazard alert |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Moreira & Muir (2017) — *Volatility-Managed Portfolios*
2. Shen, Urquhart & Wang (2022) — *Bitcoin Intraday Time Series Momentum*
3. Dakos et al. (2012) — *Methods for Detecting Early Warnings of Critical Transitions*
4. Corsi, F. (2009). "A simple approximate long-memory model of realized volatility." *Journal of Financial Econometrics*, 7(2), 174–196 (multi-horizon volatility hierarchy). DOI: `10.1093/jjfinec/nbp001`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026geryon,
  author      = {{Black Candle Research}},
  title       = {Geryon: MIX-07 · Multi-Timeframe Structural Anchor (1d F6-03 + 4h F1-04/M2 + 1h hourly_A)},
  institution = {Black Candle Research},
  number      = {BCR-WP-079},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-07-multiple-timeframes/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-078 Penelope](./mix-06-adaptive-holding.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-080 Amphitrite →](./mix-08-liquidity-microstructure.md)
