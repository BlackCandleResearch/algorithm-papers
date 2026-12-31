[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Euterpe.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/phase-1-signal-decomposition-mssa/)

# BCR-WP-200 · Euterpe

**Phase 1 — Signal Decomposition, Causal M-SSA, Ehlers DSP & Change-Point Engines**

*Euterpe — The Spectral M-SSA Signal Decomposer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-200` |
| **Designation** | **Euterpe** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Phase 1 (foundation, payload 2.1-PATCH253, orchestrator syswiz_ext.phase1_signal_stack_ops) |
| **Formal Equations** | 17 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Euterpe.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/phase-1-signal-decomposition-mssa/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Phase 1 provides the canonical low-level signal-processing foundation of the Black Candle Market Scanner (`phase1_signal_stack`). Its spectral, filtering, and structural-break layer comprises three tightly coupled mathematical subsystems:

1. **Causal Multivariate Smooth Sign Accuracy (, `wildi_2026_causal_mssa`):** Implements Marc Wildi (2026), *The Accuracy Smoothness Dilemma in Prediction: a Novel Multivariate M-SSA Forecast Approach* (`arXiv:2602.13722v1`). Critically, **M-SSA here is Multivariate Smooth Sign Accuracy** — a closed-form, strictly causal time-domain optimization over stationary Wold innovations subject to an explicit Rice zero-crossing **Holding-Time (`HT`)** smoothness constraint — **not** two-sided trajectory-matrix / SVD Singular Spectrum Analysis.
2. **Ehlers Digital Signal Processing & Compression Stack :** Implements causal recursive 2-pole SuperSmoother, high-pass + SuperSmoother Roofing Filter, bounded Fisher Transform, Cyber Cycle oscillator, Hilbert-transform adaptive MAMA/FAMA + dominant cycle estimator, Connors RSI, and 3-tier Bollinger-inside-Keltner Squeeze Pro with OLS linear-regression endpoint momentum.
3. **Causal Online CUSUM Change-Point Detector :** Standardizes log-returns against lagged EWMA mean and volatility (`shift(1)`) and runs a two-sided Page CUSUM reset filter alongside fast-vs-slow mean-shift and volatility-ratio regime break diagnostics.

## 2. Algorithm Specification

### Registered Contract (`phase1_signal_stack`)

- **Required Inputs:** `leaderboard.csv` or `candidates.csv`, state OHLCV history.
- **Optional Inputs:** Sector/group classification, benchmark symbol, `backtest_summary.csv`.
- **Key Outputs:** `extras/phase1_signal_stack.{csv,json,html}`, `extras/phase1_dsp_signals.csv`, `extras/phase1_change_points.csv`, `extras/phase1_indicator_breadth.csv`, `extras/phase1_smc_structures.csv`, `extras/phase1_vwap.csv`, `extras/phase1_foundation_contract.json`.
- **Skip / Failure Modes:** Emits an honest empty receipt if no valid OHLCV frames exist; failure modes `schema_mismatch`, `insufficient_history`, `artifact_missing`, `timeout_hard`.

## 3. Mathematical Formulation

### 3.1 Wildi (2026) Causal M-SSA Optimization

Let stationary zero-mean multivariate observations $`x_t \in \mathbb{R}^n`$ have causal Wold representation $`x_t = \sum_{k=0}^\infty \Xi_k \varepsilon_{t-k}`$ with $`\mathbb{E}[\varepsilon_t \varepsilon_t^\top] = \Sigma \succ 0`$ and $`\Xi_0 = I_n`$. A finite-length-$`L`$ innovation-domain filter $`y_t = \sum_{k=0}^{L-1} u_k^\top \varepsilon_{t-k}`$ with $`U = [u_0, \dots, u_{L-1}] \in \mathbb{R}^{n \times L}`$ approximates a target $`z_{t+\delta}`$ whose projected innovation weights are $`G = [\gamma_{\delta,0}, \dots, \gamma_{\delta,L-1}] \in \mathbb{R}^{n \times L}`$ (for direct $`\delta`$-step forecasting of component $`i`$, $`G_{j,k} = (\Xi_{k+\delta})_{i,j}`$).

Define the $`L \times L`$ tridiagonal lag-1 autocovariance matrix $`M`$:

```math
M_{r,s} = \begin{cases} \frac{1}{2}, & |r-s| = 1, \\ 0, & \text{otherwise.} \end{cases} \tag{1}
```

By Anderson (1975) / Wildi (2026) Proposition 1, $`M`$ has exact closed-form eigenpairs for $`k, m \in \{1, \dots, L\}`$:

```math
\omega_k = \frac{k\pi}{L+1}, \qquad \lambda_k = \cos(\omega_k), \qquad v_{m,k} = \sqrt{\frac{2}{L+1}} \sin(m \omega_k), \tag{2}
```

implying the sharp feasibility bound on lag-1 autocorrelation $`\rho_1(y_t)`$:

```math
|\rho_1| \le \rho_{\max}(L) = \lambda_1 = \cos\!\left(\frac{\pi}{L+1}\right). \tag{3}
```

Under Gaussian innovations, Rice's formula links expected zero-crossing holding time $`\mathrm{HT}`$ and $`\rho_1`$ bijectively:

```math
\mathrm{HT}(\rho_1) = \frac{\pi}{\arccos(\rho_1)}, \qquad \rho_1(\mathrm{HT}) = \cos\!\left(\frac{\pi}{\mathrm{HT}}\right), \qquad \mathrm{HT} \in (1, L+1]. \tag{4}
```

**M-SSA Primal Problem (Wildi Eqs. 8 & 10):**

```math
\max_{U \in \mathbb{R}^{n \times L}} \;\operatorname{tr}\!\big(G^\top \Sigma U\big) \quad \text{s.t.} \quad \operatorname{tr}\!\big(U^\top \Sigma U\big) = 1, \quad \operatorname{tr}\!\big(U^\top \Sigma U M\big) = \rho_1^\star. \tag{5}
```

Let $`\Sigma = V_\Sigma \operatorname{diag}(\tilde{\sigma}_1, \dots, \tilde{\sigma}_n) V_\Sigma^\top`$ and project $`G`$ onto the joint eigenbasis $`W = V_\Sigma^\top G V_M \in \mathbb{R}^{n \times L}`$, with spectral energy per mode $`\tilde{w}_k^2 = \sum_{j=1}^n \tilde{\sigma}_j W_{j,k}^2`$. The unconstrained finite-lag MSE filter has lag-1 ACF:

```math
\rho_{\mathrm{MSE}} = \frac{\sum_{k=1}^L \lambda_k \tilde{w}_k^2}{\sum_{k=1}^L \tilde{w}_k^2}. \tag{6}
```

For interior targets $`\rho_1^\star \neq \rho_{\mathrm{MSE}}`$ within spectral support $`(\lambda_{\mathrm{eff},\min}, \lambda_{\mathrm{eff},\max})`$, Theorem 1 gives the global optimum via a unique Lagrange multiplier $`\nu^\star`$ with $`\vert \nu^\star\vert \gt 2\lambda_{\mathrm{eff}}`$:

```math
\rho(\nu) = \frac{\sum_{k \in \mathcal{S}} \lambda_k \tilde{w}_k^2 / (2\lambda_k - \nu)^2}{\sum_{k \in \mathcal{S}} \tilde{w}_k^2 / (2\lambda_k - \nu)^2} = \rho_1^\star, \tag{7}
```

solved strictly monotonically by scale-invariant bisection on $`\nu \gt 2\lambda_{\mathrm{eff},\max}`$ (smoothing) or $`\nu \lt 2\lambda_{\mathrm{eff},\min}`$ (unsmoothing), yielding optimal innovation taps:

```math
U^\star \propto -\operatorname{sgn}(\nu^\star)\, (G V_M)\, \operatorname{diag}\!\left(\frac{\mathbf{1}_{k \in \mathcal{S}}}{2\lambda_k - \nu^\star}\right) V_M^\top, \tag{8}
```

normalized to $`\operatorname{tr}((U^\star)^\top \Sigma U^\star) = 1`$ (or scaled by $`\operatorname{tr}(G^\top \Sigma U^\star)`$ in `mse_scale` mode).

**Exact Zero-Truncation Observable FIR Map for Causal $`\mathrm{VAR}(p)`$:** Given a ridge-stabilized causal $`\mathrm{VAR}(p)`$ fit $`\varepsilon_t = (x_t - \mu) - \sum_{m=1}^p A_m (x_{t-m} - \mu)`$ (with companion spectral radius shrunk to $`\le r_{\max} = 0.985`$ via $`A_m \leftarrow (r_{\max}/r)^m A_m`$), applying $`u_0, \dots, u_{L-1}`$ to $`\varepsilon_t, \dots, \varepsilon_{t-L+1}`$ is algebraically identical to the exact $`(L+p)`$-tap observable FIR filter:

```math
y_t = \sum_{r=0}^{L+p-1} h_r^\top (x_{t-r} - \mu), \qquad h_r = u_r \mathbf{1}_{r < L} - \sum_{m=1}^{\min(p,r)} A_m^\top u_{r-m} \mathbf{1}_{r-m < L}. \tag{9}
```

For general MA/Wold models, Eq. (9) recursive deconvolution recovers $`b_k^\top = \big(u_k^\top - \sum_{m=0}^{k-1} b_m^\top \Xi_{k-m}\big)\Xi_0^{-1}`$.

### 3.2 Ehlers DSP & Squeeze Pro

- **2-Pole Recursive SuperSmoother** (period $`P \ge 3`$):

```math
a_1 = e^{-\sqrt{2}\pi/P}, \quad c_2 = 2 a_1 \cos\!\left(\frac{\sqrt{2}\pi}{P}\right), \quad c_3 = -a_1^2, \quad c_1 = 1 - c_2 - c_3, \tag{10}
```

```math
s_t = c_1 \frac{x_t + x_{t-1}}{2} + c_2 s_{t-1} + c_3 s_{t-2}. \tag{11}
```

- **Roofing Filter:** 1-pole high-pass with $`\alpha_1 = (\cos\theta + \sin\theta - 1)/\cos\theta`$ ($`\theta = \sqrt{2}\pi/P_{\mathrm{hp}}`$), $`h_t = \frac{1+\alpha_1}{2}(x_t - x_{t-1}) + \alpha_1 h_{t-1}`$, cascaded into the SuperSmoother.
- **Fisher Transform:** Min-max normalize mid-price $`m_t = (H_t+L_t)/2`$ onto $`[-1, 1]`$, smooth $`r_t = \operatorname{clip}(0.33 \tilde{m}_t + 0.67 r_{t-1}, -0.999, 0.999)`$, then

```math
F_t = \frac{1}{2}\ln\!\left(\frac{1+r_t}{1-r_t}\right) + \frac{1}{2} F_{t-1}. \tag{12}
```

- **Cyber Cycle:** On 4-bar WMA $`w_t`$, with $`c = (1 - \alpha/2)^2`$:

```math
C_t = c(w_t - 2 w_{t-1} + w_{t-2}) + 2(1-\alpha) C_{t-1} - (1-\alpha)^2 C_{t-2}. \tag{13}
```

- **MAMA / FAMA:** 4-bar WMA $`\to`$ Hilbert quadrature $`(I_1, Q_1) \to`$ homodyne discriminator $`(\mathrm{Re}, \mathrm{Im}) \to`$ clamped dominant period $`T_t \in [6, 50] \to`$ phase-rate adaptive $`\alpha_t = \operatorname{clip}(\text{fast}/\max(\Delta\phi_t, 1), \text{slow}, \text{fast})`$:

```math
\mathrm{MAMA}_t = \alpha_t m_t + (1-\alpha_t)\mathrm{MAMA}_{t-1}, \qquad \mathrm{FAMA}_t = \frac{\alpha_t}{2}\mathrm{MAMA}_t + \left(1 - \frac{\alpha_t}{2}\right)\mathrm{FAMA}_{t-1}. \tag{14}
```

- **Connors RSI & Squeeze Pro:** $`\mathrm{CRSI}_t = \frac{1}{3}\big(\mathrm{RSI}(C) + \mathrm{RSI}(\text{streak}) + \mathrm{PctRank}(\Delta C/C)\big)`$. Squeeze Pro classifies Bollinger Bands inside Keltner Channels at 3 ATR multipliers (`kc_low`, `kc_mid`, `kc_high`) and computes OLS linear-regression endpoint momentum of $`C_t - \frac{1}{2}\big(\frac{H_{\max}+L_{\min}}{2} + \mathrm{SMA}(C)\big)`$.
- **Composite DSP Score:**

```math
\text{dsp\_score} = \operatorname{clip}\!\left(0.55\, S_{\text{trend}} + 0.20\, \frac{|\mathrm{CRSI} - 50|}{50} + 0.25\, S_{\text{comp}},\, 0,\, 1\right). \tag{15}
```

### 3.3 Online CUSUM Change-Point Detector

On log-returns $`r_t = \ln(C_t / C_{t-1})`$, compute strictly lagged EWMA moments $`\hat{\mu}_{t-1}, \hat{\sigma}_{t-1}`$ and clipped standardized innovation $`z_t = \operatorname{clip}((r_t - \hat{\mu}_{t-1})/\hat{\sigma}_{t-1}, -8, 8)`$:

```math
S_t^+ = \max\!\big(0,\; S_{t-1}^+ + z_t - k\big), \qquad S_t^- = \min\!\big(0,\; S_{t-1}^- + z_t + k\big), \tag{16}
```

emitting a reset event (`direction = +1` if $`S_t^+ \ge h`$, `-1` if $`S_t^- \le -h`$, resetting $`S_t^+ = S_t^- = 0`$). Combined with fast/slow rolling mean shift $`\Delta\mu_t = (\bar{r}_{\text{fast}} - \bar{r}_{\text{slow}})/\sigma_{\text{slow}}`$ and volatility ratio $`R_{\sigma,t} = \sigma_{\text{fast}}/\sigma_{\text{slow}}`$:

```math
\text{change\_score}_t = \operatorname{clip}\!\left(0.55\,\frac{\min(|\Delta\mu_t|, 4)}{4} + 0.30\,\frac{\min(|R_{\sigma,t}-1|, 2)}{2} + 0.15\,\mathbf{1}_{\text{event},t},\, 0,\, 1\right). \tag{17}
```

## 5. Governance & Research Firewall

- **Status:** Production Foundation (dsp_engine, change_point_engine active by default; MSSAConfig.enabled = False opt-in so production DSP outputs stay byte-identical unless enabled)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Wildi, M. (2026). *The Accuracy Smoothness Dilemma in Prediction: a Novel Multivariate M-SSA Forecast Approach* (`arXiv:2602.13722v1`). Local PDF: `wildi-accuracy-smoothness-mssa-2026.pdf`.
2. Quartier-la-Tente, A. (2024). *Real-time trend-cycle estimation: benefit of the use of asymmetric filters to detect turning points*. Local PDF: `quartier-la-tente-filtres-asymetriques-tendance-cycle-2024.pdf`.
3. Bruder, B., Dao, T.-L., Richard, J.-C., & Roncalli, T. (2011). *Trend Filtering Methods for Momentum Strategies*. Local PDF: `bruder-dao-richard-roncalli-trend-filtering-momentum-2011.pdf`.
4. Kim, S.-J., Koh, K., Boyd, S., & Gorinevsky, D. (2009). *$`\ell_1`$ Trend Filtering*. SIAM Review 51(2), 339–360. DOI: `10.1137/070690274`. Local PDF: `kim-koh-boyd-gorinevsky-l1-trend-filtering-2009.pdf`.
5. Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011). *Third-Order Asymptotic Optimality of the Generalized Shiryaev-Roberts Changepoint Detection Procedures*. DOI: `10.1137/s0040585x97985534`. Local PDF: `tartakovsky-pollak-polunchenko-gsr-optimality-2011.pdf`.
6. Frick, K., Munk, A., & Sieling, H. (2014). *Multiscale Change Point Inference*. JRSS-B 76(3), 495–580. DOI: `10.1111/rssb.12047`. Local PDF: `frick-multiscale-change-point-inference-2014.pdf`.
7. Adams, R. P., & MacKay, D. J. C. (2007). *Bayesian Online Changepoint Detection* (`arXiv:0710.3742`). Local PDF: `S14_bayesian-online-changepoint-detection.pdf`.
8. Vautard, R., Yiou, P., & Ghil, M. (1992). *Singular-spectrum analysis: A toolkit for short, noisy chaotic signals* (contrasted with Wildi M-SSA). DOI: `10.1016/0167-2789(92)90103-t`. Local PDF: `vautard-singular-spectrum-analysis-toolkit-short-noisy-chaotic-1992.pdf`.
9. Ehlers, J. F. (2001). *Rocket Science for Traders: Digital Signal Processing Applications*. Wiley. (MAMA/FAMA, Hilbert Discriminator, Fisher Transform).
10. Ehlers, J. F. (2013). *Cycle Analytics for Traders*. Wiley. (2-Pole SuperSmoother, Roofing Filter).
11. Page, E. S. (1954). *Continuous Inspection Schemes*. Biometrika 41(1/2), 100–115. DOI: `10.1093/biomet/41.1-2.100`.
12. Rice, S. O. (1945). *Mathematical Analysis of Random Noise*. Bell System Technical Journal 24(1), 46–156. DOI: `10.1002/j.1538-7305.1945.tb00453.x`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026euterpe,
  author      = {{Black Candle Research}},
  title       = {Euterpe: Phase 1 — Signal Decomposition, Causal M-SSA, Ehlers DSP \& Change-Point Engines},
  institution = {Black Candle Research},
  number      = {BCR-WP-200},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/phase-1-signal-decomposition-mssa/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-199 Aeacus](./indicator-engine-and-governance.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-201 Ananke →](./phase-2-stat-arb-kalman-ou-johansen.md)
