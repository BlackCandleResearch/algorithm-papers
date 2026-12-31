[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round17-c7-iterative-math-synthesis-3iter-loo-cube.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round17-c7-iterative-math-synthesis-3iter-loo-cube/)

# BCR-WP-191 · Deucalion

**Round 17 Family C7 — Iterative Math-Tuned Grand Synthesis (Iter 1 -> Iter 2 -> Iter 3, 3/10 Tweaks Kept / 7/10 Rejected, 5-Variant LOO & 5×5 Cube)**

*Deucalion — The Flood-Tested Refiner of Three-Iteration Out-of-Fold Synthesis and Ablation Proof*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-191` |
| **Designation** | **Deucalion** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4h core clock regularized by causal 1d macro EMA150/200 permission (Tweak_3A, 3-day rebalance cadence; cross-checked on 15m/1h/4h/1d; G4 delta = 0.0) |
| **Universe** | 3-asset liquid crypto universe (BTC/USD, ETH/USD, SOL/USD) across 3 refinement iterations, 10 candidate tweaks, 5-variant LOO matrix, and 25-cell 5×5 perturbation cube (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round17-c7-iterative-math-synthesis-3iter-loo-cube.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round17-c7-iterative-math-synthesis-3iter-loo-cube/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 17 Family C7 (Deucalion)** is the scientific centerpiece of Phase 17's **3-Iteration Refinement Loop (`Iter 1 Baseline -> Iter 2 Mathematical Tweaks Dry-Run -> Iter 3 Regularized CPCV-Verified Final`)**. Starting from a clean synthesis of `V1` velocity (`65%`), `8-MA` ribbon (`25%`), and `F104` semivol (`10%`) sized by `P3` Yang–Zhang HAR-RV with `M1` Skorokhod bands and `P2` idle-cash carry sweep (`Iter 1`: `+27.94% CER_5`, `1.6783` Sharpe, `36.10%` MaxDD, `+15.86%` WF OOS), `C7` tested **10 explicit candidate math tweaks** strictly on pre-2025 Walk-Forward 2022–2024 OOS + `12×2` Purged CPCV (`0` peeks at quarantined 2025–2026!). **Exactly `3/10` tweaks passed** (`Tweak_2B` ER×Hurst conviction, `Tweak_2C` vol-climax gated asymmetric trim, `Tweak_3A` regularized 3-clock macro + conformal floor) and **`7/10` were honestly rejected** (including negative-control `Tweak_2F` fast scalper `-21.42 pp` / `313.5x` turnover and `Tweak_3D` fixed `+15%` TP cap `-6.14 pp`).

> *Can a disciplined, zero-cherry-picking 3-iteration out-of-fold refinement loop cut drawdown by nearly `8 pp`, lift WF OOS `CER_5` by `+3.01 pp`, prove `4/4` positive LOO ablations, and hold a `25/25` anti-overfit `5×5` parameter plateau?*

## 2. Algorithm Specification

- **3-Iteration Monotonic Trajectory (`Iter 1 -> Iter 2 -> Iter 3`):** `Iter 1` (`+27.94% CER_5`, `1.6783` Sharpe, `36.10%` DD, `+15.86%` WF OOS, `57.24x` turnover) -> `Iter 2` (`+2B + 2C`: `+29.17% CER_5`, `1.7219` Sharpe, `33.98%` DD, `+17.08%` WF OOS, `55.49x`) -> **`Iter 3 Final`** (`+2B + 2C + 3A`: **`+29.33% CER_5`**, `standardized notional` / `standardized notional` sweep, **`1.7531` Sharpe**, **`28.31%` MaxDD** (`-7.79 pp`), **`+18.87%` WF OOS** (`+3.01 pp`), `51.08x` turnover).
- **Honest `3/10` Keep vs `7/10` Reject Audit Ledger:** Kept `Tweak_2B` (`+0.73 pp CER_5`, `+1.14 pp` CPCV), `Tweak_2C` (`+0.37 pp CER_5`, `+0.13 pp` CPCV), and `Tweak_3A` (`+0.26 pp CER_5`, `+1.67 pp` WF OOS, **`-5.77 pp` MaxDD**). Honestly rejected `2A` (asym Skorokhod `-0.02 pp`), `2D` (BOCPD carry brake `-0.31 pp`), `2E` (hard BTC hazard exit `-3.82 pp`), `2F` (fast scalper `-21.42 pp`, `313.5x` churn), `3B` (Bellman-Skorokhod hybrid `-1.23 pp`), `3C` (HarTilt/YZ 50/50 blend `-0.20 pp`), and `3D` (fixed `+15%` TP cap `-6.14 pp`, proving convexity destruction).
- **`4/4` Positive LOO, `25/25` `5×5` Cube & Honest High-Trial DSR Disclosure:** Removing any single kept module lowers `CER_5` (`P2` carry `-3.39 pp`, `Tweak_2B` `-0.63 pp`, `Tweak_2C` `-0.35 pp`, `Tweak_3A` `-0.16 pp` & `+5.68 pp` DD). All **`25/25`** `5×5` perturbation cube cells (`target_vol in [0.22..0.34]` × `conformal_floor in [0.46..0.70]`) stay in a razor-flat **`+28.52%`..`+29.41%` `CER_5`** plateau (`100%` beat both `CTRL_R15_V1` and `CTRL_R16_P2`). Achieves **`DSR_T1 = 0.9985`** (`T1b = 0.9994`, `T2(360) = 0.9195`, honest full-archive `T4(82,750) = 0.4767` per ).

## 3. Mathematical Formulation

### 3.1 `C7` Iter 3 Final Score, Kept Tweaks (`2B + 2C + 3A`) & Regularized Allocation

$$
S^{\text{combo}}_{i,t} = 0.65\,\text{trend}^{\text{V1}}_{i,t} + 0.25\,R^{(8\text{-MA})}_{i,t} + 0.10\,s^{\text{F104}}_{i,t} \tag{1}
$$

$$
w^{\text{raw,Iter3}}_{i,t} = \operatorname{clip}\!\left(\mathbf{1}_{S^{\text{combo}}_{i,t} > 0.04}\cdot \operatorname{clip}\!\left(\frac{\sigma^*}{\max(\hat{\sigma}^{\text{YZ-HAR}}_{i,t}, 0.20)}, 0.12, 0.56\right)\cdot m_{\text{score}}\cdot m_{\text{shock}}\cdot \underbrace{m_H(\hat{H}_{i,t})\cdot m_{\text{ER}}(\text{ER}_{\text{geo}})}_{\text{Tweak 2B}}\cdot \underbrace{(0.5 + 0.5\,p^{\text{macro}}_{i,1d})\cdot d^{\text{conf}}_{i,t}}_{\text{Tweak 3A}},\; 0,\; 0.58\right) \tag{2}
$$

$$
w^{\text{final}}_{i,t} = \mathcal{T}_{\text{trim2C}}\left(\mathcal{R}_{\text{Skorokhod},\text{ATR3.2}}(w^{\text{raw,Iter3}}_{i,t})\right), \qquad \sigma^* = 0.28, \; d^{\text{conf}}_{\min} = 0.58 \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $S^{\text{combo}}_{i,t}$ | Weighted synthesis score blending `V1` velocity (`65%`), `8-MA` ribbon (`25%`), and `F104` ER-semivol (`10%`) |
| $m_H \cdot m_{\text{ER}}$ (`Tweak_2B`) | Multi-horizon Kaufman-ER × Local Hurst v3 conviction multiplier (`+0.63 pp` LOO lift) |
| $(0.5+0.5 p^{\text{macro}}_{1d}) d^{\text{conf}}$ (`Tweak_3A`) | Regularized `1d` macro EMA150/200 permission × adaptive conformal floor (`-5.68 pp` LOO DD reduction) |
| $\mathcal{T}_{\text{trim2C}}$ (`Tweak_2C`) | Vol-climax gated `35%` profit trim firing strictly at `gain >= 25%` AND `vol_z >= 2.5 sigma` (`31` trims, `+0.35 pp` LOO lift) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — HIGHEST R17 DSR_T1 (0.9985), 4/4 POSITIVE LOO & 25/25 5x5 CUBE BEATING R15 V1 & R16 P2 (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0055, Romano–Wolf p_adj = 0.0090, Holm (M=8) p_Holm = 0.0350, DSR_T1 = 0.9985 (T1b = 0.9994, T2 = 0.9195, T4(82,750) = 0.4767). Iter 1 (+27.94%, 36.10% DD) -> Iter 2 (+29.17%, 33.98% DD) -> Iter 3 Final standardized notional, CER_5 = +29.33%, Sharpe = 1.7531, MaxDD = 28.31%, WF OOS = +18.87%; 3/10 tweaks kept / 7/10 honestly rejected; 4/4 positive LOO; 25/25 5x5 cube cells (+28.52% to +29.41%) beat both R15 V1 & R16 P2; quarantined retro 2025–2026 standardized notional (24.77% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
2. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
3. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
4. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
5. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* NeurIPS (arXiv:2106.00170v3)
6. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* Annals of Statistics
7. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
8. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* Asia-Pacific Financial Markets / arXiv
9. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
10. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.* arXiv / Working Paper
11. **Harvey, C. R., Liu, Y., & Zhu, H. (2016).** *... and the Cross-Section of Expected Returns.* Rev. Financ. Stud., 29(1), 5–68.
12. **López de Prado, M. (2018).** *Advances in Financial Machine Learning.* Wiley (Purged & Embargoed CPCV).
13. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026deucalion,
  author      = {{Black Candle Research}},
  title       = {Deucalion: Round 17 Family C7 — Iterative Math-Tuned Grand Synthesis (Iter 1 -> Iter 2 -> Iter 3, 3/10 Tweaks Kept / 7/10 Rejected, 5-Variant LOO \& 5×5 Cube)},
  institution = {Black Candle Research},
  number      = {BCR-WP-191},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round17-c7-iterative-math-synthesis-3iter-loo-cube/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-190 Concordia](./round17-c6-bellman-wedge-vs-skorokhod-charon-statarb.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-192 Hera →](./round17-c8-hydra-omega-multiclock-5pod-rvine100k-wic-stdlib.md)
