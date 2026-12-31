[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round7-v-hybrid-5m-har-cj-gas-evt-sizer.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round7-v-hybrid-5m-har-cj-gas-evt-sizer/)

# BCR-WP-126 · Arges

**Round 7 Family V — Hybrid 5m HAR-CJ + Student-t GAS(1,1) + EVT GPD Tail-Blend Volatility Engine & Non-Capping Tail-Aware Sizer**

*Arges — The Hybrid Quiet-and-Storm Volatility Forger*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-126` |
| **Designation** | **Arges** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 5m (300s) own-market intraday jump/continuous decomposition + 1h Student-t GAS(1,1) scored at every 4h UTC origin on actionable [t_exec, t_0+24h] variance (12,819 BTC / 10,746 ETH origins) |
| **Universe** | Strictly own-market XBTUSD (primary gate) & 100%-frozen ETHUSD transfer (0 cross-asset terms); gated Stage-2 target was joint 4-sleeve XBTUSD + ETHUSD |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round7-v-hybrid-5m-har-cj-gas-evt-sizer.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round7-v-hybrid-5m-har-cj-gas-evt-sizer/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 6 isolated two coupled failure modes in volatility-managed sizing across Families N (**Brontes**) and R (**Jason**):

1. **Stage-1 Quiet-Day vs Crash-Tail Tradeoff (`R6 N_M1`):** `N_M1_OWN_5M_BIPOWER_GAS` crushed `RV60` (`+23.61%`, `p = 0.0013`) and beat `HAR-CJ` in the top-10% crash tail (`+0.001343`), yet lost `-1.18%` to linear `5m HAR-CJ` overall because it omitted positive jump variation $J_{24\text{h}}^+$, tilted all autoregressive slopes with global `tail_tau = 0.12` weighting, and fired an uncentered EVT multiplier on quiet days (`mean(Y/h) = 0.8639`).
2. **Stage-2 Bull-Market Capital Starvation (`standardized notional` in `R6 R_P1`):** Imposing a `20%` annualized volatility cap (`0.20 / sigma_hat`) shrank normal bull-market breakouts whenever `5m` volatility exceeded lagging `10d RV60`.

**Round 7 Family V (Arges)** fuses an unweighted multi-horizon (`1d/7d/30d`) `5m HAR-CJ` offset backbone with orthogonalized `4h/24h` Bipower & Student-$t$ `GAS(1,1)` score innovations and a quiet-day-neutral `Q_0.90`-gated EVT GPD upper-tail bump, gated strictly behind **`GATE_V_HYBRID_HAR_GAS_VOL`** against all four references (`RV60`, `HAR-CJ`, `EWMA94`, AND reproduced `R6 N_M1`) before any Stage-2 non-capping `[0.25, 1.00]` sizing around `sigma_target = 0.35` is permitted.

> *Can a strictly own-market hybrid `5m HAR-CJ + Student-t GAS(1,1) + Q_0.90-EVT` model simultaneously beat ALL FOUR references (`RV60`, `HAR-CJ`, `EWMA94`, `R6 N_M1`) on both overall QLIKE AND top-10% crash-tail QLIKE to unlock non-capping `[0.25, 1.00]` tail sizing?*

## 2. Algorithm Specification

- **Strictly Own-Market Expanding Maturity-Purged Folds:** True adjacent `300s` (`5m`) and `1h` bars only (`zero` cross-asset predictors, `zero` synthetic gap carry-forward); training observations strictly obey `maturity_ts = origin_ts + 86400 < fold_start_ts`.
- **Three-Stage Hybrid Forecast (`V_M1_HAR_CJ_GAS_EVT_BLEND`):**
- **Unweighted `5m HAR-CJ` Offset Backbone (`HAR_CJ_RIDGE_PENALTY_V = 0.01`):** 6 standardized features `[ln BV_1d, ln BV_7d, ln BV_30d, ln(1+J^-_24h/BV_1d), ln(1+J^+_24h/BV_1d), ln(1+J_7d/BV_7d)]`.
- **Orthogonalized `GAS(1,1)` + `4h` Bipower Innovation Offset:** Student-$t$ `GAS(1,1)` (`nu in [3, 30]`, `phi in [0.85, 0.9995]`, `kappa in [0.005, 0.25]`) with inner purged 80/20 ridge grid `lambda_GAS in {0.05, 0.25, 1.0, 5.0}` on 4 orthogonalized innovations.
- **Quiet-Day-Neutral `Q_0.90`-Gated Hosking–Wallis PWM EVT GPD Bump:** Training stress gate `q_{s,0.90} = max(1.0, Q_0.90(z_{s,tr}))` ensures the EVT multiplier is identically `0` on the quiet 90% of days (`EVT_MAX_SHAPE_XI_V = 0.45`, `EVT_MAX_DELTA_UPLIFT_V = 0.35`), followed by multiplicative QLIKE unbiasedness calibration `c_cal = mean_tr(Y / V_raw)`.
- **Hard Precommitted Stopping Gate (`GATE_V_HYBRID_HAR_GAS_VOL`, `B = 9,999`, `seed = 20261225`):** Requires ALL 4 clauses against ALL 4 references (`RV60`, `HAR-CJ`, `EWMA94`, `R6 N_M1`): (`G1`) `p_30d <= 0.05`, `p_60d <= 0.10`, `30d 95% CI low > 0`; (`G2`) `>= +1.50%` vs `RV60` and `> 0%` vs all 4 refs; (`G3`) beats `24h`-stale placebo; (`G4`) `delta_tail10_qlike > 0` vs ALL 4 refs.
- **Pre-Registered Stage-2 Non-Capping Tail Sizer (`sigma_target = 0.35`, `[0.25, 1.00]`, Gated Off):** `m_tail = clip(0.35 / max(w_raw * sigma_hat, 1e-12), 0.25, 1.00)` preserving `exact-zero` native parity during calm regimes (`w_raw * sigma_hat <= 0.35`) while attenuating true EVT tail spikes down to `0.25x`.
- **Matrix Coverage (`308` cells: `R7-V-0001..0308`):** `118` verified Stage-1 + `188` `GATED_OFF_FORECAST_FAIL` Stage-2 + `2` Hyperliquid blocked (`0` failed, `0` skipped).

## 3. Mathematical Formulation

### 3.1 Stage-1 Hybrid `5m HAR-CJ` + Student-$t$ `GAS(1,1)` + `Q_0.90`-EVT Forecast

$$
\hat{\eta}_{\text{HAR},t} = \hat{\beta}_0 + z_{\text{HAR},t}^\top \hat{\beta}_{\text{HAR}}, \qquad x_{\text{HAR},t} = \Big[\ln BV_{1\text{d},t},\; \ln BV_{7\text{d},t},\; \ln BV_{30\text{d},t},\; \ln\!\big(1 + \tfrac{J_{24\text{h},t}^-}{BV_{1\text{d},t}}\big),\; \ln\!\big(1 + \tfrac{J_{24\text{h},t}^+}{BV_{1\text{d},t}}\big),\; \ln\!\big(1 + \tfrac{J_{7\text{d},t}}{BV_{7\text{d},t}}\big)\Big] \tag{1}
$$

$$
\hat{\eta}_{\text{HAR+GAS},t} = \hat{\eta}_{\text{HAR},t} + \hat{\gamma}_0 + z_{g,t}^\top \hat{\gamma}, \qquad g_t = \Big[\ln\hat{V}_{\text{GAS},24\text{h},t} - \ln BV_{1\text{d},t},\; \ln BV_{4\text{h},t} - \ln BV_{1\text{d},t},\; \ln(1 + U_{\text{GAS},24\text{h},t}^-),\; \ln\!\big(1 + \tfrac{2RS_{24\text{h},t}^-}{BV_{1\text{d},t}}\big) - \ln\!\big(1 + \tfrac{J_{24\text{h},t}^-}{BV_{1\text{d},t}}\big)\Big] \tag{2}
$$

$$
\hat{V}_{V\_M1,t} = c_{\text{cal}} \exp(\hat{\eta}_{\text{HAR+GAS},t})\Big(1 + \delta_{\text{EVT}}\, E_{\text{EVT}}\,\tanh\!\big(0.5\max(0,\; z_{s,t} - q_{s,0.90})\big)\Big), \qquad \operatorname{QLIKE}(Y_t, h_t) = \frac{Y_t}{h_t} - \ln\frac{Y_t}{h_t} - 1 \tag{3}
$$

### 3.2 Pre-Registered Stage-2 Non-Capping Tail-Aware Multiplier (Gated Off at Stage 1)

$$
m_{\text{tail},M,t} = \operatorname{clip}\!\left(\frac{0.35}{\max(w_{\text{raw},t}\cdot\sqrt{365.25\,\hat{V}_{24\text{h},M,t}},\; 10^{-12})},\; 0.25,\; 1.00\right), \qquad w_{\text{sized},M,t} = w_{\text{raw},t}\cdot m_{\text{tail},M,t} \tag{4}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $BV_{1\text{d}}, BV_{7\text{d}}, BV_{30\text{d}}$ | Multi-horizon strictly own-market `5m` adjacent Bipower continuous variations |
| $J_{24\text{h}}^-, J_{24\text{h}}^+, RS_{24\text{h}}^-$ | Own-market negative/positive jump variations and downside realized semivariance |
| $\hat{V}_{\text{GAS},24\text{h}}, U_{\text{GAS},24\text{h}}^-$ | Heavy-tailed `1h` Student-$t$ `GAS(1,1)` variance forecast and negative bounded score innovation |
| $q_{s,0.90}, E_{\text{EVT}}, c_{\text{cal}}$ | Training 90th-percentile stress gate, PWM GPD expected exceedance uplift, and multiplicative QLIKE unbiasedness factor |
| $m_{\text{tail},M,t} \in [0.25, 1.00]$ | Non-capping one-sided tail attenuation multiplier centered at `P150`'s natural `0.35` volatility budget |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D, Stage-1 Gated Off) — GATE_V_HYBRID_HAR_GAS_VOL G1/G2/G3 PASS, G4 FAIL (188 Stage-2 cells emitted GATED_OFF_FORECAST_FAIL, p_Holm_input = 1.0000, p_RW = 1.0000) — Verified Breakthrough R7_DISC_5 (Part 1): V_M1 statistically beat ALL 4 own-market references on overall [t_exec, t_0+24h] QLIKE on both XBTUSD (0.465431, +26.31% vs RV60, +2.35% vs HAR-CJ, +3.53% vs R6 N_M1, max p_30d = 0.0022) and frozen ETHUSD (0.350949, +3.73% vs HAR-CJ, max p_30d = 0.0021), completely curing Round 6's quiet-day HAR-CJ loss before halting honestly on G4 top-10% tail QLIKE (-0.033663 vs R6 N_M1)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
2. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in the Measurement, Modeling, and Forecasting of Return Volatility.* Rev. Econ. Stat., 89(4), 701–720 (`ABD-2007-HARCJ`, DOI: `10.1162/rest.89.4.701`).
3. **Sévi, B. (2014).** *Forecasting the Volatility of Crude Oil Futures Using Intraday Data.* Eur. J. Oper. Res., 235(3), 643–659 (`SEVI-2014-SJV`, DOI: `10.1016/j.ejor.2014.01.019`).
4. **Patton, A. J. (2011).** *Volatility Forecast Comparison Using Imperfect Volatility Proxies.* Journal of Econometrics, 160(1), 246–256 (`PATTON-2011-QLIKE`, DOI: `10.1016/j.jeconom.2010.03.034`).
5. **Scaillet, O., Treccani, A., & Trevisan, C. (2018/2020).** *High-Frequency Jump Analysis of the Bitcoin Market.* J. Financ. Econom., 18(2), 209–232 (`R668-0071`, DOI: `10.1093/jjfinec/nby013`).
6. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
8. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
9. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
10. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
11. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Rev. Econ. Stat., 97(3), 683–697 (`R668-0227`, explicitly logged `MISSING_LOCAL_FILE` in Round 7; DOI: `10.1162/REST_a_00503`).
12. **Creal, D., Koopman, S. J., & Lucas, A. (2013).** *Generalized Autoregressive Score Models with Applications.* J. Appl. Econom., 28(5), 777–795 (`CKL-2013-GAS`, DOI: `10.1002/jae.1279`).
13. **McNeil, A. J., & Frey, R. (2000).** *Estimation of Tail-Related Risk Measures for Heteroscedastic Financial Time Series: An Extreme Value Approach.* J. Empir. Finance, 7(3–4), 271–300 (`MCNEIL-FREY-2000-EVT`, DOI: `10.1016/S0927-5398(00)00012-8`).
14. **Hosking, J. R. M., & Wallis, J. R. (1987).** *Parameter and Quantile Estimation for the Generalized Pareto Distribution.* Technometrics, 29(3), 339–349 (DOI: `10.1080/00401706.1987.10488243`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026arges,
  author      = {{Black Candle Research}},
  title       = {Arges: Round 7 Family V — Hybrid 5m HAR-CJ + Student-t GAS(1,1) + EVT GPD Tail-Blend Volatility Engine \& Non-Capping Tail-Aware Sizer},
  institution = {Black Candle Research},
  number      = {BCR-WP-126},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round7-v-hybrid-5m-har-cj-gas-evt-sizer/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-125 Sophrosyne](./round7-u-wasserstein-dro-cvar-and-nco.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-127 Palinurus →](./round7-w-dynamic-cartea-jaimungal-maker.md)
