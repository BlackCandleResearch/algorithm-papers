[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Tisiphone.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round5-i-bivariate-hawkes-crash-throttle/)

# BCR-WP-113 · Tisiphone

**Round 5 Family I — 5m Self-Exciting Bivariate Hawkes Jump-Process Crash Throttle**

*Tisiphone — The Self-Exciting Crash-Aftershock Throttle*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-113` |
| **Designation** | **Tisiphone** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Continuous 5-minute negative jump arrival point process across BTC & ETH feeding 4-hour Native P150 entry throttling |
| **Universe** | Joint BTC/USD & ETH/USD 5-minute jump arrivals driving spot BTC/USD (primary) and ETH/USD (frozen) P150 throttling |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Tisiphone.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round5-i-bivariate-hawkes-crash-throttle/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Continuous variance filters (`RV60`, `EWMA94`, `HAR-RS`) treat smooth diffusion identically to cascading liquidation crashes. In contrast, **Hawkes (1971) mutually exciting point processes** model discrete downside jumps as self-exciting and cross-asset-contagious earthquake aftershocks (Aït-Sahalia, Cacho-Diaz & Laeven, 2015; Bacry, Mastromatteo & Muzy, 2015).

Round 5 Family I built an exact $`O(K)`$ bivariate exponential-kernel Hawkes MLE over 5-minute negative jump arrivals in BTC and ETH ($`r_{5\text{m}} \lt -3.5\,\hat{\sigma}_{BV,5\text{m}}`$), yielding a closed-form matrix-exponential forecast of next-24h crash aftershock counts $`\boldsymbol{\Lambda}_{24\text{h}}(t_0)`$:

> *Do 5-minute negative jump arrivals across BTC and ETH exhibit exploitable self- and cross-excitation that predicts next-24h crash clustering better than plain 24h realized volatility (`AUROC >= 0.53`, positive Brier Skill Score) — and can throttling Native P150 entries during elevated Hawkes intensity (`I_P1`) or trimming open positions (`I_S1`) improve `CER_5` and compress 1m drawdown?*

## 2. Algorithm Specification

- **Strictly Causal 5-Minute Negative Jump Arrival Detection (Zero Gap Fabrication):**
- On each asset $`a \in \{\text{BTC}, \text{ETH}\}`$, compute causal rolling 24h (`288` adjacent 5m pairs) bipower volatility $`\hat{\sigma}_{BV,5\text{m}}(u_m)`$.
- Flag a negative jump arrival whenever $`r_{a,m} \lt -k\,\hat{\sigma}_{BV,5\text{m}}(u_m)`$ with frozen threshold $`k = 3.5`$ (Lee & Mykland, 2008).
- **Exact $`O(K)`$ Bivariate Exponential-Kernel Hawkes MLE:**
- Fit $`(\mu_d, \alpha_{d,\text{own}}, \alpha_{d,\text{cross}}, \beta_d)`$ for $`d \in \{1, 2\}`$ via recursive Ogata/Ozaki $`O(K)`$ log-likelihood on strictly prior purged walk-forward folds with left-continuity ($`t_i \lt \tau_k`$) so simultaneous 5m jumps never self-excite instantaneously.
- Enforce strict stationarity on the branching-ratio matrix spectral radius: $`\rho(\mathbf{\Gamma}) \le 0.945 \lt 0.95`$.
- **Closed-Form Next-24h Aftershock Count & Throttle Mapping:**
- Compute closed-form matrix-exponential expected next-24h negative jumps $`\boldsymbol{\Lambda}_{24\text{h}}(t_0)`$ at every 4-hour P150 decision bar.
- `I_P1_HAWKES_P150_THROTTLE`: Smoothly scales down new P150 entry sizes when $`\Lambda_{24\text{h}}(t_0)`$ is elevated above its causal historical quantile.
- `I_S1_HAWKES_THROTTLE_PLUS_TRIM`: Additionally trims open P150 positions during extreme Hawkes aftershock spikes.
- **Stage-1 Gate (`GATE_I_CRASH_FORECAST`) & Comparators (`340` cells):**
- Required `AUROC(Hawkes) > AUROC(Plain 24h RV)` AND `AUROC >= 0.53`, positive Brier Skill Score (BSS), and beating 24h-stale & positive-jump Hawkes placebos.
- Economic comparators: Native P150 and plain-24h-RV throttle `I_C1`.

## 3. Mathematical Formulation

### 3.1 Causal 5-Minute Bipower Volatility & Negative Jump Arrivals

Over strictly adjacent 5m return pairs $`\mathcal{A}_{288}^-(m)`$ prior to slot $`u_m`$:

```math
\hat{\sigma}_{BV,5\text{m}}(u_m) = \sqrt{\max\!\left(\frac{\pi}{2}\cdot\frac{1}{|\mathcal{A}_{288}^-(m)|}\sum_{j \in \mathcal{A}_{288}^-(m)} |r_{a,j}|\,|r_{a,j-1}|,\; 10^{-10}\right)} \tag{1}
```

```math
\text{JumpArrival}_a(u_m) \iff r_{a,m} < -3.5\,\hat{\sigma}_{BV,5\text{m}}(u_m) \tag{2}
```

### 3.2 Bivariate Exponential-Kernel Hawkes Intensity & Stationarity

For dimension $`d \in \{\text{BTC}, \text{ETH}\}`$ and cross dimension $`c \ne d`$:

```math
\lambda_d(t) = \mu_d + \sum_{t_i^{(d)} < t} \alpha_{d,\text{own}}\,e^{-\beta_d(t - t_i^{(d)})} + \sum_{t_j^{(c)} < t} \alpha_{d,\text{cross}}\,e^{-\beta_d(t - t_j^{(c)})} \tag{3}
```

Branching-ratio matrix $`\mathbf{\Gamma}`$ and enforced stationarity constraint:

```math
\mathbf{\Gamma} = \begin{pmatrix} \alpha_{1,\text{own}}/\beta_1 & \alpha_{1,\text{cross}}/\beta_1 \\ \alpha_{2,\text{cross}}/\beta_2 & \alpha_{2,\text{own}}/\beta_2 \end{pmatrix}, \qquad \rho(\mathbf{\Gamma}) \le 0.945 < 0.95 \tag{4}
```

### 3.3 Closed-Form Matrix-Exponential 24-Hour Expected Jump Count

Let $`\mathbf{B} = \operatorname{diag}(\beta_1, \beta_2)`$, $`\mathbf{A} = \mathbf{B}\mathbf{\Gamma}`$, $`\mathbf{M} = \mathbf{B} - \mathbf{A}`$, and stationary intensity vector $`\boldsymbol{\lambda}_\infty = (\mathbf{I} - \mathbf{\Gamma})^{-1}\boldsymbol{\mu}`$. Over horizon $`H = 1.0\text{ day}`$:

```math
\boldsymbol{\Lambda}_{24\text{h}}(t_0) = \mathbb{E}\!\left[\mathbf{N}(t_0 + 24\text{h}) - \mathbf{N}(t_0) \mid \mathcal{F}_{t_0}\right] = H\,\boldsymbol{\lambda}_\infty + \mathbf{M}^{-1}\left(\mathbf{I} - e^{-\mathbf{M} H}\right)\left(\boldsymbol{\lambda}(t_0^+) - \boldsymbol{\lambda}_\infty\right) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\hat{\sigma}_{BV,5\text{m}}(u_m)`$ | Causal rolling 24h 5-minute bipower volatility scale |
| $`k = 3.5`$ | Frozen Lee–Mykland negative jump detection threshold |
| $`\mu_d, \alpha_{d,\text{own}}, \alpha_{d,\text{cross}}, \beta_d`$ | Hawkes baseline intensity, self/cross excitation amplitudes, and exponential decay rate |
| $`\mathbf{\Gamma}, \rho(\mathbf{\Gamma})`$ | $`2 \times 2`$ branching-ratio matrix and its spectral radius ($`\le 0.945`$) |
| $`\boldsymbol{\Lambda}_{24\text{h}}(t_0)`$ | Closed-form expected negative jump count over the next 24 hours |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — failed Stage-1 GATE_I_CRASH_FORECAST (BSS = -0.205%, AUROC = 0.5046 < 0.53, p_30d = 0.9966; p_IUT = 1.0000, unclamped econ 0.6416, p_Holm (M=6) = 1.0000, p_RW = 1.0000); economic overlay 86,573.27 (CER_5 = +15.18%, 1m DD 39.44%, COST_STRESS63,946.83 / +11.57%) underperformed vs Native P150 and standardized notional (-0.32 pp/yr) vs plain-RV throttle I_C1 (90,261.18, +15.50%); I_S1 trim collapsed to37,430.66; frozen ETH standardized notional (+12.35%); Obj-1/Obj-2 = FAIL/FAIL
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015).** *Hawkes Processes in Finance.* Market Microstructure and Liquidity, 1(1), 1550005.
2. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* Journal of Financial Econometrics, 2(1), 1–37 (`S21`).
3. **Scaillet, O., Treccani, A., & Trevisan, C. (2018).** *High-Frequency Jump Analysis of the Bitcoin Market.* Journal of Financial Econometrics, 18(2), 209–232 (`R668-0071`).
4. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107.
5. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
6. **Hawkes, A. G. (1971).** *Spectra of Some Self-Exciting and Mutually Exciting Point Processes.* Biometrika, 58(1), 83–90. DOI: `10.1093/biomet/58.1.83`.
7. **Aït-Sahalia, Y., Cacho-Diaz, J., & Laeven, R. J. A. (2015).** *Modeling Financial Contagion Using Mutually Exciting Jump Processes.* Journal of Financial Economics, 117(3), 585–606. DOI: `10.1016/j.jfineco.2015.03.002`.
8. **Lee, S. S., & Mykland, P. A. (2008).** *Jumps in Financial Markets: A New Nonparametric Test and Jump Dynamics.* Review of Financial Studies, 21(6), 2535–2563. DOI: `10.1093/rfs/hhm056`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tisiphone,
  author      = {{Black Candle Research}},
  title       = {Tisiphone: Round 5 Family I — 5m Self-Exciting Bivariate Hawkes Jump-Process Crash Throttle},
  institution = {Black Candle Research},
  number      = {BCR-WP-113},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round5-i-bivariate-hawkes-crash-throttle/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-112 Caduceus](./round5-h-shreve-soner-cubic-ntz.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-114 Glaucus →](./round5-j-post-only-maker-engine.md)
