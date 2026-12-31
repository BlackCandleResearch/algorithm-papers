[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hades.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/forward-gaussian-hmm-2d-v1/)

# BCR-WP-061 · Hades

**Causal Forward-Filtered 2D Gaussian HMM**

*Hades — The Hidden-State Forward Filter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-061` |
| **Designation** | **Hades** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | Timeframe- & volatility-invariant streaming (4h / 1d, vol_ewma_halflife = 30, drift_ewma_halflife = 20) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hades.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/forward-gaussian-hmm-2d-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`ForwardGaussianHMM2D` implements a strictly causal **3-state forward-filtered 2D Gaussian Hidden Markov Model** over volatility-standardized medium-horizon return drift and log high–low range (`[z_drift, z_range]`). Unlike offline HMM implementations, it performs **zero backward Baum–Welch or Viterbi smoothing** during inference, updates EWMA volatility normalizers strictly *after* emission evaluation (prequential causality), propagates $`\alpha_{t-1} A`$ honestly across non-contiguous gaps without fabricating observations, and partitions acute negative-drift tail mass into the 4th `CRASH` state.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `contiguous_prev`).
- Optional pre-2025 offline calibration helper: `fit_expanding_pre_holdout(bars, enforce_pre2025=True)` (enforces `< 2025-01-01T00:00:00Z`).

### 2.2 State Variables & Config Defaults (`ForwardHMM2DConfig`)

- Filtered state vector $`\alpha_t = (\alpha_t^{(0)}, \alpha_t^{(1)}, \alpha_t^{(2)})`$ initialized to `(0.25, 0.35, 0.40)` for `(BEAR, RANGE, BULL)`.
- Causal EWMA normalizers: `_ewma_drift` (halflife `20.0`), `_ewma_ret_var`, `_ewma_range_mean`, `_ewma_range_var` (halflife `30.0`).
- **Transition matrix $`A`$**:

```math
A = \begin{pmatrix}0.96 & 0.03 & 0.01\\ 0.025 & 0.95 & 0.025\\ 0.01 & 0.03 & 0.96\end{pmatrix}. \tag{1}
```

- **Defaults**: `warmup_bars = 12`, `crash_tail_z = -2.50`, `ret_vol_mults = (1.15, 0.75, 1.15)`, `range_vol_mults = (1.25, 0.85, 1.25)`.
- On `contiguous_prev = False`: propagates prior $`\alpha_t = \alpha_{t-1} A`$, resets `_ewma_drift = 0.0`, and emits `UNKNOWN` with `gap_prior_propagated = True`.

### 2.3 Regime Outputs & Protective-Exit Priority

- Maps 3-state filtered posterior $`(\alpha_{\text{BEAR}}, \alpha_{\text{RANGE}}, \alpha_{\text{BULL}})`$ into the 4-simplex by splitting `BEAR` into `CRASH` and `BEAR` via a logistic tail-intensity share $`s_{\text{crash}} \in [0.02, 0.80]`$.
- Dominant state chosen via `m121c_argmax` (`CRASH > BEAR > RANGE > BULL`).
- **Protective-exit priority**: Non-blocking latent state sensor; flags `hmm_transition_shift` when standardized notional - \alpha_t(j_{t-1}^*) > 0.40$ and `hmm_crash_tail` on dominant `CRASH`.

## 3. Mathematical Formulation

Let $`r_t = \ln(c_t / c_{t-1})`$ and $`g_t = \ln(\max(H_t / L_t, 1))`$. Using strictly prior EWMA scales $`(\hat{\sigma}_{r,t-1}, \hat{\mu}_{g,t-1}, \hat{\sigma}_{g,t-1})`$ and drift EWMA ($`\alpha_d = 1 - 2^{-1/20}`$):

```math
\bar{d}_t = (1 - \alpha_d)\bar{d}_{t-1} + \alpha_d r_t, \qquad \sigma_{d,t} = \hat{\sigma}_{r,t-1}\sqrt{\frac{\alpha_d}{2 - \alpha_d}}, \tag{2}
```

```math
z_{d,t} = \text{clip}\!\left(\frac{\bar{d}_t}{\sigma_{d,t}}, -6, 6\right), \qquad z_{g,t} = \text{clip}\!\left(\frac{g_t - \hat{\mu}_{g,t-1}}{\hat{\sigma}_{g,t-1}}, -4, 6\right). \tag{3}
```

Forward predict-update step for $`j \in \{0=\text{BEAR}, 1=\text{RANGE}, 2=\text{BULL}\}`$ with symmetric trend range centers $`\mu_{z,g} = (+0.30, -0.35, +0.30)`$ and drift centers $`\mu_{z,d} = (-0.95, 0.00, +0.95)`$:

```math
\pi_t(j) = \sum_{i=0}^{2} \alpha_{t-1}(i)\,A_{ij}, \qquad \ell_t(j) = \ln\mathcal{N}(z_{d,t}; \mu_{z,d,j}, \sigma_{z,d,j}) + 0.35\,\ln\mathcal{N}(z_{g,t}; \mu_{z,g,j}, \sigma_{z,g,j}), \tag{4}
```

```math
\alpha_t(j) = \frac{\pi_t(j)\exp(\ell_t(j))}{\sum_{m=0}^{2} \pi_t(m)\exp(\ell_t(m))}. \tag{5}
```

Acute crash-tail split when $`z_{d,t} \lt -1.10 \land \big(r_t / \hat{\sigma}_{r,t-1} \lt -2.50 \lor (z_{d,t} \lt -2.20 \land z_{g,t} \gt 1.0)\big)`$:

```math
s_{\text{crash},t} = \text{clip}\!\left(\sigma\!\big(-2.50 - \min(z_{r,t}, z_{d,t}) + 0.35\max(0, z_{g,t} - 1.25)\big),\; 0.02,\; 0.80\right), \tag{6}
```

```math
p_{\text{CRASH},t} = \alpha_t(0)\,s_{\text{crash},t}, \qquad p_{\text{BEAR},t} = \alpha_t(0)\,(1 - s_{\text{crash},t}), \qquad \text{conf}_t = \max(0.05, 1 - H_{\text{norm}}(\alpha_t)). \tag{7}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\alpha_t(j)`$ | `self._alpha[j]` | Causal forward-filtered probability of latent state $`j`$ |
| $`A_{ij}`$ | `cfg.transition_matrix` | Row-stochastic $`3\times 3`$ Markov transition matrix |
| $`z_{d,t}, z_{g,t}`$ | `z_drift`, `z_range` | Volatility-standardized EWMA drift and log-range observations |
| $`s_{\text{crash},t}`$ | `crash_share` | Acute downside range-expansion share partitioned from `BEAR` |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Bourghelle, Jawadi & Rozin (2022) — *Do Collective Emotions Drive Bitcoin Volatility? A Triple Regime-Switching Vector Approach* (`JEBO`, DOI: `10.1016/j.jebo.2022.01.026`)
2. Blake, Gandhi & Jakkula (2025) — *Improving S&P 500 Volatility Forecasting through Regime-Switching Methods* (`arXiv:2510.03236`)
3. Klaassen (2002) — *Improving GARCH Volatility Forecasts with Regime-Switching GARCH* (`Empirical Economics`, DOI: `10.1007/s001810100100`)
4. Hamilton, J. D. (1989). "A new approach to the economic analysis of nonstationary time series and the business cycle." *Econometrica*, 57(2), 357–384. DOI: `10.2307/1912559`.
5. Rabiner, L. R. (1989). "A tutorial on hidden Markov models and selected applications in speech recognition." *Proceedings of the IEEE*, 77(2), 257–286. DOI: `10.1109/5.18626`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hades,
  author      = {{Black Candle Research}},
  title       = {Hades: Causal Forward-Filtered 2D Gaussian HMM},
  institution = {Black Candle Research},
  number      = {BCR-WP-061},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/forward-gaussian-hmm-2d-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-060 Theia](./f603-vol-skew-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-062 Nemesis →](./h-disc-c3-range-semivol-v1.md)
