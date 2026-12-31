[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Nyx.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/phase-4-regime-hmm-har-harq/)

# BCR-WP-203 · Nyx

**Phase 4 — Scanner HMM Regime Filter & Causal HAR / HARQ / Yang–Zhang Volatility Engines**

*Nyx — The Latent-Regime and HARQ Variance Seer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-203` |
| **Designation** | **Nyx** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Phase 2 (regime_engine: 1.0, heston_stochastic_volatility: 1.0-PATCH221) & Phase 11 (4.2.1-PATCH001) |
| **Formal Equations** | 11 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Nyx.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/phase-4-regime-hmm-har-harq/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This engine family implements Black Candle's **probabilistic regime classification** and **realized-variance forecasting** stack:

1. **5-State Diagonal-Gaussian Sticky-Prior HMM :** Self-contained NumPy Baum–Welch EM + Viterbi decoder + strictly causal forward-filtered marginal estimator over a 5-feature cross-sectional equal-weight market state vector `[ret_1, ret_5, realized_vol, trend, drawdown]`. Supports multi-horizon blending (`fast: 0.25`, `base: 0.45`, `slow: 0.30`) and enforces a hard `fit_cutoff` training-prefix freeze for historical/backtest evaluation (`purpose != "live"`).
2. **Institutional Regime & GARCH Adapters (`institutional/`):** Wraps `hmmlearn.GaussianHMM` (with strict EM monotonicity verification and forward-only filtering) and `arch.arch_model` Student-$`t`$ GARCH$`(1,1)`$, degrading cleanly to deterministic Gaussian quantile classification or $`\lambda = 0.94`$ EWMA volatility on non-convergence.
3. **Causal HAR / HARQ / Yang–Zhang Volatility Forecast Stack :**
4. Computes daily OHLC variance proxies (**Yang–Zhang 2000**, **Parkinson**, **Garman–Klass**, **Rogers–Satchell**) without synthesizing quarticity.
5. Computes intraday session **Realized Variance (`RV`)**, **Realized Quarticity (`RQ`)**, signed **Semivariances** (`RS-`, `RS+`), **Bipower Variation (`BV`)**, **Tripower Quarticity (`TQ`)**, and **Barndorff-Nielsen–Shephard (BNS) jump test** on explicitly bounded, equally spaced sessions.
6. Fits direct-$`h`$-horizon **HAR**, **HARQ** (admitted *only* with measured intraday `RQ`), **log-HAR** (Duan smearing or Gaussian half-variance retransformation), **HAR-RS** (semivariance decomposition), and **HAR-CJN** (continuous/jump/overnight/intraday-gap decomposition), paired with **Newey–West Bartlett HAC** coefficient inference and a mandatory expanding causal **ML-vs-HAR/HARQ** holdout gate requiring simultaneous MSE *and* QLIKE improvement.

## 2. Algorithm Specification

### Registered Contracts

- **`regime_engine` Outputs:** `extras/regime_engine.{csv,html}`, `extras/hmm_regime.{csv,html}`, `extras/hmm_regime_multi.csv`, `extras/hmm_regime_dashboard.html`.
- **HMM 5-State Taxonomy & Gate Rules :**
- States: `BULL`, `CHOP`, `BEAR`, `HIGH_VOL`, `CRASH_RISK` (with 3-state compatibility map `TRENDING`, `MEAN_REVERTING`, `VOLATILE`).
- `HMMRegimeConfig`: `n_states=5`, `max_iter=32`, `min_obs=80`, `vol_window=20`, `trend_fast=20`, `trend_slow=80`, `covariance_floor=1e-4`, `sticky_prior=0.12`.
- Multi-horizon configs: `fast` (`vol=10, trend=10/40, sticky=0.70×`), `base` (`20, 20/80, 1.0×`), `slow` (`40, 50/160, 1.35×`), combined with weights `(0.25, 0.45, 0.30)`.
- Risk Gate (`_gate_and_mult`): Let $`p_{\text{on}} = p_{\text{BULL}} + 0.35\,p_{\text{CHOP}}`$ and $`p_{\text{off}} = p_{\text{BEAR}} + p_{\text{HV}} + 1.35\,p_{\text{CRASH}}`$:
- `BLOCK` ($`\times 0.35`$) if $`p_{\text{CRASH}} \ge 0.35`$ or $`p_{\text{off}} \ge 0.72`$;
- `REDUCE` ($`\times 0.65`$) if $`p_{\text{HV}} \ge 0.45`$ or $`p_{\text{BEAR}} \ge 0.45`$ or $`p_{\text{off}} \ge 0.50`$;
- `ALLOW` ($`\times 1.05`$) if $`p_{\text{BULL}} \ge 0.45`$ or $`p_{\text{on}} \ge 0.55`$;
- else `REDUCE` ($`\times 0.85`$).
- **HAR / HARQ Guardrails :**
- `asof` must carry an explicit timezone (converted to UTC); rows after `asof` are dropped before any computation.
- `HARQ` raises `ValueError("harq_requires_measured_intraday_quarticity")` if called on daily OHLC Yang–Zhang proxies.
- `compare_ml_volatility` approves an ML forecaster **only** if it beats *every* available baseline (HAR, and HARQ when intraday RQ exists) on **both** MSE and QLIKE across an expanding causal holdout.

## 3. Mathematical Formulation

### 3.1 Diagonal-Gaussian Sticky-Prior HMM

For standardized $`d = 5`$ market features $`z_t = (x_t - \mu)/\sigma \in \mathbb{R}^5`$ and $`K \le 5`$ latent states with diagonal Gaussian emissions:

```math
\log b_k(z_t) = -\frac{1}{2} \sum_{j=1}^5 \left[\frac{(z_{t,j} - \mu_{k,j})^2}{\sigma_{k,j}^2} + \ln(2\pi \sigma_{k,j}^2)\right]. \tag{1}
```

Log-space forward and backward recursions prevent underflow:

```math
\alpha_t(k) = \log b_k(z_t) + \operatorname{logsumexp}_{i=1}^K \big(\alpha_{t-1}(i) + \log A_{i,k}\big), \qquad \beta_t(i) = \operatorname{logsumexp}_{k=1}^K \big(\log A_{i,k} + \log b_k(z_{t+1}) + \beta_{t+1}(k)\big). \tag{2}
```

Baum–Welch M-step updates apply a diagonal sticky Dirichlet-like pseudocount $`\kappa = \texttt{sticky\_prior} = 0.12`$ and covariance floor $`\epsilon_{\text{cov}} = 10^{-4}`$:

```math
\gamma_t(k) = \frac{\exp(\alpha_t(k) + \beta_t(k) - \ell)}{\sum_j \exp(\alpha_t(j) + \beta_t(j) - \ell)}, \qquad A_{i,k} = \frac{\sum_{t=1}^{T-1}\xi_t(i,k) + \kappa \mathbf{1}_{i=k} + 10^{-6}}{\sum_{k'} \big(\sum_{t=1}^{T-1}\xi_t(i,k') + \kappa \mathbf{1}_{i=k'} + 10^{-6}\big)}, \tag{3}
```

```math
\mu_k = \frac{\sum_{t=1}^T \gamma_t(k) z_t}{\sum_{t=1}^T \gamma_t(k)}, \qquad \sigma_{k,j}^2 = \max\!\left(\frac{\sum_{t=1}^T \gamma_t(k)(z_{t,j} - \mu_{k,j})^2}{\sum_{t=1}^T \gamma_t(k)},\; \epsilon_{\text{cov}}\right). \tag{4}
```

**Causal Forward-Filtered Marginals:** Risk diagnostics consume strictly forward-only marginals rather than smoothed $`\gamma_t`$:

```math
p^{\text{filt}}_t(k) = \exp\!\big(\alpha_t(k) - \operatorname{logsumexp}_j \alpha_t(j)\big). \tag{5}
```

A final E-step is run *after* the last M-step so returned likelihoods and posteriors correspond to the exact final parameter vector.

### 3.2 Daily OHLC Variance Proxies (`yang_zhang_daily_proxy`)

Over a trailing $`n`$-session window ($`n = 20`$), with $`o_t = \ln(O_t/C_{t-1})`$, $`c_t = \ln(C_t/O_t)`$, $`u_t = \ln(H_t/O_t)`$, $`d_t = \ln(L_t/O_t)`$, $`r_t = \ln(H_t/L_t)`$:

- **Rogers–Satchell:** $`\hat{\sigma}_{\mathrm{RS},t}^2 = \frac{1}{n}\sum_{j=0}^{n-1}\big[\ln(H_{t-j}/O_{t-j})\ln(H_{t-j}/C_{t-j}) + \ln(L_{t-j}/O_{t-j})\ln(L_{t-j}/C_{t-j})\big]`$
- **Yang–Zhang (2000):** With minimum-variance weight $`k = \dfrac{0.34}{1.34 + \frac{n+1}{n-1}}`$,

```math
\hat{\sigma}_{\mathrm{YZ},t}^2 = s_o^2 + k\, s_c^2 + (1 - k)\,\hat{\sigma}_{\mathrm{RS},t}^2, \tag{6}
```

where $`s_o^2, s_c^2`$ use unbiased sample denominator $`n - 1`$.

- **Parkinson & Garman–Klass:** $`\hat{\sigma}_{\mathrm{PK}}^2 = \overline{r^2}/(4\ln 2)`$, $`\hat{\sigma}_{\mathrm{GK}}^2 = \overline{0.5 r^2 - (2\ln 2 - 1) c^2}`$.

### 3.3 Intraday Realized Measures & BNS Jump Test

For $`m`$ equally spaced within-session log-returns $`r_1, \dots, r_m`$, $`\mu_p = \mathbb{E}[\vert Z\vert ^p] = 2^{p/2}\Gamma\!\big(\frac{p+1}{2}\big)/\sqrt{\pi}`$:

```math
\mathrm{RV}_t = \sum_{i=1}^m r_i^2, \qquad \mathrm{RQ}_t = \frac{m}{3}\sum_{i=1}^m r_i^4, \qquad \mathrm{RS}_t^- = \sum_{r_i < 0} r_i^2, \qquad \mathrm{RS}_t^+ = \sum_{r_i > 0} r_i^2, \tag{7}
```

```math
\mathrm{BV}_t = \frac{m}{m-1}\,\mu_1^{-2}\sum_{i=2}^m |r_i||r_{i-1}|, \qquad \mathrm{TQ}_t = \frac{m^2}{m-2}\,\mu_{4/3}^{-3}\sum_{i=3}^m |r_i|^{4/3}|r_{i-1}|^{4/3}|r_{i-2}|^{4/3}. \tag{8}
```

The one-sided Andersen–Bollerslev–Diebold (2007) / BNS ratio test statistic (with $`\vartheta = \frac{\pi^2}{4} + \pi - 5`$) is:

```math
Z_{\mathrm{BNS},t} = \frac{\sqrt{m}\,(1 - \mathrm{BV}_t / \mathrm{RV}_t)}{\sqrt{\vartheta \cdot \max\!\big(1,\; \mathrm{TQ}_t / \mathrm{BV}_t^2\big)}}, \qquad J_t = \max(\mathrm{RV}_t - \mathrm{BV}_t, 0)\,\mathbf{1}_{\{Z_{\mathrm{BNS},t} > \Phi^{-1}(1-\alpha)\}}. \tag{9}
```

### 3.4 Causal Direct-$`h`$ HAR, HARQ, Log-HAR, HAR-RS & QLIKE Gate (`forecast_har`)

Let $`\overline{V}_{t,h} = \frac{1}{h}\sum_{j=1}^h V_{t+j}`$ be the future $`h`$-session mean daily variance, and $`V_t^{(w)} = \frac{1}{5}\sum_{j=0}^4 V_{t-j}`$, $`V_t^{(m)} = \frac{1}{22}\sum_{j=0}^{21} V_{t-j}`$:

- **Level HAR (Corsi 2009):** $`\widehat{\overline{V}}_{t,h} = \beta_0 + \beta_d V_t + \beta_w V_t^{(w)} + \beta_m V_t^{(m)}`$.
- **HARQ (Bollerslev, Patton & Quaedvlieg 2016):** Adds quarticity attenuation term $`\beta_q V_t \sqrt{\mathrm{RQ}_t}`$ (admitted *only* for measured intraday `RQ`):

```math
\widehat{\overline{V}}_{t,h} = \beta_0 + \big(\beta_d + \beta_q \sqrt{\mathrm{RQ}_t}\big) V_t + \beta_w V_t^{(w)} + \beta_m V_t^{(m)}. \tag{10}
```

- **HAR-RS (Patton & Sheppard 2015):** Replaces $`V_t`$ with $`(\mathrm{RS}_t^-, \mathrm{RS}_t^+)`$.
- **Log-HAR:** Regresses $`\ln \overline{V}_{t,h}`$ on $`(\ln V_t, \ln V_t^{(w)}, \ln V_t^{(m)})`$ and retransforms via either **Duan smearing** $`\widehat{\overline{V}}_{t,h} = \exp(\hat{y}_t)\cdot \frac{1}{N}\sum_{i=1}^N e^{\hat{e}_i}`$ or **Gaussian** $`\exp(\hat{y}_t + \frac{1}{2} s_{\hat{e}}^2)`$.
- **Newey–West Bartlett HAC (`har_hac_inference`):** Bandwidth $`L_{\text{eff}} = \max\!\big(\lfloor 4(n/100)^{2/9}\rfloor,\; h - 1\big)`$, kernel $`w_\ell = 1 - \frac{\ell}{L_{\text{eff}}+1}`$, small-sample factor $`\frac{n}{n-k}`$.
- **Patton (2011) QLIKE Loss:**

```math
\mathrm{QLIKE}(a, f) = \frac{1}{M}\sum_{j=1}^M \left(\frac{a_j}{f_j} - \ln\!\frac{a_j}{f_j} - 1\right). \tag{11}
```

## 5. Governance & Research Firewall

- **Status:** Production Extension (live + frozen-prefix OOS filter; causal HAR/HARQ/HAR-RS/log-HAR/HAR-CJN + mandatory ML holdout gate)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007). *Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility*. Local PDF: `S20-roughing-it-up-including-jump-components-in-the-measurement-modeling-and-forecasting-of-re.pdf`.
2. Barndorff-Nielsen, O. E., & Shephard, N. (2004). *Power and Bipower Variation with Stochastic Volatility and Jumps*. Local PDF: `S21-power-and-bipower-variation-with-stochastic-volatility-and-jumps.pdf`.
3. Patton, A. J. (2011). *Volatility Forecast Comparison Using Imperfect Volatility Proxies*. Local PDF: `S28-volatility-forecast-comparison-using-imperfect-volatility-proxies.pdf`.
4. Barndorff-Nielsen, O. E., Hansen, P. R., Lunde, A., & Shephard, N. (2008). *Multivariate Realised Kernels*. Local PDF: `barndorff-nielsen-hansen-lunde-shephard-multivariate-realised-kernels-2008.pdf`.
5. Moreira, A., & Muir, T. (2017). *Volatility-Managed Portfolios*. Local PDF: `x10-volatility-managed-portfolios.pdf`.
6. Gatheral, J., Jaisson, T., & Rosenbaum, M. (2018). *Volatility is Rough*. Local PDF: `S13_volatility-is-rough.pdf`.
7. Corsi, F. (2009). *A Simple Approximate Long-Memory Model of Realized Volatility*. Journal of Financial Econometrics 7(2), 174–196. DOI: `10.1093/jjfinec/nbp001`.
8. Bollerslev, T., Patton, A. J., & Quaedvlieg, R. (2016). *Exploiting the Errors: A Simple Approach for Improved Volatility Forecasting* (HARQ). Journal of Econometrics 192(1), 1–18. DOI: `10.1016/j.jeconom.2015.10.007`.
9. Patton, A. J., & Sheppard, K. (2015). *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility* (HAR-RS). Review of Economics and Statistics 97(3), 683–697. DOI: `10.1162/REST_a_00503`.
10. Yang, D., & Zhang, Q. (2000). *Drift-Independent Volatility Estimation Based on High, Low, Open, and Close Prices*. Journal of Business 73(3), 477–492. DOI: `10.1086/209650`.
11. Hamilton, J. D. (1989). *A New Approach to the Economic Analysis of Nonstationary Time Series and the Business Cycle*. Econometrica 57(2), 357–384. DOI: `10.2307/1912559`.
12. Rabiner, L. R. (1989). *A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition*. Proc. IEEE 77(2), 257–286. DOI: `10.1109/5.18626`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026nyx,
  author      = {{Black Candle Research}},
  title       = {Nyx: Phase 4 — Scanner HMM Regime Filter \& Causal HAR / HARQ / Yang–Zhang Volatility Engines},
  institution = {Black Candle Research},
  number      = {BCR-WP-203},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/phase-4-regime-hmm-har-harq/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-202 Sibyl](./phase-3-wyckoff-and-detector-overlays.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-204 Triton →](./phase-5-microstructure-ofi-vpin-agk.md)
