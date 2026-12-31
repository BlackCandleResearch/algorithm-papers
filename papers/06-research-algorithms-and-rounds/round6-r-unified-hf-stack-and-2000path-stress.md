[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Jason.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round6-r-unified-hf-stack-and-2000path-stress/)

# BCR-WP-122 · Jason

**Round 6 Family R — Unified Institutional HF Stack (M+N+O+Q), Leave-One-Out Ablation Bridge (M+O+Q Record) & 2,000-Path 8-Regime Stress**

*Jason — The Unified Multi-Pillar Argonautic Stack*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-122` |
| **Designation** | **Jason** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Q HRP allocation + 4h N vol-scaling + daily 20:00 UTC M tail-CUSUM guard + post-netting 1m O hybrid maker/taker execution (60m/15m/0m) on one standardized notional Decimal ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot across 4 productive sleeves (BTC, ETH) × (P150, Weekly Linear) plus 2,000 synthetic joint (BTC, ETH) 910-day stress paths |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Jason.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round6-r-unified-hf-stack-and-2000path-stress/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Having independently developed four orthogonal architectural pillars across Families M, N, O, and Q, Round 6 Family R composes them end-to-end with **zero free interaction parameters** inside one `standardized notional` shared-cash pure-`Decimal` spot ledger, pairs the stack with a pre-committed **`exact-zero`-residual 4-way Leave-One-Out Ablation Bridge**, and subjects the unified architecture to a **`2,000`-path 8-regime adversarial crisis stress suite** (`core_r6/`, `seed = 20261224`):

> *When Zero-Mean HRP Semicorrelation (`Q`), Own-Market `5m` Bipower-GAS-EVT Sizing (`N`), Urgency Hybrid `15m / 60m` Post-Only Maker Routing (`O`), and Asymmetric Drawdown-Conditioned Tail-CUSUM (`M`) are composed cleanly with zero free parameters (`R_P1`), how much does each pillar independently contribute in `exact-zero`-residual leave-one-out ablation — and how does the stack survive 2,000 adversarial multi-regime crisis paths?*

## 2. Algorithm Specification

- **Four-Pillar Orthogonal Composition (Zero Free Interaction Parameters):**
- **Pillar `Q` (Allocation):** `126d` `50/50` Ledoit–Wolf + Estrada downside semicovariance HRP on $`\Delta_4`$ ($`\hat{\mu} \equiv \mathbf{0}`$) projected through the `5 pp` Skorokhod $`\ell_1`$ deadband.
- **Pillar `N` (High-Frequency Volatility Scaling):** Strictly causal own-market `5m` Bipower + Student-$`t`$ `GAS(1,1)` (`phi = 0.985, kappa = 0.045, nu = 5.0`) + PWM EVT GPD tail uplift (`max_xi = 0.45, max_uplift = 0.35`), scaling native sleeve sizing by $`\operatorname{clip}(\hat{\sigma}_{\text{RV60}} / \hat{\sigma}_{\text{GAS-EVT}}, 0.55, 1.45)`$.
- **Pillar `M` (Crisis Guard):** Asymmetric downside Page–CUSUM (`vol_window = 60d`, `k_asym = 0.75`, `h_1 = 4.5 / h_2 = 7.0`, joint `dd_1 = 12% / dd_2 = 22%`, `recovery_days = 10`) multiplying base weights cleanly by $`m_t \in \{1.00, 0.50, 0.25\}`$ (zero $`0.5^k`$ decay).
- **Pillar `O` (Execution):** Stage-0 cross-sleeve internal netting followed by urgency-tiered conservative `1m` post-only maker (`60m` scheduled / `15m` breakout, `25 bp` maker / `80 bp` fallback, `eps_queue = 5 bp` primary / `15 bp` stress) + instant `0m` protective-stop taker.
- **Pre-Committed `exact-zero`-Residual 4-Way Leave-One-Out Ablation Bridge:**
- `R_ABL_NO_CUSUM` (`N+O+Q`), `R_ABL_NO_MAKER` (`M+N+Q`), **`R_ABL_NO_GAS_VOL` (`M+O+Q`, `R6-R-0028`)**, `R_ABL_NO_HRP` (`M+N+O`), plus `R_STRESS_MC_50PCT_FILL_MISS` (`R6-R-0135`, `50%` random fill deletion).
- **2,000-Path 8-Regime Adversarial Crisis Stress Engine (`core_r6/`):**
- Deterministic `seed = 20261224`, `910`-day (`2.5`-year) horizon, ruin threshold `< standardized notional` (`75%` capital loss from `standardized notional`), `250` joint `(BTC, ETH)` paths per regime across 8 regimes: `FLASH_GAP_50_BLACKOUT`, `BEAR_GRIND_85_3X_FEE`, `COMBINED_CRISIS_GAP_BEAR_BLACKOUT`, `STATIONARY_BOOTSTRAP_3X_FEE`, `SIDEWAYS_CHOP_24M_WHIPSAW`, `STAGGERED_MULTI_ASSET_CONTAGION`, `EXCHANGE_LIQUIDITY_FREEZE_72H`, and `MAKER_FILL_MISS_50PCT_EXECUTION_SHOCK`.

## 3. Mathematical Formulation

### 3.1 End-to-End 4-Pillar Composition Identity

```math
w_{\text{exec}, t} = m_{\text{CUSUM}, t}(M) \cdot \Pi_{\text{Skorokhod},\,5\text{pp}}\!\left[\, w_{\text{HRP-SemiCorr}, t}(Q) \odot s_{\text{Own-5m-Bipower-GAS-EVT}, t}(N) \,\right] \tag{1}
```

where post-netting residual asset deltas $`\Delta N_{\text{net}, a}(t)`$ are dispatched through $`\mathcal{R}_{\text{Urgency-15m/60m-Maker}}(O)`$ with $`s_{a,t} = \operatorname{clip}(\hat{\sigma}_{\text{RV60}, a, t} / \hat{\sigma}_{\text{GAS-EVT}, a, t},\; 0.55,\; 1.45)`$ and $`m_{\text{CUSUM}, t} \in \{1.00, 0.50, 0.25\}`$.

### 3.2 Exact `exact-zero`-Residual Leave-One-Out Pillar Attribution Identity

Denoting $`W(\cdot)`$ as terminal liquidation equity (`wf_2019_2024 @ 80 bp`) and $`\Delta_p = W(R_{P1}) - W(R_{\text{ABL\_NO\_}p})`$ for each pillar $`p \in \{M, N, O, Q\}`$:

```math
W(R_{P1}) - W(\text{Static 4-Sleeve}) \equiv \Delta_M + \Delta_N + \Delta_O + \Delta_Q + \Delta_{\text{interaction}} \tag{2}
```

### 3.3 2,000-Path 8-Regime Crisis Survival & Tail Floor Metrics

Over $`K = 2{,}000`$ deterministic joint paths :

```math
\text{SurvivalRate} = \frac{1}{K}\sum_{k=1}^{K} \mathbf{1}_{\{W_T^{(k)} \ge \mathrm{C}_{\mathrm{notional}}\}}, \qquad P_{05} = Q_{0.05}\!\left(\{W_T^{(k)}\}_{k=1}^{K}\right), \qquad P_{95}(\text{MaxDD}) = Q_{0.95}\!\left(\{\text{MaxDD}^{(k)}\}_{k=1}^{K}\right) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`m_{\text{CUSUM}, t}(M)`$ | Graduated asymmetric tail-CUSUM crisis multiplier $`\in \{1.00, 0.50, 0.25\}`$ |
| $`\Pi_{\text{Skorokhod}, 5\text{pp}}[\cdot]`$ | Nearest-boundary `5 pp` $`\ell_1`$ Skorokhod deadband reflection operator |
| $`w_{\text{HRP-SemiCorr}, t}(Q)`$ | Zero-mean `126d` Ledoit–Wolf + Estrada downside semicorrelation HRP 4-sleeve weights |
| $`s_{\text{Own-5m-Bipower-GAS-EVT}, t}(N)`$ | Own-market `5m` Bipower + Student-$`t`$ GAS + EVT volatility scaling ratio $`\in [0.55, 1.45]`$ |
| $`\mathcal{R}_{\text{Urgency-15m/60m-Maker}}(O)`$ | Post-netting urgency-aware hybrid `1m` post-only maker / taker execution router |
| $`\Delta_p, \Delta_{\text{interaction}}`$ | Exact marginal leave-one-out dollar contribution of pillar $`p \in \{M, N, O, Q\}`$ and residual cross-pillar interaction |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) on 4-pillar primary R_P1 (48,110.23, +17.30%, 24.05% DD, p_IUT = 0.6575, p_Holm = 1.0000, Obj-1 FAIL / Obj-2 FAIL) — All-Time 6-Round Breakthrough R6_DISC_1: pre-committed leave-one-out R_ABL_NO_GAS_VOL (M+O+Q) set the all-time 6-round record73,214.30, CER_5 = +21.00%, Sharpe_1d = 1.4679, 1m MaxDD = 24.67%, Tier 4 DSR = 0.2376 (1.62× R5 top), proving Pillar N was the sole bottleneck; R_P1 survived 94.25% of 2,000 8-regime crisis paths (91.20% Combined Crisis vs 8.00% no-CUSUM)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **DeMiguel, V., Garlappi, L., & Uppal, R. (2005/2009).** *Optimal Versus Naive Diversification.* (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
2. **Soloviov / BCR Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
3. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
4. **Avellaneda, M., & Stoikov, S. (2008).** *High-Frequency Trading in a Limit Order Book.* (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
5. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
6. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* (`CK-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
7. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011/2012).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* (`R668-0195`, DOI: `10.1137/s0040585x97985534`).
8. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
9. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
10. **Sévi, B. (2014).** *Forecasting the Volatility of Crude Oil Futures Using Intraday Data.* (`SEVI-2014-SJV`, DOI: `10.1016/j.ejor.2014.01.019`).
11. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* (`R668-0200`, DOI: `10.1111/jofi.12513`).
12. **Vallois, P. (1983).** *Le problème de Skorokhod sur $`\mathbb{R}`$: une approche avec le temps local.* (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
13. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
14. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* (DOI: `10.3905/jpm.2014.40.5.094`).
15. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* (`R668-0029`, DOI: `10.1080/07474930802459016`).
16. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
17. **López de Prado, M. (2016).** *Building Diversified Portfolios that Outperform Out of Sample.* Journal of Portfolio Management, 42(4), 59–69. DOI: `10.3905/jpm.2016.42.4.059`.
18. **Estrada, J. (2007).** *Mean-Semivariance Behavior: Downside Risk and Capital Asset Pricing.* International Review of Economics & Finance, 16(2), 169–185. DOI: `10.1016/j.iref.2005.03.003`.
19. **Cartea, Á., Jaimungal, S., & Penalva, J. (2015).** *Algorithmic and High-Frequency Trading.* Cambridge University Press. DOI: `10.1017/CBO9781107706712`.
20. **Creal, D., Koopman, S. J., & Lucas, A. (2013).** *Generalized Autoregressive Score Models with Applications.* Journal of Applied Econometrics, 28(5), 777–795. DOI: `10.1002/jae.1279`.
21. **McNeil, A. J., & Frey, R. (2000).** *Estimation of Tail-Related Risk Measures for Heteroscedastic Financial Time Series.* Journal of Empirical Finance, 7(3–4), 271–300. DOI: `10.1016/S0927-5398(00)00012-8`.
22. **Page, E. S. (1954).** *Continuous Inspection Schemes.* Biometrika, 41(1/2), 100–115. DOI: `10.1093/biomet/41.1-2.100`.
23. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* Journal of the American Statistical Association, 89(428), 1303–1313. DOI: `10.1080/01621459.1994.10476870`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026jason,
  author      = {{Black Candle Research}},
  title       = {Jason: Round 6 Family R — Unified Institutional HF Stack (M+N+O+Q), Leave-One-Out Ablation Bridge (M+O+Q Record) \& 2,000-Path 8-Regime Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-122},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round6-r-unified-hf-stack-and-2000path-stress/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-121 Aequitas](./round6-q-zero-mu-hrp-semicorr-min-cvar.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-123 Diomedes →](./round7-s-clean-moq-mincvar-chop-sprt.md)
