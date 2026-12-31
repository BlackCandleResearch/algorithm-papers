[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Tyche.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round1-h1-competing-risk/)

# BCR-WP-094 · Tyche

**Round 1 H1: Discrete-Time 3-Class Multinomial FHT Competing-Risk Model & 1-KM Bias Proof**

*Tyche — The Competing-Risk First-Hitting Arbiter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-094` |
| **Designation** | **Tyche** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC completed Kraken bars for entry proposals & feature extraction; 1-minute UTC bars for 30-bar (5-day = 7,200-minute) competing-risk barrier resolution & spot execution |
| **Universe** | Kraken spot BTC/USD (2015–2024, primary OOS wf_2019_2024: 10,000 equal-capital 5-Core-Parent book spanning p150_rv60_canonical, breakout-55-20_v2, breakout-20-10_v2, donat-vpt200_v2, f104_er_semivol_asymmetric; 413 total / 411 scorable entries, 242 clusters, Kishn_{\text{eff}} = 169.61$) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Tyche.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round1-h1-competing-risk/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Grounded in Lee & Whitmore (2006) threshold regression for competing-risk survival analysis and Gneiting et al. (2007) strictly proper scoring, **Round 1 Hypothesis 1 (`H1`)** asked:

> **Research Question:** At the exact 4-hour bar close when one of the 5 Core BTC/USD spot strategies proposes a buy, can a pure-math discrete-time 3-class competing-risk first-hitting-time model predicting whether price hits $`+4\%`$ gain before the parent's native protective stop (or times out at $`H = 30`$ bars = 5 days) improve probabilistic calibration and after-cost risk-adjusted portfolio returns without sacrificing the right-tail trend winners that pay for the strategy?

The study also rigorously resolved two major methodological hazards: (1) **Kraken's zero-trade omitted 1m candles** via a three-track resolution audit (strict `UNRESOLVED` bounds vs 4h-OHLC corroboration), and (2) **empirical proof of naïve `1 - Kaplan–Meier` competing-risk upward bias** (`#668` `BC-PDE-O02`).

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`). Late Dec 2024 entries whose 30-bar horizon extended into 2025 (`2` `donat-vpt200_v2` buys) were cleanly right-censored (`EXCLUDED_HOLDOUT_HORIZON_BOUNDARY`).

## 2. Algorithm Specification

### 2.1 Competing-Risk Boundary Labeling & Three-Track Missing-Minute Audit

- **Parent-Exit & Protective-Sale Invariance:** The research upper target $`P_{\text{gain}} = P_0(1 + G)`$ ($`G = 0.04`$) is strictly label-only and NEVER alters any parent strategy's native exit, trim, or stop. The overlay scales **only** proposed buys (`BUY_PROPOSAL`) and NEVER suppresses protective sales.
- **4-State Resolution on 1m Tape over $`(t_0, t_0 + 30 \times 4\text{h}]`$:**
- `TARGET (+1)`: 1m high reaches $`P_{\text{gain}}`$ strictly before 1m low reaches $`P_{\text{stop}}`$;
- `STOP (-1)`: 1m low reaches $`P_{\text{stop}}`$ strictly before 1m high reaches $`P_{\text{gain}}`$;
- `HORIZON (0)`: neither barrier touched within $`H = 30`$ four-hour bars (`5` days);
- `UNRESOLVED`: same-minute double touch or missing 1m bars prior to first touch (Track A evaluates strict complete-case plus adversarial optimistic/pessimistic bounds; Track B corroborates zero-trade omitted 1m slots against enclosing observed 4h `(high_4h, low_4h)` extrema).
- **4 Causal Covariates (`H1_P1`):** Volatility-normalized log distance to $`+4\%`$ gain ($`z_1`$), volatility-normalized log distance to parent's native protective stop ($`z_2`$), log trailing `EWMA94` 4h volatility ($`z_3`$), and log `EMA48` trend-spell age ($`z_4`$).
- **Purged Annual Walk-Forward (`2019–2024`):** L2-penalized (`l2 = 1.0`) 3-class multinomial softmax fitted strictly on matured prior episodes (30-day embargo, `MIN_MATURED_FIT_EVENTS = 50`), using cluster weights $`w_e = 1/m(t_0)`$ when multiple Core parents trigger on the same 4h bar.

### 2.2 Controls & Sensitivities (`21` Portfolio Arms at `80 bp`)

- **Probabilistic Controls:** `H1_C1` (causal base rates), `H1_C2` (`EWMA94` volatility-only 3-class competing risk), `H1_C3` (collapsed binary gain-vs-not), `H1_C4` (biased naïve `1 - KM` treating stops as independent censoring), `H1_S3` (discrete-time cause-specific hazard CIF).
- **Economic Controls:** `UNFILTERED_PARENT`, `CTRL_EXPOSURE_MATCHED_CAUSAL_CONST`, `CTRL_STATIC_MATCHED_SIMPLE`, `CTRL_RV60`, `CTRL_MOREIRA_MUIR_INV_VOL`, `CTRL_MOREIRA_MUIR_INV_VAR`, `CTRL_BUSSETI_RCK` ($`\alpha = 0.80, \beta = 0.05, \lambda = 13.425`$).
- **Sensitivities:** `H1_S1` ($`H=6, G=2\%`$), `H1_S2a` ($`H=30, G=2\%`$), `H1_S2b` ($`H=30, G=6\%`$), `H1_S5` (fill-anchored $`t_0 + 60\text{s}`$).

## 3. Mathematical Formulation

### 3.1 First-Hitting-Time Competing-Risk Features (Lee & Whitmore 2006 Geometry)

At buy proposal bar $`t_0`$ with close $`P_0`$, parent's causal modeled protective stop $`P_{\text{stop}} \lt P_0`$, gain threshold $`G = 0.04`$, horizon $`H = 30`$, and causal 4-hour `EWMA94` volatility $`\hat{\sigma}_{94}`$:

```math
d_{\text{gain}} = \ln(1 + G), \qquad d_{\text{stop}} = -\ln\!\left(\frac{P_{\text{stop}}}{P_0}\right) > 0, \tag{1}
```

```math
z_1 = \frac{d_{\text{gain}}}{\hat{\sigma}_{94}\sqrt{H}}, \qquad z_2 = \frac{d_{\text{stop}}}{\hat{\sigma}_{94}\sqrt{H}}, \qquad z_3 = \ln(\hat{\sigma}_{94}), \qquad z_4 = \ln\!\big(1 + \text{trend\_age\_bars}\big). \tag{2}
```

### 3.2 Cluster-Weighted L2 Multinomial Softmax & Bounded Purchase Multiplier

With standardized covariates $`\tilde{\mathbf{z}}_e \in \mathbb{R}^4`$, cluster weight $`w_e = 1/m(t_0)`$ (where $`m(t_0)`$ is the number of Core parents proposing at $`t_0`$), and L2 penalty $`\lambda = 1.0`$ (intercepts unpenalized), the 3-class probabilities $`\mathbf{p}_e = (p_{+1}, p_{-1}, p_0)`$ minimize:

```math
\min_{\mathbf{B}, \mathbf{b}_0} \; -\sum_{e \in \mathcal{T}_{\text{matured}}} w_e \ln p_{e, y_e} + \frac{\lambda}{2}\|\mathbf{B}\|_F^2, \qquad p_{e,c} = \frac{\exp(b_{0,c} + \mathbf{B}_c^\top \tilde{\mathbf{z}}_e)}{\sum_{k \in \{+1,-1,0\}} \exp(b_{0,k} + \mathbf{B}_k^\top \tilde{\mathbf{z}}_e)}. \tag{3}
```

**Cluster-Weighted Multiclass Brier Score & Economic Sizing Multiplier:**

```math
\text{wBS} = \frac{\sum_{e} w_e \sum_{c \in \{+1,-1,0\}} \big(\hat{p}_{e,c} - \mathbf{1}[y_e = c]\big)^2}{\sum_e w_e}, \qquad \text{BSS} = 1 - \frac{\text{wBS}_{\text{model}}}{\text{wBS}_{\text{control}}}, \tag{4}
```

```math
m_{\text{H1}}(t_0) = \operatorname{clip}\!\left(0.25 + 0.75 \cdot \frac{\hat{p}_{+1}(t_0)}{\hat{p}_{+1}(t_0) + \hat{p}_{-1}(t_0) + 10^{-12}},\; 0.25,\; 1.00\right). \tag{5}
```

### 3.3 Naïve `1 - KM` Competing-Risk Bias vs Cause-Specific CIF (`H1_C4` vs `H1_S3`)

At discrete steps $`k = 1, \dots, H`$ with $`n_k`$ at risk and cause-specific event counts $`d_{+1,k}, d_{-1,k}`$:

- **True Cumulative Incidence Function (`H1_S3`):** $`\text{CIF}_{+1}(H) = \sum_{k=1}^{H} S(k-1)\,\frac{d_{+1,k}}{n_k}`$ where $`S(k) = \prod_{j=1}^{k}\!\left(1 - \frac{d_{+1,j} + d_{-1,j}}{n_j}\right)`$.
- **Biased Naïve `1 - KM` (`H1_C4`, treating stops as censoring):** $`\widehat{F}_{+1}^{\text{KM}}(H) = 1 - \prod_{k=1}^{H}\!\left(1 - \frac{d_{+1,k}}{n_k}\right) \ge \text{CIF}_{+1}(H)`$, strictly overstating gain probability whenever competing stop hazard $`d_{-1,k} \gt 0`$.

## 4. Symbol Glossary

| Symbol |
| --- |
| $`G, H, P_{\text{stop}}`$ |
| $`z_1, z_2, z_3, z_4`$ |
| $`w_e, m(t_0)`$ |
| $`\hat{p}_{+1}, \hat{p}_{-1}, \hat{p}_0`$ |
| $`m_{\text{H1}}(t_0)`$ |
| $`\text{wBS}, \text{BSS}`$ |

## 5. Governance & Research Firewall

- **Status:** FALSIFIED & REJECTED (Tier D) — failed Stage 1 (BSS = +0.7435% vs EWMA94, p_raw = 0.0910, p_Holm(M=3) = 0.2729; reverses in 2024 -1.33% & p150 -3.27%) and Stage 2 (+128.00% vs +206.76% unfiltered & +131.40% causal exposure-matched constant; 0 / 12,870 joint CSCV IS wins).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Lee, M.-L. T., & Whitmore, G. A. (2006).** *Threshold Regression for Survival Analysis: Modeling Event Times by a Stochastic Process Reaching a Boundary.* *Statistical Science*, 21(4), 501–513, DOI `10.1214/088342306000000330`.
2. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.* *JRSS-B*, DOI `10.1111/j.1467-9868.2007.00587.x`.
3. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.*
4. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.*
5. **Moreira, A., & Muir, T. (2017)** & **Cederburg, S., O'Doherty, M. S., Wang, F., & Yan, X. (2020).** *Volatility-Managed Portfolios* & *On the Performance of Volatility-Managed Portfolios.* —
6. **Busseti, E., Ryu, E. K., & Boyd, S. (2016).** *Risk-Constrained Kelly Gambling.* *Journal of Investing*, 25(3), 118–134, DOI `10.3905/joi.2016.25.3.118`.
7. **Kaplan, E. L., & Meier, P. (1958).** *Nonparametric Estimation from Incomplete Observations.* *JASA*, 53(282), 457–481. DOI `10.1080/01621459.1958.10501452`.
8. **Fine, J. P., & Gray, R. J. (1999).** *A Proportional Hazards Model for the Subdistribution of a Competing Risk.* *JASA*, 94(446), 496–509. DOI `10.1080/01621459.1999.10474144`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tyche,
  author      = {{Black Candle Research}},
  title       = {Tyche: Round 1 H1: Discrete-Time 3-Class Multinomial FHT Competing-Risk Model \& 1-KM Bias Proof},
  institution = {Black Candle Research},
  number      = {BCR-WP-094},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round1-h1-competing-risk/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-093 Minos](./p150-trial57-protected-entry-value.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-095 Tartarus →](./round1-h2-kronos-downside.md)
