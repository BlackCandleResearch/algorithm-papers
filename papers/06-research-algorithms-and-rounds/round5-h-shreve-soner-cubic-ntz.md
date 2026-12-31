[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Caduceus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round5-h-shreve-soner-cubic-ntz/)

# BCR-WP-112 · Caduceus

**Round 5 Family H — Shreve–Soner Cubic-Root No-Trade Zone Multi-Scale Trend Engine**

*Caduceus — The Cubic-Root Multi-Scale Corridor*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-112` |
| **Designation** | **Caduceus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC continuous rebalance evaluation with Skorokhod boundary reflection |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Caduceus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round5-h-shreve-soner-cubic-ntz/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Under proportional transaction costs $`c_{\text{fee}}`$, classical singular stochastic control theory (Shreve & Soner, 1994; Janeček & Shreve, 2004; Muhle-Karbe, Reppen & Soner, 2016) proves that the optimal no-trade corridor half-width around the frictionless target weight $`w_t^\star`$ scales asymptotically as the **cube root** $`(3 c_{\text{fee}} / (2 \gamma \sigma_t^2))^{1/3}`$ rather than linearly in $`c_{\text{fee}}`$ (as in Round 2/3 Family B) or as a fixed constant deadband (as in the Round 4 `5 pp` weekly pilot rules).

Family H tested whether combining a smooth 5-horizon volatility-normalized continuous trend signal (`14, 28, 91, 182, 364` days) with the exact **Shreve–Soner cubic-root no-trade zone** and Skorokhod boundary reflection (`H_P1_CUBIC_NTZ_DAILY_20UTC`) could slash execution friction while outperforming both a fixed `5 pp` deadband comparator and risk-matched `P150 + Cash` under `COST_80_BPS` and `COST_STRESS`:

> *Does the exact $`c^{1/3}`$ singular-control corridor meaningfully improve net `CER_5` over a naive fixed `5 pp` deadband and risk-matched Native P150 + Cash on BTC and ETH?*

## 2. Algorithm Specification

- **5-Horizon Continuous Volatility-Normalized Trend Signal ($`\bar{s}_t`$):**
- Daily causal 60-day return volatility $`\hat{\sigma}_{\text{1d},60,t} = \max(\operatorname{std}(r_{t-59:t}, \text{ddof}=1), 10^{-8})`$ and annualized volatility $`\hat{\sigma}_{60\text{d},t} = \sqrt{365.25}\,\hat{\sigma}_{\text{1d},60,t}`$.
- Compute volatility-normalized log-return trend scores across 5 horizons $`h \in \{14, 28, 91, 182, 364\}`$ days and average equally to obtain $`\bar{s}_t`$.
- Map to a long-only volatility-managed target weight $`w_t^\star \in [0, 1]`$ with target volatility $`\sigma_{\text{target}}`$.
- **Shreve–Soner Cubic-Root No-Trade Corridor & Skorokhod Reflection:**
- Risk aversion $`\gamma = 5.0`$ (matching `CER_5` identically), frozen corridor scale $`\kappa_{\text{NTZ}} = 1.0`$, and modeled one-way proportional cost $`c_{\text{fee}}`$.
- Corridor half-width $`\delta_t = \operatorname{clip}(\kappa_{\text{NTZ}}(3 c_{\text{fee}} / (2 \gamma \hat{\sigma}_{60\text{d},t}^2))^{1/3},\; \delta_{\min}=0.0025,\; \delta_{\max}=0.45)`$.
- If current weight $`u_t \in [w_t^\star - \delta_t,\; w_t^\star + \delta_t]`$, hold $`u_t`$ (`0` trade); otherwise trade **only to the nearest boundary** (Skorokhod reflection), never all the way to $`w_t^\star`$.
- **Comparators & Controls (`326` pre-registered cells):**
- Fixed `5 pp` deadband comparator using the exact same $`w_t^\star`$ signal.
- Risk-matched `P150 + Cash` (Native P150 scaled with cash to match `H_P1`'s realized volatility/drawdown).
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`), `standardized notional` start, strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Multi-Scale Continuous Trend Signal & Frictionless Target

```math
\hat{\sigma}_{\text{1d},60,t} = \max\!\left(\operatorname{std}\!\left(r_{t-59:t},\; \text{ddof}=1\right),\; 10^{-8}\right), \qquad \hat{\sigma}_{60\text{d},t} = \sqrt{365.25}\,\hat{\sigma}_{\text{1d},60,t} \tag{1}
```

```math
s_{h,t} = \frac{\ln(P_t) - \ln(P_{t-h})}{\hat{\sigma}_{\text{1d},60,t}\sqrt{h}}, \qquad \bar{s}_t = \frac{1}{5}\sum_{h \in \{14, 28, 91, 182, 364\}} s_{h,t} \tag{2}
```

```math
w_t^\star = \operatorname{clip}\!\left(\frac{\sigma_{\text{target}}}{\hat{\sigma}_{60\text{d},t}}\cdot \max\!\left(0,\; \tanh(\bar{s}_t)\right),\; 0,\; 1\right) \tag{3}
```

### 3.2 Cubic-Root No-Trade Zone ($`\delta_t`$) & Skorokhod Boundary Reflection

With $`\gamma = 5.0`$, $`\kappa_{\text{NTZ}} = 1.0`$, and one-way proportional cost rate $`c_{\text{fee}}`$:

```math
\delta_t = \operatorname{clip}\!\left(\kappa_{\text{NTZ}}\left(\frac{3\, c_{\text{fee}}}{2\, \gamma\, \hat{\sigma}_{60\text{d},t}^2}\right)^{1/3},\; 0.0025,\; 0.45\right) \tag{4}
```

Given pre-decision spot weight $`u_t \in [0, 1]`$, the Skorokhod-reflected executable weight is:

```math
w_t^{\text{exec}} = \begin{cases} \operatorname{clip}(w_t^\star - \delta_t,\; 0,\; 1) & \text{if } u_t < w_t^\star - \delta_t \\ \operatorname{clip}(w_t^\star + \delta_t,\; 0,\; 1) & \text{if } u_t > w_t^\star + \delta_t \\ u_t & \text{otherwise (no trade)} \end{cases} \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\hat{\sigma}_{\text{1d},60,t}, \hat{\sigma}_{60\text{d},t}`$ | Causal 60-day daily and annualized spot return volatility |
| $`s_{h,t}, \bar{s}_t`$ | Horizon-$`h`$ volatility-normalized trend score and 5-scale average |
| $`w_t^\star \in [0, 1]`$ | Frictionless volatility-managed continuous trend target weight |
| $`c_{\text{fee}}, \gamma = 5.0`$ | One-way proportional transaction cost rate and risk-aversion coefficient |
| $`\delta_t \in [0.0025, 0.45]`$ | Shreve–Soner cubic-root no-trade corridor half-width |
| $`w_t^{\text{exec}}`$ | Skorokhod-reflected post-trade target weight |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — 27,587.03 (CER_5 = +11.97%, 1m DD 20.47%, COST_STRESS26,669.34 / +11.37%); cut fees 11.8× vs fixed 5pp jump-to-center yet trailed fixed 5pp (29,941.18, p_IUT = 0.6843, p_Holm (M=6) = 1.0000, p_RW = 1.0000, active-only 0.5212), Native P150 (-3.19 pp/yr), and Obj-2 risk-matched P150 + Cash (47,381.78, -19,794.75, p_30d = 0.5402); ETH20,394.31 (+7.20%); verified discovery R5_DISC_4: 5 pp Skorokhod boundary reflection beat jump-to-center by standardized notional (-39.39% fees)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2016).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annual Review of Financial Economics, 9, 301–331.
2. **Gerhold, S., Muhle-Karbe, J., & Schachermayer, W. (2012).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance and Stochastics, 18, 1–37.
3. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`).
4. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance, 72(4), 1611–1644 (`R668-0200`).
5. **Vallois, P. (1983).** *Le problème de Skorokhod sur $`\mathbb{R}`$: une approche avec le temps local.* Séminaire de Probabilités XVII, LNM 986, 227–239.
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107.
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
8. **Shreve, S. E., & Soner, H. M. (1994).** *Optimal Investment and Consumption with Transaction Costs.* Annals of Applied Probability, 4(3), 609–692. DOI: `10.1214/aoap/1177004966`.
9. **Janeček, K., & Shreve, S. E. (2004).** *Asymptotic Analysis for Optimal Investment and Consumption with Transaction Costs.* Finance and Stochastics, 8(2), 181–206. DOI: `10.1007/s00780-003-0113-4`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026caduceus,
  author      = {{Black Candle Research}},
  title       = {Caduceus: Round 5 Family H — Shreve–Soner Cubic-Root No-Trade Zone Multi-Scale Trend Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-112},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round5-h-shreve-soner-cubic-ntz/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-111 Achelous](./round5-g-bipower-gas-cross-vol.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-113 Tisiphone →](./round5-i-bivariate-hawkes-crash-throttle.md)
