[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/preset-f104-er-semivol-asymmetric.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/preset-f104-er-semivol-asymmetric/)

# BCR-WP-018 · Artemis

**Phase 2 Preset · F104 ER Semivol Asymmetric**

*Artemis — The Selective Quality-Trend Hunter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-018` |
| **Designation** | **Artemis** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | 4h completed UTC candles (14,400 s) + strictly aligned completed 1d daily trend permission (EMA200) |
| **Universe** | Single-asset spot (BTC/USD primary; symbol-rebindable via for_symbol(...)) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/preset-f104-er-semivol-asymmetric.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/preset-f104-er-semivol-asymmetric/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`f104_er_semivol_asymmetric` pairs the **`F1-04` multi-scale Kaufman Efficiency Ratio + daily `EMA200` + asymmetric log-semivolatility** entry/exit backbone with the exact same verified Phase 1.5A/1.5B sizing, staging, Law V regime modulation, asymmetric per-lot protection, and L2 microstructure routing stack as `p150_har_tilt_asymmetric`.

Whereas `p150_har_tilt_asymmetric` reacts to 25-day price-high breakouts, `f104_er_semivol_asymmetric` enters smooth, cost-clearing directional regimes characterized by persistent path efficiency (`ER36 >= 0.32`, `ER72 >= 0.22`) and positive upside semivolatility dominance (`A_36 > 0.30`), providing a complementary structural trend profile.

## 2. Algorithm Specification

### Composition & Guardrail Invariants

- `family = "multiscale_quality"` enforces `enable_scale_out_tp = False` via Composition Rule 2 (no fixed +k·ATR profit caps truncating right-tail compounding).
- `enable_btc_shock_trim` is stripped automatically on non-BTC symbols (Composition Rule 3).
- Reference resistance $R_0$ for `F2` shallow reclaim falls back to the trailing 20-bar high `max(high[t-20:t])`.

## 3. Mathematical Formulation

**Backbone Entry & Exit (`F1-04`):**

$$
\text{raw\_break}_t = \mathbf{1}\!\left\{C^{(1d)}_t > \text{EMA}_{200,t}^{(1d)} \;\wedge\; \text{ER}_{36,t} \ge 0.32 \;\wedge\; \text{ER}_{72,t} \ge 0.22 \;\wedge\; A_{36,t} > 0.30 \;\wedge\; \ln\!\frac{C_t}{C_{t-48}} > 1.5\kappa_{\text{rt}}\right\} \tag{1}
$$

$$
\text{ordinary\_exit}_t = \mathbf{1}\!\left\{\left(C^{(1d)}_t < 0.98\,\text{EMA}_{200,t}^{(1d)}\right) \;\vee\; \left(A_{36,t} < -0.35 \;\wedge\; C_t < \text{EMA}_{48,t}\right)\right\} \tag{2}
$$

**Combined Sized & Staged Entry Weight:**

$$
\Delta w_t = \alpha_t^{\text{M125/F2}} \cdot m_{\text{size}}(t) \cdot w_{\text{HarTiltM3}}(t) \tag{3}
$$

subject to `C2c` `off_then_on` reset, per-lot `AsymmetricTrimExitPolicy` stop $S_j(t_0)$ (`3.25×` vol unit clamped `[2.5%, 14%]`), and `MicrostructureExecutionRouter` L2 routing.

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\text{ER}_{36,t}, \text{ER}_{72,t}$ | 6-day and 12-day Kaufman Efficiency Ratios |
| $A_{36,t}$ | 36-bar asymmetric log-semivolatility ratio |
| $\alpha_t^{\text{M125/F2}}$ | Fee-aware staged tranche fraction (`1.0`, `0.65`, or `0.35`) |
| $m_{\text{size}}(t), w_{\text{HarTiltM3}}(t)$ | Law V stress multiplier and HAR-Tilt-M3 target weight |

## 5. Governance & Research Firewall

- **Status:** Active Candidate Preset (Primary + 4-Venue Comparison; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Caporin, M., Di Fonzo, T., & Girardi, A. (2024). *Exploiting Intraday Decompositions in Realized Volatility Forecasting*
2. Wood, K., Roberts, S., & Zohren, S. (2021). *Slow Momentum with Fast Reversion*
3. Daniel, K., & Moskowitz, T. J. (2016). *Momentum Crashes*
4. Component engines: `f104-multiscale-efficiency` · `har-tilt-m3-sizer` · `m125-staged-convexity-buyer` · `causal-regime-modulator` · `asymmetric-trim-exit-and-hamilton`

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026artemis,
  author      = {{Black Candle Research}},
  title       = {Artemis: Phase 2 Preset · F104 ER Semivol Asymmetric},
  institution = {Black Candle Research},
  number      = {BCR-WP-018},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/preset-f104-er-semivol-asymmetric/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-017 Hestia](./preset-daily-target-asymmetric-guard.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-019 Achilles →](./preset-p150-har-tilt-asymmetric.md)
