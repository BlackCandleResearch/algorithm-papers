[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Morpheus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round4-a-weekly-bocpd/)

# BCR-WP-104 · Morpheus

**Round 4 Family A — Weekly Bayesian Online Changepoint Detection**

*Morpheus — The Weekly Drift-Reset Changepoint Filter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-104` |
| **Designation** | **Morpheus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 20:00 UTC rebalance averaged across all 7 weekdays (Mon..Sun) |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Morpheus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round4-a-weekly-bocpd/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

In the Round 4 pilot (`#41` `mixture` and `#45` `tangent`), a 13-week 3-state drift mixture collapsed algebraically to a monotone function of the unweighted sum $`S_t = \sum_{i=39}^{51} z_i`$ — completely ignoring **when** inside the 13-week window gains or losses occurred.

Family A replaces that static sum with an exact **Adams–MacKay (2007) Bayesian Online Changepoint Detection (BOCPD)** recursion under a constant weekly hazard rate $`h = 1/13`$ (mean regime duration 13 weeks), which collapses cleanly to a 3-state Hidden Markov forward filter with uniform reset prior:

> *Does allowing stochastic drift resets at unknown changepoints — weighting recent standardized weekly returns more heavily whenever a regime shift is likely — outperform the order-invariant pilot `mixture`, its linear `tangent` control, static `week50`, and Native P150 on BTC and ETH after `80 bp/side` friction?*

## 2. Algorithm Specification

- **Inputs (strictly causal weekly `20:00 UTC` log returns):**
- Weekly log return $`r_t = \ln(P_t / P_{t-1})`$ evaluated on each weekday schedule $`d \in \{0, \dots, 6\}`$.
- Strictly prior 26-week rolling sample standard deviation $`\sigma_{t,\text{prior}}`$ (`ddof = 1`, floored at $`10^{-8}`$).
- Standardized, clipped weekly innovation $`z_t = \operatorname{clip}(r_t / \sigma_{t,\text{prior}},\; -3.0,\; +3.0)`$.
- **BOCPD / Reset Filter Parameters (Frozen):**
- Three discrete standardized drift states: $`d \in \{-0.35,\; 0.0,\; +0.35\}`$.
- Corresponding state target spot weights: $`w^{(0)} = (0.10,\; 0.40,\; 0.80)`$.
- Constant weekly changepoint hazard: $`H(\tau) \equiv h = 1/13`$, resetting to uniform prior $`\pi_0(k) = 1/3`$ (so $`h\,\pi_0(k) = 1/39`$).
- Rebalance deadband: `5 pp` (`|w_t^* - u_t| < 0.05` skips trade when $`w_t^* \gt 0`$).
- **Comparators & Controls:**
- Pilot `mixture` (`#41`), pilot `tangent` (`#45`), static `week50`, and Native P150 (`native`).
- **Execution & Cost Model:**
- `1,131` runnable cells (`1,150` pre-registered incl. `19` blocked ETH-2016 cells), causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`), `standardized notional` start, strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Causal Standardized Weekly Innovation

```math
\sigma_{t,\text{prior}} = \max\!\left(\sqrt{\frac{1}{25}\sum_{j=1}^{26}\left(r_{t-j} - \bar{r}_{t-26:t-1}\right)^2},\; 10^{-8}\right), \qquad z_t = \operatorname{clip}\!\left(\frac{r_t}{\sigma_{t,\text{prior}}},\; -3.0,\; +3.0\right) \tag{1}
```

### 3.2 Exact Constant-Hazard BOCPD / Drift-Reset Forward Recursion

Under Adams & MacKay (2007) with constant hazard $`h = 1/13`$, discrete drift states $`d_k \in \{-0.35, 0, +0.35\}`$, and reset prior $`\pi_0(k) = 1/3`$, marginalizing over run length $`\tau_t`$ yields the exact recursive state posterior $`p_t(d_k) \equiv \pi_t(k)`$:

```math
\pi_{\text{prior}, t}(k) = (1 - h)\,\pi_{t-1}(k) + h\,\pi_0(k) = \frac{12}{13}\,\pi_{t-1}(k) + \frac{1}{39} \tag{2}
```

```math
\pi_t(k) = \frac{\pi_{\text{prior}, t}(k)\,\exp\!\left(d_k z_t - \frac{1}{2} d_k^2\right)}{\sum_{j=0}^{2} \pi_{\text{prior}, t}(j)\,\exp\!\left(d_j z_t - \frac{1}{2} d_j^2\right)}, \qquad k \in \{0, 1, 2\} \tag{3}
```

### 3.3 Posterior-Expected Spot Weight

```math
w_t^\star = 0.10\,\pi_t(0) + 0.40\,\pi_t(1) + 0.80\,\pi_t(2) \in (0.10,\; 0.80) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`r_t, \sigma_{t,\text{prior}}`$ | Weekly `20:00 UTC` log return and strictly prior 26-week sample volatility |
| $`z_t \in [-3, 3]`$ | Causally standardized, winsorized weekly return |
| $`h = 1/13`$ | Constant weekly changepoint hazard rate (13-week mean run length) |
| $`d_k \in \{-0.35, 0, +0.35\}`$ | Standardized drift values for bear, neutral, and bull states |
| $`\pi_t(k)`$ | Causal posterior probability of drift state $`k`$ at week $`t`$ |
| $`w_t^\star \in (0.10, 0.80)`$ | Posterior-expected spot target weight |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — 84,743.98 (CER_5 = +11.87%, 1m DD 44.73%), lost to pilot mixture (-18,363), linear tangent (-25,796), and Native P150 (-3,793); p_IUT = 0.6355, p_Holm = 1.0; ETH CER_5 = -0.70%
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Adams, R. P., & MacKay, D. J. C. (2007).** *Bayesian Online Changepoint Detection.* arXiv:0710.3742 (`R668-0157`).
2. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* Theory of Probability and Its Applications, 56(3), 457–484 (`R668-0195`).
3. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
4. **Hamilton, J. D. (1989).** *A New Approach to the Economic Analysis of Nonstationary Time Series and the Business Cycle.* Econometrica, 57(2), 357–384. DOI: `10.2307/1912559`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026morpheus,
  author      = {{Black Candle Research}},
  title       = {Morpheus: Round 4 Family A — Weekly Bayesian Online Changepoint Detection},
  institution = {Black Candle Research},
  number      = {BCR-WP-104},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round4-a-weekly-bocpd/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-103 Chronos](./round3-a-p150-4clock-blend.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-105 Pygmalion →](./round4-b-causal-l1-trend-filtering.md)
