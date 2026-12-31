[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Sophrosyne.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round7-u-wasserstein-dro-cvar-and-nco/)

# BCR-WP-125 · Sophrosyne

**Round 7 Family U — Zero-Mean 1-Wasserstein-Ball Distributionally Robust Min-CVaR & Nested Clustered Optimization**

*Sophrosyne — The Tempered Guardian of Ambiguity Balls and Clustered Balance*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-125` |
| **Designation** | **Sophrosyne** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 4-simplex (U_P1, U_S1) or 6-simplex (U_S2) zero-mean risk allocation averaged across 7 UTC weekday schedules (Mon..Sun) on a single standardized notional shared-cash netted Decimal ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot across 4 sleeves (BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN) or 6 sleeves (adding BTC/ETH Vol-Matched Asymmetric Skorokhod sigma = 0.35) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Sophrosyne.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round7-u-wasserstein-dro-cvar-and-nco/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 6 Family Q (**Aequitas**) proved that enforcing strict zero expected-return forecasting ($`\hat{\mu} \equiv \mathbf{0}`$) recovered `standardized notional` over Round 5's noisy `52w` mean-variance QP (**Styx**), pushing empirical `Min-CVaR_0.95` (`Q_S1`) to `+20.73% CER_5` and HRP Semicorr (`Q_P1`) to `+20.17% CER_5` (`24.63%` MaxDD, passing `4/5` Objective-2 checks). Yet both allocators were blocked solely by an `ex_top_3` 30-day episode concentration flip caused by finite-sample `126d` tail crowding onto `[0.10, 0.55]` box corners.

**Round 7 Family U (Sophrosyne)** attacks single-sleeve crowding mathematically while preserving $`\hat{\mu} \equiv \mathbf{0}`$ identically:

1. Places a **1-Wasserstein ambiguity ball** $`\mathbb{B}_{\varepsilon_W, \Vert \cdot\Vert _p}(\widehat{\mathbb{P}}_W)`$ around demeaned trailing sleeve returns via Mohajerin Esfahani & Kuhn (2018 Theorem 4.2), adding an exact dual-norm concentration penalty $`\frac{\varepsilon_W}{1-\alpha}\Vert w\Vert _q`$ (`U_P1` $`\ell_\infty`$ LP, `U_ABL_DRO_L2` $`\ell_2`$ outer polyhedral SOCP, exact `KKT < 1e-10`).
2. Replaces heuristic HRP recursive bisection with **López de Prado (2020) Nested Clustered Optimization (`U_S1`)**, solving exact KKT-verified intra-cluster and inter-cluster simplex minimum-variance QPs.
3. Expands the orthogonal diversification basis from `4` to **`6` netted sleeves (`U_S2`)** by adding `BTC` and `ETH` Vol-Matched Asymmetric Velocity Skorokhod sleeves ($`\sigma_{\text{target}} = 0.35`$).

> *Does regularizing zero-mean `CVaR_0.95` over a 1-Wasserstein ambiguity ball (`U_P1`), upgrading HRP to Nested Clustered Optimization (`U_S1`), or expanding to 6 sleeves (`U_S2`) eliminate Round 6 Family Q's `ex_top_3` concentration bottleneck and clear Objective 1 or Objective 2?*

## 2. Algorithm Specification

- **Strict Zero-Mean Discipline (`FamilyUFrozenConfig`):** Trailing $`W = 126`$ causal daily `20:00 UTC` cost-embedded sleeve net returns demeaned to $`\tilde{X}_\tau = X_\tau - \bar{X}`$ ($`\hat{\mu} \equiv \mathbf{0}`$ identically; zero cash vertex so the allocator never cash-locks).
- **Primary (`U_P1_WASSERSTEIN_DRO_CVAR_4SLEEVE`):** $`\alpha = 0.95`$, $`\varepsilon_W = 0.00075`$ (`7.5 bp`, effective dual-norm penalty $`\frac{\varepsilon_W}{1 - 0.95} = 0.015`$), $`\ell_1`$ transport cost ($`q = \infty`$ dual norm $`\Vert w\Vert _\infty = \max_s w_s`$), box bounds `[0.10, 0.55]^4`, amortized `L1` turnover penalty `c_one_way / 13.0`, solved via `HiGHS` dual simplex (`kkt_hard_tol = 1e-10`, `tie_tol = 1e-12`). Reproduces Round 6 `Q_S1` (`standardized notional`) to `exact-zero` at $`\varepsilon_W = 0`$.
- **Secondary 1 (`U_S1_NCO_SEMICORR_4SLEEVE`):** `126d` blended Ledoit–Wolf + Estrada downside semicovariance ($`\Sigma_{\text{blend}} = 0.50\Sigma_{\text{LW}} + 0.50\Sigma_{\text{down}}`$, `min_shrinkage_delta = 0.15`, `var_floor = 1e-8`), single-linkage clustering on correlation distance $`D_{ij} = \sqrt{\frac{1}{2}(1 - C_{ij})}`$ cut at optimal $`K^* \in \{2, \dots, \min(3, d-1)\}`$ maximizing silhouette t-statistic $`q_K`$, exact intra-cluster simplex min-variance + exact reduced inter-cluster simplex min-variance (`KKT < 1e-10`) + `5 pp` Skorokhod L1 deadband.
- **Secondary 2 (`U_S2_WASSERSTEIN_DRO_6SLEEVE_WITH_SKOROKHOD`):** Same 1-Wasserstein DRO `CVaR_0.95` LP over `6` netted sleeves `(BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN, BTC_SKOR_35, ETH_SKOR_35)` with box bounds `[0.05, 0.40]^6`.
- **Matrix Coverage (`313` pre-registered cells: `R7-U-0001..0313`):** `296` verified + `15` excluded + `2` Hyperliquid blocked (`0` failed, `0` skipped); global `max_kkt_residual = 8.850e-11 < 1e-10`.

## 3. Mathematical Formulation

### 3.1 Exact 1-Wasserstein-Ball Distributionally Robust `CVaR_0.95` (Mohajerin Esfahani & Kuhn 2018 Thm 4.2)

```math
\sup_{\mathbb{Q} \in \mathbb{B}_{\varepsilon_W, \|\cdot\|_p}(\widehat{\mathbb{P}}_W)} \operatorname{CVaR}_\alpha^{\mathbb{Q}}(-\tilde{\xi}^\top w) = \min_{\zeta \in \mathbb{R}} \left\{ \zeta + \frac{1}{(1-\alpha)W}\sum_{\tau=1}^W \max(-\tilde{X}_\tau^\top w - \zeta,\; 0) \right\} + \frac{\varepsilon_W}{1-\alpha}\|w\|_q, \qquad \frac{1}{p} + \frac{1}{q} = 1 \tag{1}
```

Under $`\ell_1`$ ground transport cost ($`q = \infty`$, introducing $`m \ge w_s`$ for all $`s`$), primary `U_P1` ($`d=4`$) and `U_S2` ($`d=6`$) solve the single-shot linear program:

```math
\min_{w \in [w_{\min}, w_{\max}]^d, \, \mathbf{1}^\top w = 1, \, \zeta, \, u \ge 0, \, m \ge 0} \; \zeta + \frac{1}{0.05 W}\sum_{\tau=1}^W u_\tau + \frac{\varepsilon_W}{0.05}\, m + \frac{c_{\text{one\_way}}}{13.0}\|w - w_{\text{prev}}\|_1 \quad \text{s.t.}\quad -\tilde{X}_\tau^\top w - \zeta - u_\tau \le 0, \; w_s \le m \tag{2}
```

### 3.2 Nested Clustered Optimization (`U_S1`, López de Prado 2020)

```math
\Sigma_{\text{blend}} = 0.50\,\Sigma_{\text{LW}} + 0.50\,\Sigma_{\text{down}}, \qquad D_{ij} = \sqrt{\tfrac{1}{2}(1 - C_{ij})}, \qquad K^* = \arg\max_{K \in \{2,\dots,\min(3,d-1)\}} \frac{\bar{s}(K)}{\max(\operatorname{std}(s(K)), 10^{-6})} \tag{3}
```

```math
w_{\text{intra}}^{(k)} = \arg\min_{u \in \Delta_{|\mathcal{C}_k|}} \tfrac{1}{2} u^\top \Sigma_{\mathcal{C}_k,\mathcal{C}_k} u, \qquad \Sigma_{\text{red}} = \Omega^\top \Sigma_{\text{blend}} \Omega, \qquad w_{\text{inter}}^* = \arg\min_{v \in \Delta_{K^*}} \tfrac{1}{2} v^\top \Sigma_{\text{red}} v, \qquad w_{\text{NCO}}^* = \Omega w_{\text{inter}}^* \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathbb{B}_{\varepsilon_W, \ | \cdot\ |
| $\ | w\ |
| $`\Sigma_{\text{blend}}, D_{ij}, K^*`$ | 50/50 Ledoit–Wolf + Estrada downside semicovariance, correlation distance, and silhouette-optimal cluster count |
| $`\Omega, \Sigma_{\text{red}}, w_{\text{NCO}}^*`$ | Block-diagonal intra-cluster weight matrix, reduced inter-cluster covariance, and final NCO weight vector |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) (Obj-1 FAIL, Obj-2 FAIL, p_IUT = 1.0000 mismatch-clamped from 0.9341 raw, p_Holm = 1.0000, p_RW = 1.0000) — Verified Breakthrough R7_DISC_2: zero-mean Nested Clustered Optimization U_S1_NCO_SEMICORR_4SLEEVE achieved the all-time 7-round record Sharpe_1d = 1.5393 (1.5401 sync stream, highest Tier-4 DSR = 0.2885) and lowest 4-sleeve 1m MaxDD = 18.73% (-17.23 pp vs Static 4-Sleeve); 6-sleeve WDRO U_S2 netted standardized notional internally at exact-zero fee
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric: performance guarantees and tractable reformulations.* Mathematical Programming, 171, 115–166 (`ESFAHANI-KUHN-2018-WDRO`, DOI: `10.1007/s10107-017-1172-1`).
2. **Garlappi, L., Uppal, R., & Wang, T. (2007).** *Portfolio Selection with Parameter and Model Uncertainty: A Multi-Prior Approach.* Rev. Financ. Stud., 20(1), 41–81 (`R668-0232`, DOI: `10.1093/rfs/hhl003`).
3. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification: How Inefficient is the 1/N Portfolio Strategy?* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
4. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Finance, 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
5. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
6. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
7. **BCR Internal Controlled Replication (HRP vs Ledoit–Wolf).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
8. **Griveau-Billion, T., Richard, J.-C., & Roncalli, T. (2013).** *A Fast Algorithm for Computing High-Dimensional Risk Parity Portfolios.* (`GBRR-2013-FASTRP`, arXiv:`1311.4057`, DOI: `10.48550/arXiv.1311.4057`).
9. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
10. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
11. **Vallois, P. (1983).** *Le problème de Skorokhod sur $`\mathbb{R}`$: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
12. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
13. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
14. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
15. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
16. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* Journal of Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
17. **López de Prado, M. (2016).** *Building Diversified Portfolios that Outperform Out of Sample.* J. Portf. Manag., 42(4), 59–69 (`LDP-2016-HRP`, DOI: `10.3905/jpm.2016.42.4.059`).
18. **López de Prado, M. (2019/2020).** *A Robust Estimator of the Efficient Frontier* / *Machine Learning for Asset Managers (Nested Clustered Optimization).* Cambridge University Press (`LDP-2020-NCO`, DOI: `10.1017/9781108883658`, SSRN `3469961`).
19. **Estrada, J. (2008).** *Mean-Semivariance Behavior: Downside Risk and Capital Asset Pricing.* Int. Rev. Econ. Finance, 16(2), 169–185 (DOI: `10.1016/j.iref.2005.03.003`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026sophrosyne,
  author      = {{Black Candle Research}},
  title       = {Sophrosyne: Round 7 Family U — Zero-Mean 1-Wasserstein-Ball Distributionally Robust Min-CVaR \& Nested Clustered Optimization},
  institution = {Black Candle Research},
  number      = {BCR-WP-125},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round7-u-wasserstein-dro-cvar-and-nco/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-124 Calais](./round7-t-volmatched-5mbv-asym-skorokhod.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-126 Arges →](./round7-v-hybrid-5m-har-cj-gas-evt-sizer.md)
