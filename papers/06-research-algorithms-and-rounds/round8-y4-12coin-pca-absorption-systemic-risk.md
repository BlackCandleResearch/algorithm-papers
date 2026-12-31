[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Laocoon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round8-y4-12coin-pca-absorption-systemic-risk/)

# BCR-WP-132 · Laocoon

**Round 8 Family Y4 — Track B 12-Coin PCA Absorption Ratio Systemic Risk & Y4 Absorption Crash Gate (Kritzman–Li–Page–Rigobon 2011)**

*Laocoon — The Systemic-Absorption Contagion Sentinel*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-132` |
| **Designation** | **Laocoon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC causal 60d Ledoit–Wolf correlation eigenspectrum (N_t >= 4 active coins) forecasting maturity-purged 14d forward systemic crash loss (>= 12%) |
| **Universe** | CANONICAL_12COIN_USD — XBTUSD, ETHUSD (trial-01/) + 10 unseen Kraken USD coins (trial-02-multiasset-pre2025/, < 2025-01-01T00:00:00Z) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Laocoon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round8-y4-12coin-pca-absorption-systemic-risk/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

One-dimensional equity-curve guards (`Ajax` Page–CUSUM, `Diomedes` Chop-Damped Vol-SPRT) react only after portfolio equity has already entered `-12% / -22%` drawdown, while Round 5 Family I (`Tisiphone`, 2-coin `5m` Hawkes jump intensity) failed `GATE_I` (`BSS = -0.205%`). Across a `12`-coin cross-section, Kritzman, Li, Page & Rigobon (2011) proposed that systemic fragility surfaces ex-ante when the top $`k`$ eigenvalues of the cross-asset correlation matrix absorb an abnormally rising share of total variance (`Absorption Ratio` $`AR_t`$ and standardized shift $`\Delta AR_t`$).

**Round 8 Family Y4 (Laocoon)** subjects causal `60d` Ledoit–Wolf top-2 PCA Absorption Ratio shifts conditioned on negative `15d` market drift (avoiding upside alt-season false alarms) to a hard four-clause Stage-1 predictive gate (`GATE_Y4_ABSORPTION_CRASH`) prior to allowing any Stage-2 directional throttle evaluation.

> *Does the causal 12-coin `60d` Ledoit–Wolf top-2 PCA Absorption Ratio shift $`\Delta AR_t`$ (conditioned on negative `15d` market drift) forecast maturity-purged `14d` forward systemic crash drawdowns (`>= 12%`) strictly better than `Vol60` and stale-`30d` placebos to clear `GATE_Y4_ABSORPTION_CRASH` and improve Stage-2 portfolio risk-adjusted returns?*

## 2. Algorithm Specification

- **Causal `60d` Ledoit–Wolf Shrunk Correlation Eigenspectrum:** At each daily `20:00 UTC` close $`t`$ across active eligible coins $`\mathcal{A}_t`$ ($`N_t = \vert \mathcal{A}_t\vert \ge 4`$, `warmup_days = 180`), computes positive-definite shrunk correlation $`C_{\text{LW},60\text{d},t} = (1-\delta_t) C_{s,t} + \delta_t I_{N_t}`$ and descending eigenvalues $`\lambda_{1,t} \ge \dots \ge \lambda_{N_t,t} \gt 0`$.
- **Absorption Ratio & Standardized Shift:** Computes $`AR_t`$ (`k = 2` primary; `k in {1, 3}` and spectral-entropy effective rank `Y4_M5` in Stage-1 sensitivity) and standardized shift $`\Delta AR_t = (AR_{15\text{d},t} - AR_{252\text{d},t}) / \max(\sigma(AR_{252\text{d},t}), 10^{-6})`$.
- **Hard Four-Clause Stage-1 Gate (`GATE_Y4_ABSORPTION_CRASH`, `R8-Y4-0073`):** Evaluated over `n = 2,178` maturity-purged (`t + 14d <= eval_t`) daily observations on `wf_2019_2024`:
- `G1`: `BSS > 0` vs climatology AND `AUROC > 0.55`.
- `G2`: Positive conditional `14d` crash-loss lift with Politis–Romano stationary bootstrap `p_30d <= 0.05`.
- `G3`: Strictly lower Brier score than BOTH `Y4_M0_STAGE1_VOL60_PLACEBO` and `Y4_M0C_STAGE1_STALE30D_ABSORPTION_PLACEBO` (`p_30d <= 0.05`).
- `G4`: Non-inferior to equal pairwise correlation (`Y4_M0B`) AND strictly higher alarm precision than undirectional `Y4_M0D`.
- **Stage-2 Directional Throttle (Gated Off Upon `GATE_Y4 == FAIL`):** Smooth multiplier $`m_{AR}(t) \in [0.35, 1.00]`$ when $`\Delta AR_t \gt 0.50 \land r_{M,15\text{d},t} \lt 0`$, standalone (`Y4_P1`) and paired zero-decay $`\min(m_{AR}, m_{\text{ChopSPRT}}) \cdot w_{\text{base}}`$ (`Y4_S1`).
- **Matrix Coverage (`245` pre-registered cells: `R8-Y4-0001..0245`):** `73 VERIFIED` (Stage 1) + `172 GATED_SKIPPED` (`GATED_OFF_FORECAST_FAIL`, Stage 2) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Ledoit–Wolf Shrunk Correlation & Kritzman–Li–Page–Rigobon Absorption Ratio ($`AR_t`$)

```math
C_{\text{LW},60\text{d},t} = (1 - \delta_t)\,C_{s,60\text{d},t} + \delta_t I_{N_t}, \qquad \lambda_{1,t} \ge \lambda_{2,t} \ge \dots \ge \lambda_{N_t,t} > 0 \tag{1}
```

```math
AR_t = \frac{\sum_{j=1}^{\min(k, N_t - 1)} \lambda_{j,t}}{\sum_{j=1}^{N_t} \lambda_{j,t}} \quad (k = 2), \qquad \Delta AR_t = \frac{\overline{AR}_{15\text{d},t} - \overline{AR}_{252\text{d},t}}{\max\!\left(\sigma(AR_{252\text{d},t}),\, 10^{-6}\right)} \tag{2}
```

### 3.2 Stage-1 Maturity-Purged Crash Target & Stage-2 Directional Multiplier

```math
Y_{t}^{\text{crash}} = \mathbf{1}\!\left(L_{M, t \to t+14} \ge 0.12\right), \qquad \text{BSS} = 1 - \frac{\text{BS}(\hat{p})}{\text{BS}(\bar{p}_{\text{clim}})} \tag{3}
```

```math
m_{AR}(t) = \begin{cases} 1.0, & \text{if } r_{M,15\text{d},t} \ge 0 \;\lor\; \Delta AR_t \le 0.50, \\ \operatorname{clip}\!\left(1.0 - \gamma_{AR}(\Delta AR_t - 0.50),\, 0.35,\, 1.00\right), & \text{otherwise.} \end{cases} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`C_{\text{LW},60\text{d},t}, \lambda_{j,t}`$ | `60d` Ledoit–Wolf shrunk correlation matrix across $`N_t \ge 4`$ active coins and its descending eigenvalues |
| $`AR_t, \Delta AR_t`$ | Top-$`k`$ (`k = 2`) PCA Absorption Ratio and standardized `15d`-vs-`252d` Absorption Shift |
| $`Y_t^{\text{crash}}, \text{BSS}`$ | Maturity-purged `14d` forward systemic crash indicator (`>= 12%` market drawdown) and Brier Skill Score vs climatology |
| $`m_{AR}(t), r_{M,15\text{d},t}`$ | Directional Stage-2 exposure multiplier (`[0.35, 1.00]`) gated strictly to downward `15d` cross-coin drift |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D, Stage-1 Gated Off) — Halted honestly at precommitted Stage-1 gate GATE_Y4_ABSORPTION_CRASH == FAIL (R8-Y4-0073: G1 = False [BSS = -3.593%, AUROC = 0.5034], G2 = False [p_30d = 0.1401], G3 = False [p_vs_vol60 = 1.0000], G4 = True [beat Vol60 alarm precision 28.21% vs 19.54%]); all 172 Stage-2 cells emitted GATED_OFF_FORECAST_FAIL, clamped at p_holm_input = 1.0000 (Holm M_R8 = 6, RW StepM = 1.0000, Obj-1 FAIL, Obj-2 FAIL 0/5, live_enabled = false). Verified Breakthrough R8_DISC_6: Falsified standalone unconditional systemic crash timing while proving that when paired inside Y5_P1 as a joint tail co-jump filter with Chop-Damped Vol-SPRT, PCA Absorption added standardized notional LOO lift and cut CROSS_ASSET_CORR_98_SPIKE P95 MaxDD by 8.11 pp!
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
2. **Laloux, L., Cizeau, P., Bouchaud, J.-P., & Potters, M. (1999).** *Noise Dressing of Financial Correlation Matrices.* Phys. Rev. Lett., 83(7), 1467–1470 (`LALOUX-1999-RMT`, DOI: `10.1103/PhysRevLett.83.1467`).
3. **Bun, J., Bouchaud, J.-P., & Potters, M. (2017).** *Cleaning Large Correlation Matrices: Tools from Random Matrix Theory.* Phys. Rep., 666, 1–109 (`BBP-2016-CLEAN-CORR`, DOI: `10.1016/j.physrep.2016.10.005`).
4. **Wei, Z., et al. (2026).** *High-Dimensional Factor Structure and Systemic Risk Contagion.* (`WEI-2026-FACTOR-SYSRISK`).
5. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
6. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
8. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
9. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
10. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
11. **Kritzman, M., Li, Y., Page, S., & Rigobon, R. (2011).** *Principal Components as a Measure of Systemic Risk.* Journal of Portfolio Management, 37(4), 112–126 (`KLPR-2011-ABSORPTION`, DOI: `10.3905/jpm.2011.37.4.112`).
12. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`, ISBN: `978-0070340022`).
13. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026laocoon,
  author      = {{Black Candle Research}},
  title       = {Laocoon: Round 8 Family Y4 — Track B 12-Coin PCA Absorption Ratio Systemic Risk \& Y4 Absorption Crash Gate (Kritzman–Li–Page–Rigobon 2011)},
  institution = {Black Candle Research},
  number      = {BCR-WP-132},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round8-y4-12coin-pca-absorption-systemic-risk/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-131 Antilochus](./round8-y3-12coin-cross-sectional-residual-momentum.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-133 Agamemnon →](./round8-y5-12coin-24sleeve-flagship-and-3000path-stress.md)
