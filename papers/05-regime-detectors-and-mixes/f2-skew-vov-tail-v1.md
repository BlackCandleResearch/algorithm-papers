[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Scylla.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/f2-skew-vov-tail-v1/)

# BCR-WP-056 · Scylla

**Discovery v2 F2-01/02 Rolling Skewness & Downside Vol-of-Vol**

*Scylla — The Left-Tail Fragility Sentinel*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-056` |
| **Designation** | **Scylla** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h default (skew_window = 36 = 6d, vov_window = 24 = 4d, quantile_window = 180 = 30d) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Scylla.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/f2-skew-vov-tail-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`F2SkewTailRegime` (Discovery v2 Family 2, arms `F2-01/02`) quantifies left-tail convexity fragility by jointly tracking 36-bar return skewness ($`\text{skew}_{36}`$) and the coefficient of variation of downside semivolatility — **downside vol-of-vol** ($`\text{VoV}^-`$). Calm, positively or mildly skewed regimes with contained $`\text{VoV}^- \lt Q_{0.80}^{\text{prior}}`$ signal convex admission (`BULL`), whereas accelerating $`\text{VoV}^-`$ paired with deep negative skew ($`\text{skew}_{36} \lt -0.60`$) escalates to `BEAR` or `CRASH`.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`F2SkewTailConfig`)

- `_rets` (`maxlen=36`), `_sigma_down_buf` (`maxlen=24`), `_prior_vov` (`maxlen=180`).
- **Defaults**: `skew_window = 36`, `vov_window = 24`, `quantile_window = 180`, `min_prior_vov = 20`, `calm_skew_min = -0.15`, `fragile_skew_exit = -0.60`, `vov_quantile = 0.80`, `vov_exit_mult = 1.25`.
- Gap (`contiguous_prev = False`) clears `_rets` and `_sigma_down_buf`.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH` (Acute Tail Fragility)**: $`\text{VoV}^- \gt 1.25\,Q_{0.80}^{\text{prior}} \land \text{skew}_{36} \lt -0.60`$ $`\Rightarrow`$ `p = (0.04, 0.30, 0.08, 0.58)`, `score = -1.0`.
- **`BEAR` (Tail Fragile)**: $`\text{VoV}^- \gt 1.25\,Q_{0.80}^{\text{prior}} \lor \text{skew}_{36} \lt -0.60`$ $`\Rightarrow`$ `p = (0.08, 0.58, 0.18, 0.16)`, `score = -0.65`.
- **`BULL` (Calm Convex Admission)**: $`\text{skew}_{36} \gt -0.15 \land \text{VoV}^- \lt Q_{0.80}^{\text{prior}}`$ $`\Rightarrow`$ `p = (0.64, 0.08, 0.26, 0.02)`.
- **`RANGE`**: Otherwise $`\Rightarrow`$ `p = (0.26, 0.20, 0.49, 0.05)`.
- **Protective-exit priority**: Flags `left_tail_fragile_exit` without ever impeding protective stops.

## 3. Mathematical Formulation

Over the 36-bar return buffer $`r_{t-35}, \dots, r_t`$:

```math
\mu_t = \frac{1}{36}\sum_{j=0}^{35} r_{t-j}, \qquad m_{2,t} = \frac{1}{36}\sum_{j=0}^{35} (r_{t-j} - \mu_t)^2, \qquad m_{3,t} = \frac{1}{36}\sum_{j=0}^{35} (r_{t-j} - \mu_t)^3, \tag{1}
```

```math
\text{skew}_{36,t} = \frac{m_{3,t}}{(m_{2,t} + \epsilon)^{3/2}}, \qquad \sigma_{t}^- = \sqrt{\frac{1}{36} \sum_{j=0}^{35} \min(r_{t-j}, 0)^2}. \tag{2}
```

Over the rolling 24-bar buffer of $`\sigma^-`$:

```math
\bar{\sigma}_t^- = \frac{1}{24}\sum_{j=0}^{23} \sigma_{t-j}^-, \qquad \text{sd}_{24}(\sigma_t^-) = \sqrt{\frac{1}{24}\sum_{j=0}^{23} (\sigma_{t-j}^- - \bar{\sigma}_t^-)^2}, \qquad \text{VoV}_t^- = \frac{\text{sd}_{24}(\sigma_t^-)}{\bar{\sigma}_t^- + \epsilon}. \tag{3}
```

Compared strictly against prior quantile $`Q_{0.80,t}^{\text{prior}} = Q_{0.80}^{\text{Type-7}}(\text{VoV}_{t-180:t-1}^-)`$. Confidence is $`\text{clip}(\vert \tanh(\text{skew}_{36,t})\vert , 0.15, 1.0)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\text{skew}_{36,t}`$ | `skew_36` | 36-bar standardized return skewness |
| $`\sigma_t^-`$ | `sigma_down` | 36-bar downside semivolatility |
| $`\text{VoV}_t^-`$ | `vov_minus` | 24-bar coefficient of variation of $`\sigma_t^-`$ |
| $`Q_{0.80,t}^{\text{prior}}`$ | `q80_vov` | Strictly prior 80th percentile of $`\text{VoV}^-`$ |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Brini & Toscano (2024) — *SpotV2Net: Multivariate Intraday Spot Volatility Forecasting via Vol-of-Vol Information* (`arXiv:2401.06249`)
2. Fernandez-Perez et al. (2018) — *The Skewness of Commodity Futures Returns*
3. De Almeida et al. (2023) — *High-Frequency Tail Risk Premium and Stock Return Predictability* (`JFQA`, DOI: `10.1017/s0022109023001199`)
4. Baltussen, G., van Bekkum, S., & van der Grient, B. (2018). "Unknown unknowns: Uncertainty about risk and stock returns." *JFQA*, 53(4), 1615–1651. DOI: `10.1017/S0022109018000480`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026scylla,
  author      = {{Black Candle Research}},
  title       = {Scylla: Discovery v2 F2-01/02 Rolling Skewness \& Downside Vol-of-Vol},
  institution = {Black Candle Research},
  number      = {BCR-WP-056},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/f2-skew-vov-tail-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-055 Nike](./f104-multiscale-er-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-057 Python →](./f3-quiet-coil-v1.md)
