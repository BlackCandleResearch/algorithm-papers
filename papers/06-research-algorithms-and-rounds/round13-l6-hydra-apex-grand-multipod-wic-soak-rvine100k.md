[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round13-l6-hydra-apex-grand-multipod-wic-soak-rvine100k.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l6-hydra-apex-grand-multipod-wic-soak-rvine100k/)

# BCR-WP-166 · Sarpedon

**Round 13 Family L6 — HYDRA-APEX Grand 7-Pod Synthesis, Pure-Stdlib WIC Drop-In, 4h Dual-Venue Live Soak, 10/10 Chaos & 100,000-Path R-Vine Stress**

*Sarpedon — The Seven-Column Commander of the Hundred-Thousand-Trial Siege*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-166` |
| **Designation** | **Sarpedon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Unified 7-Pod multi-clock decision machine (core_r13/ == wic_candidate_r13/ bit-for-bit) + 4.0h simultaneous public WS soak + 100k-path vectorized R-Vine stress |
| **Universe** | 12-coin pre-2025 Kraken vaults (holdout_rows_parsed == 0) + live public Kraken WS v2 & Hyperliquid WS (BTC, ETH, SOL, 0 exchange keys, SHADOW_PAPER_ONLY) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round13-l6-hydra-apex-grand-multipod-wic-soak-rvine100k.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l6-hydra-apex-grand-multipod-wic-soak-rvine100k/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 13 Family L6 (Sarpedon)** is the capstone architecture of Black Candle Phases 1–13: it fuses all seven orthogonal alpha/hedge/yield pods (`Trend Core >= 75%`, `Dispersion Sat`, `L2 Charon Funding Carry`, `L3 Kalman Stat-Arb`, `Flat Capitulation MR`, `L1 Chop-Gated Bear Perp Hedge`, and `Treasury Sweep`) behind four formal statistical meta-guards (`Xu–Xie` Regime-Conditional Conformal `OOD`, `POMDP` Optimal Stopping, `Shiryaev–Roberts` Alpha-Decay Kill-Switch, and `V7` E-Values), and delivers five complete Pre-WIC institutional readiness packages (`wic_candidate_r13/`, `4.0h` simultaneous dual-venue soak, `10/10` chaos suite, `100,000`-path `R-Vine` gauntlet, and ).

> *Can a 7-pod multi-venue `HYDRA-APEX` architecture achieve `exact-zero` pure-stdlib WIC drop-in parity, clear `10/10` dual-venue chaos at `< 50 ms` p99, complete a genuine `4.0h` simultaneous live L2 soak, and survive `100,000` asymmetric `R-Vine` crisis paths?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `core_budget_floor = 0.80`, `conformal_ood_alpha = 0.08`, `sr_decay_threshold = 40.0`.
- **7-Pod Allocation & 4 Meta-Guards:** Trend Core locked `>= 75%` (`80%` floor); Conformal `OOD` abstained `26/313` steps; POMDP triggered `0` stops; Shiryaev–Roberts logged `222` decay-alarm steps; `V7` final E-Value reached `1.97982`.
- **Pure-Stdlib WIC Drop-In (`wic_candidate_r13/`):** `5` files, max `362` LOC `<= 550`, AST-verified **0** `numpy`/`scipy`/`pandas` imports, `max_weight_diff = 0.000000`, **`max_equity_diff_usd = exact-zero`**.
- **Unpruned Matrix Coverage (`135` cells):** `132 VERIFIED` (`127` pre-2025 + `5` retro) + `3 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Asymmetric `R-Vine` Clayton Conditional Inverse & `Shiryaev–Roberts` / `V7` Meta-Guards

$$
h^{-1}(v \mid u; \theta) = \left( u^{-\theta}\left(v^{-\theta/(\theta+1)} - 1\right) + 1 \right)^{-1/\theta} \tag{1}
$$

$$
R_t = (1 + R_{t-1}) \cdot \Lambda_t, \qquad \tau_{\text{SR}} = \inf\{t \ge 1 : R_t \ge A_{\text{SR}} = 40.0\}, \qquad E_t = \prod_{u=1}^t \left(1 + \lambda_u (r_u - \mu_0)\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $h^{-1}(v \mid u; \theta)$ | Exact Clayton conditional inverse sampling `BTC -> ETH` (`theta=2.6`), `BTC -> MAJ_ALT` (`3.0`), `MAJ_ALT -> SMALL_ALT` (`3.4`) |
| $R_t, A_{\text{SR}}$ | `Shiryaev–Roberts` sequential alpha-decay statistic and frozen threshold (`40.0`) |
| $E_t$ | `V7` anytime-valid sequential E-Value wealth martingale (`final E = 1.97982`) |
| $\alpha_{\text{OOD}}$ | `Xu–Xie` regime-conditional conformal out-of-distribution abstention level (`0.08`; `26/313` abstentions) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9825, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9923, LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False); Objective-2 NOT_QUALIFIED (1/5). Top Round 13 Risk-Adjusted Synthesis & Full Pre-WIC Engineering Certification: Top R13 CER_5 (+0.12% @ 80bp, +0.31% @ HL 1.5bp) & lowest MaxDD_1m (44.51% / 44.27%), pure-stdlib wic_candidate_r13/ (5 files, max 362 LOC, 0 numpy/scipy/pandas, Zero-Drift Parity), 10/10 Dual-Venue Chaos PASS at p99 = 0.09075 ms, genuine 4.0h (14,400.2s) Dual-Venue Live Soak (1,606,539 Kraken book msgs / 2,364 HL L2 books / 25,365 HL trades), Purged CPCV PBO = 10.32%, and 99.999% (100.00% rounded) survival across 100,000 R-Vine multi-hazard paths (median MaxDD 24.68%).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
2. **Xu, C., & Xie, Y. (2023).** *Conformal Prediction for Time Series.* (DOI: `10.1109/tpami.2023.3272339`)
3. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* (arXiv: `2106.00170v3`)
4. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* (DOI: `10.1214/23-AOS2276`)
5. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* (DOI: `10.1137/s0040585x97985534`)
6. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (DOI: `10.1214/23-STS894`)
7. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
8. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
9. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
12. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).
13. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Mathematical Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026sarpedon,
  author      = {{Black Candle Research}},
  title       = {Sarpedon: Round 13 Family L6 — HYDRA-APEX Grand 7-Pod Synthesis, Pure-Stdlib WIC Drop-In, 4h Dual-Venue Live Soak, 10/10 Chaos \& 100,000-Path R-Vine Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-166},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l6-hydra-apex-grand-multipod-wic-soak-rvine100k/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-165 Phorcys](./round13-l5-fdr-pelt-vpoc-avwap-confluence.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-167 Tethys →](./round13-l7-regime-gated-bull-only-hwm-ratchet.md)
