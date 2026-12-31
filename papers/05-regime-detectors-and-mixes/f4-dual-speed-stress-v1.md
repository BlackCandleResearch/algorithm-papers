[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Phobos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/f4-dual-speed-stress-v1/)

# BCR-WP-058 · Phobos

**Discovery v2 F4-01..04 Dual-Speed Stress Flag & Chandelier Trail**

*Phobos — The Dual-Speed Stress Tightener*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-058` |
| **Designation** | **Phobos** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h default (ATR14/60, skew_window = 36, quantile_window = 180) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Phobos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/f4-dual-speed-stress-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`F4DualSpeedStressFlag` (Discovery v2 Family 4, arms `F4-01..04`) drives Black Candle's **dual-speed Chandelier profit-lock trailing stop**. Under calm market conditions it grants trending winners wide breathing room (`calm_atr_mult = 4.0x`, bounded in `[3.5, 4.5]`) so right-tail convexity is never prematurely truncated. When any of three causal stress triggers fires (ATR expansion, severe negative skew, or downside semivolatility surge), `stress_flag` flips `TRUE` and immediately tightens the profit-locked trailing stop to `stress_atr_mult = 1.75x` (bounded in `[1.5, 2.0]`).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `contiguous_prev`).
- Helper `compute_chandelier_stop(highest_high_since_entry, atr14, prev_trail_stop, profit_locked)`.

### 2.2 State Variables & Config Defaults (`F4DualSpeedStressConfig`)

- SMA-seeded recursive Wilder `_atr_fast` (`14`), `_atr_slow` (`60`), `_rets` (`maxlen=36`), `_prior_sigma_down` (`maxlen=180`), `_last_stress: TriBool`.
- **Defaults & Bounds**: `atr_ratio_stress = 1.35`, `skew_stress = -0.50`, `sigma_down_quantile = 0.80`, `min_prior_sigma = 25`, `calm_atr_mult = 4.0` (enforced $`\in [3.5, 4.5]`$), `stress_atr_mult = 1.75` (enforced $`\in [1.5, 2.0]`$).

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH`**: $`\ge 2`$ of the 3 stress conditions active AND $`\mu_{36} \lt 0`$ $`\Rightarrow`$ `p = (0.05, 0.30, 0.10, 0.55)`, `score = -0.90`.
- **`BEAR` / `RANGE` (Single Stress)**: `BEAR` if $`\mu_{36} \lt 0`$ (`p = (0.14, 0.46, 0.24, 0.16)`), else `RANGE` (`p = (0.24, 0.24, 0.40, 0.12)`).
- **`BULL` / `RANGE` (Calm)**: `BULL` if $`\mu_{36} \ge 0`$ (`p = (0.56, 0.10, 0.32, 0.02)`), else `RANGE` (`p = (0.28, 0.20, 0.50, 0.02)`).
- **Protective-exit priority**: `compute_chandelier_stop` is **monotonically non-decreasing** (`max(prev_trail_stop, candidate)`) — loosening back from stress to calm can never lower an already ratcheted stop.

## 3. Mathematical Formulation

With Wilder $`\text{ATR}_{14,t}`$, $`\text{ATR}_{60,t}`$, 36-bar skewness $`\text{skew}_{36,t}`$, and 36-bar downside semivolatility $`\sigma_{36,t}^-`$:

```math
C_{\text{ATR},t} = \mathbf{1}\!\left(\frac{\text{ATR}_{14,t}}{\text{ATR}_{60,t}} > 1.35\right), \quad C_{\text{skew},t} = \mathbf{1}(\text{skew}_{36,t} < -0.50), \quad C_{\sigma^-,t} = \mathbf{1}\!\left(\sigma_{36,t}^- > Q_{0.80}^{\text{prior}}(\sigma_{36}^-)\right), \tag{1}
```

```math
\text{stress}_t = C_{\text{ATR},t} \lor C_{\text{skew},t} \lor C_{\sigma^-,t}, \qquad m_{\text{trail},t} = \begin{cases} 1.75 & \text{if } \text{stress}_t = 1,\\ 4.00 & \text{if } \text{stress}_t = 0.\end{cases} \tag{2}
```

Non-decreasing profit-locked Chandelier stop:

```math
S_{\text{trail},t} = \max\!\Big(S_{\text{trail},t-1},\; H_{\text{since entry},t} - m_{\text{eff},t}\,\text{ATR}_{14,t}\Big), \qquad m_{\text{eff},t} = \begin{cases}1.75 & \text{profit\_locked} \land \text{stress}_t,\\ 4.00 & \text{otherwise.}\end{cases} \tag{3}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`C_{\text{ATR}}, C_{\text{skew}}, C_{\sigma^-}`$ | `c_atr`, `c_sk`, `c_sd` | Three orthogonal stress trigger indicators |
| $`m_{\text{trail},t}`$ | `trail_atr_mult` | Active ATR trailing multiplier (`4.0` calm / `1.75` stress) |
| $`S_{\text{trail},t}`$ | `compute_chandelier_stop` | Monotonic non-decreasing ratcheting stop level |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Osler (2005) — *Stop-Loss Orders and Price Cascades in Currency Markets* (`Journal of International Money and Finance`)
2. Daniel & Moskowitz (2016) — *Momentum Crashes*
3. Andersen, Bollerslev & Diebold (2007) — *Roughing It Up*
4. LeBeau, C. (1999). *Chandelier Exit*. TraderClub / Technical Analysis of Stocks & Commodities.
5. Kaminski, K. M., & Lo, A. W. (2014). "When do stop-loss rules stop losses?" *Journal of Financial Markets*, 18, 234–254. DOI: `10.1016/j.finmar.2013.07.001`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026phobos,
  author      = {{Black Candle Research}},
  title       = {Phobos: Discovery v2 F4-01..04 Dual-Speed Stress Flag \& Chandelier Trail},
  institution = {Black Candle Research},
  number      = {BCR-WP-058},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/f4-dual-speed-stress-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-057 Python](./f3-quiet-coil-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-059 Helios →](./f5-cross-asset-breadth-v1.md)
