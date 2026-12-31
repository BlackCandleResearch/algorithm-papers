[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Eris.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round1-h3-kronos-disagreement-conformal/)

# BCR-WP-096 · Eris

**Round 1 H3: Kronos Disagreement Error Prediction & Delayed Conformal Abstention**

*Eris — The Forecast-Disagreement Abstention Gate*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-096` |
| **Designation** | **Eris** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC completed Kraken bars with strict d = 6 (24h = 86,400 s) delayed feedback maturation for conformal buffers, Yao CRPS stacking, and Flaspohler online learners; 1-minute UTC execution |
| **Universe** | Kraken spot BTC/USD |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Eris.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round1-h3-kronos-disagreement-conformal/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Even if a foundation model (`Kronos-base`) fails as a directional signal, could **disagreement between Kronos and a causal statistical forecaster** ($`\Delta_t = \vert \hat{\mu}_{\text{K}, t} - \hat{\mu}_{\text{stat}, t}\vert`$) serve as an epistemic uncertainty detector — predicting larger realized forecast errors and guiding **delayed conformal abstention** (Xu & Xie 2023) on proposed breakout buys?

**Round 1 Hypothesis 3 (`H3`)** tested four linked questions under strictly delayed `d = 6` (`24h`) feedback without outcome fabrication:

1. Does $`\Delta_t`$ predict realized 24h forecast error beyond trailing `EWMA94` volatility and non-Kronos statistical disagreement?
2. Do online forecast combiners (Yao et al. 2018 OOF CRPS stacking; Flaspohler et al. 2021 delayed `AdaHedgeD` & `DORM+`) assign meaningful weight to Kronos under `d = 6` delay?
3. Do disagreement-scaled delayed conformal intervals beat volatility-scaled intervals on 80% Winkler Interval Score?
4. Does abstaining on the top 20% of Kronos disagreement (`H3_P1`) outperform equal-participation volatility and non-Kronos abstention controls?

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `holdout_packets_opened = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Component Forecasters, Disagreement & Delayed Blending (`d = 6` Bars)

- **Kronos Empirical Distribution ($`\hat{F}_{\text{K}, t}`$):** 10-path `ctx128` 6-bar log-return ensemble $`\hat{r}_{t\to t+6}^{(s)} = \ln(\hat{C}_{t+6}^{(s)}/C_t)`$ with mean $`\hat{\mu}_{\text{K}, t}`$.
- **Causal Statistical Distribution ($`\hat{F}_{\text{stat}, t}`$):** L2-ridge (`l2 = 1.0`) AR(1) mean forecast $`\hat{\mu}_{\text{stat}, t}`$ paired with `EWMA94` Gaussian scale $`\sqrt{6}\,\hat{\sigma}_{\text{EWMA94}, t}`$.
- **Disagreement Metrics:** Raw disagreement $`\Delta_t = \vert \hat{\mu}_{\text{K}, t} - \hat{\mu}_{\text{stat}, t}\vert`$ and volatility-normalized $`\tilde{\Delta}_t = \Delta_t / (\sqrt{6}\,\hat{\sigma}_{\text{EWMA94}, t} + 10^{-6})`$.
- **Online Blend Comparators (`d = 6` matured queue, zero imputation of late `>300s` or missing outcomes):**
- `H3_B1`: Fixed `50/50` blend (primary reference for error target $`e_t`$);
- `H3_B2`: Yao et al. (2018) chronological OOF closed-form mixture CRPS stacking;
- `H3_B3` / `H3_B4`: Flaspohler et al. (2021) tuning-free `DORM+` and self-tuned `AdaHedgeD` (with zero hint $`\mathbf{h}_t = \mathbf{0}`$).

### 2.2 Delayed Conformal Intervals & 80% Increase-Only Abstention (`H3_P1`)

- **Matured Sliding Residual Buffer:** $`\mathcal{R}_t = \{s_i : t_i + 86{,}400\text{ s} \le t\}`$ with window $`W_{\text{cal}} = 250`$ and warmup `min_matured = 50` (100% pass-through during warmup).
- **Conformal Abstention (`H3_P1`):** At nominal coverage standardized notional - \alpha = 0.80$, abstain on a proposed buy (`delta_w > 0`) iff $`\Delta_t \gt Q_{0.80}(\mathcal{D}_t)`$, where $`Q_{0.80}`$ is the finite-sample empirical quantile over strictly matured prior disagreements (`protective-sale invariance`: sells/stops are NEVER abstained).
- **Non-Kronos & Volatility Controls:** `H3_C1` (`EWMA94` vol $`\gt Q_{0.80}`$), `H3_C2a` (`EWMA` vs `RV60`), `H3_C2b` (P150 `Discord`), **`H3_C2c` (`AR(1)` vs `HAR` mean disagreement)**, `H3_C4a` (causal exposure-matched constant), `H3_C4b/c` (`Moreira–Muir`), `H3_C5` (`CTRL_RV60`).

## 3. Mathematical Formulation

### 3.1 Disagreement, Error-Prediction Models & Closed-Form Mixture CRPS

With 6-bar realized return $`r_{t \to t+6} = \ln(C_{t+6}/C_t)`$ and 50/50 blend error $`e_t = \left\vert r_{t\to t+6} - \frac{1}{2}(\hat{\mu}_{\text{K}, t} + \hat{\mu}_{\text{stat}, t})\right\vert`$:

```math
\Delta_t = \left|\frac{1}{10}\sum_{s=1}^{10} \ln\!\frac{\hat{C}_{t+6}^{(s)}}{C_t} - \hat{\mu}_{\text{AR(1)}, t}\right|, \qquad \tilde{\Delta}_t = \frac{\Delta_t}{\sqrt{6}\,\hat{\sigma}_{\text{EWMA94}, t} + 10^{-6}}. \tag{1}
```

Purged L2-ridge ($`\lambda = 1.0`$) nested error-prediction tests compare:

- **(A) Volatility-Only:** $`\hat{e}_t^{(A)} = \beta_0 + \beta_1 \hat{\sigma}_{\text{EWMA94}, t}`$
- **(C) Volatility + Kronos Disagreement:** $`\hat{e}_t^{(C)} = \beta_0 + \beta_1 \hat{\sigma}_{\text{EWMA94}, t} + \beta_2 \Delta_t`$

Mixture CRPS (Gneiting & Raftery 2007 Eq. 13) minimized by Yao (2018) stacking and Flaspohler (2021) delayed learners over $`w \in [0, 1]`$:

```math
\operatorname{CRPS}\!\big(w \hat{F}_{\text{K}} + (1-w)\hat{F}_{\text{stat}},\, r\big) = w\,c_{\text{K}}(r) + (1-w)\,c_{\text{stat}}(r) - \frac{1}{2}\,w(1-w)\,D_{\text{energy}}(\hat{F}_{\text{K}}, \hat{F}_{\text{stat}}). \tag{2}
```

### 3.2 Xu & Xie (2023) `d = 6` Delayed Conformal Intervals & Winkler Score

Given locally adaptive nonconformity scores $`s_i = \vert r_{i\to i+6} - \hat{\mu}_{\text{blend}, i}\vert / \hat{u}_i`$ on the matured sliding buffer $`\mathcal{R}_t`$ of size $`n = \vert \mathcal{R}_t\vert \le W_{\text{cal}} = 250`$:

```math
q_{1-\alpha}(t) = s_{\left(\min\!\left(n,\; \lceil (1-\alpha)(n+1) \rceil\right)\right)}, \qquad \hat{C}_t^\alpha = \left[\hat{\mu}_{\text{blend}, t} - q_{1-\alpha}(t)\,\hat{u}_t,\;\; \hat{\mu}_{\text{blend}, t} + q_{1-\alpha}(t)\,\hat{u}_t\right]. \tag{3}
```

Evaluated by the strictly proper Winkler Interval Score at $`\alpha = 0.20`$ for interval $`[L_t, U_t]`$:

```math
\operatorname{IS}_\alpha(L_t, U_t;\, r_t) = (U_t - L_t) + \frac{2}{\alpha}(L_t - r_t)_+ + \frac{2}{\alpha}(r_t - U_t)_+. \tag{4}
```

### 3.3 Flaspohler et al. (2021) Delayed Online Updates (`AdaHedgeD` & `DORM+`)

Updating strictly on matured subgradients $`\mathbf{g}_{t-d}`$ ($`d = 6`$, zero optimistic hint $`\mathbf{h}_t = \mathbf{0}`$):

- **`AdaHedgeD`:** Negative-entropy regularizer on $`\Delta_{K-1}`$ with adaptive learning rate $`\lambda_{t+1} = \frac{1}{\ln K}\sum_{s=1}^{t-d} \delta_s`$ (matured mixability gaps $`\delta_s`$ only).
- **`DORM+`:** Tuning-free delayed regret matching $`\tilde{\mathbf{w}}_{t+1} = \max(\mathbf{0}, \tilde{\mathbf{w}}_t + \mathbf{r}_{t-d})`$, $`\mathbf{w}_{t+1} = \tilde{\mathbf{w}}_{t+1} / \Vert \tilde{\mathbf{w}}_{t+1}\Vert _1`$.

## 4. Symbol Glossary

| Symbol |
| --- |
| $`\Delta_t, \tilde{\Delta}_t`$ |
| $`e_t, \hat{u}_t`$ |
| $`d, W_{\text{cal}}, \alpha`$ |
| $`\hat{C}_t^\alpha, \operatorname{IS}_\alpha`$ |
| $`Q_{0.80}`$ |

## 5. Governance & Research Firewall

- **Status:** FALSIFIED & REJECTED (Tier D) — failed all 4/4 pre-registered gates: partial OOS error R² = -1.43% (p_raw = 0.7653, p_Holm = 1.0000), worse conformal Winkler score (0.12683 vs 0.12628 vol-scaled), and collapsed portfolio return to +60.35% frozen (standardized notional stateful vs standardized notional matched parent & +224.54% non-Kronos AR(1)-vs-HAR).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Xu, C., & Xie, Y. (2023).** *Conformal Prediction for Time Series.* *IEEE TPAMI*, 45(10), 11575–11587, DOI `10.1109/tpami.2023.3272339`.
2. **Yao, Y., Vehtari, A., Simpson, D., & Gelman, A. (2018).** *Using Stacking to Average Bayesian Predictive Distributions (with Discussion).* *Bayesian Analysis*, 13(3), 917–1007, DOI `10.1214/17-ba1091`.
3. **Flaspohler, G. E., Orabona, F., Cohen, J., Mouatadid, S., Oprescu, M., Orenstein, P., & Mackey, L. (2021).** *Online Learning with Optimism and Delay.* *ICML / PMLR* 139 (CC BY 4.0).
4. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.*
5. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017)** & **Bailey & López de Prado (2014).** PBO & DSR. —
6. **Shi, Y., Fu, Y., Chen, S., Zhao, Z., Xu, W., Zhang, Y., & Li, J. (2025 / AAAI 2026).** *Kronos: A Foundation Model for the Language of Financial Markets.* `arXiv:2508.02739`.
7. **Winkler, R. L. (1972).** *A Decision-Theoretic Approach to Interval Estimation.* *JASA*, 67(337), 187–191. DOI `10.1080/01621459.1972.10481224`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026eris,
  author      = {{Black Candle Research}},
  title       = {Eris: Round 1 H3: Kronos Disagreement Error Prediction \& Delayed Conformal Abstention},
  institution = {Black Candle Research},
  number      = {BCR-WP-096},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round1-h3-kronos-disagreement-conformal/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-095 Tartarus](./round1-h2-kronos-downside.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-097 Hesperus →](./round2-a-24h-landmark-action.md)
