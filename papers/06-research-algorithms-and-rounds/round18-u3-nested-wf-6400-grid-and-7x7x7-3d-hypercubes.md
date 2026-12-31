[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round18-u3-nested-wf-6400-grid-and-7x7x7-3d-hypercubes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round18-u3-nested-wf-6400-grid-and-7x7x7-3d-hypercubes/)

# BCR-WP-195 · Pyracmon

**Round 18 Stages 3 & 4 — Deep 6,400-Config Nested Expanding Walk-Forward Grid & 6 × (7×7×7) (2,058-Point) 3D Parameter Stability Hypercubes**

*Pyracmon — The Anvil-Forger of Six-Thousand Walk-Forward Trials and Three-Dimensional Plateaus*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-195` |
| **Designation** | **Pyracmon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 5 clocks in Stage 3 (4h, 8h_p0, 12h_p0, 12h_p4, 1d) & 6 champion cubes in Stage 4 (C7_12H_P0, C7_12H_P4, C7_4H, C7_8H_P0, C7_1D, C7_12H_KRAKEN_VIP) |
| **Universe** | 3-asset liquid core (BTC/USD, ETH/USD, SOL/USD) across hl_spot_4bp and kraken_vip_15bp on strictly pre-2025 sealed vaults (8 expanding 6-month OOS folds spanning 2021–2024) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round18-u3-nested-wf-6400-grid-and-7x7x7-3d-hypercubes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round18-u3-nested-wf-6400-grid-and-7x7x7-3d-hypercubes/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 18 Stages 3 & 4 (`U3`, Pyracmon)** eliminate parameter-cherry-picking concerns by exhausting a **`6,400`-configuration nested expanding-window walk-forward combinatorial grid** (`5` clocks × `5` target vols × `4` conformal floors × `4` rebalance cadences × `8` refinement-flag sets × `2` fee tiers) followed by **six full `7×7×7` (`343`-point, `2,058` total) 3D parameter stability hypercubes** across 14 forked CPU workers with zero pickle overhead (`136.42s` for Stage 3).

> *Do Round 17/18 `C7` performance gains reside on a wide, smooth 3D parameter plateau across `(target_vol, conformal_floor, rebalance_days)`, or do they collapse under modest parameter perturbations?*

## 2. Algorithm Specification

- **Stage 3 (`6,400`-Config Nested 8-Fold Walk-Forward Grid):** Evaluates `grid_tfs = [4h, 8h_p0, 12h_p0, 12h_p4, 1d]`, `target_vol in [0.20..0.36]`, `conformal_floor in [0.48..0.64]`, `rebalance_days in [1, 2, 3, 5]`, `8` toggle combinations (including `tweak_2a_asym_skorokhod`, `tweak_3b_bellman_skorokhod_hybrid`, `tweak_3c_hartilt_yz_blend`, and `use_c2c_reentry`), and `2` fee tiers (`hl_spot_4bp`, `kraken_vip_15bp`) across 8 strictly pre-2025 expanding 6-month OOS folds (`2021–2024`, starting at `30%` of sample).
- **Stage 4 (`6 × 343 = 2,058`-Point 3D Hypercubes):** Sweeps `target_vol in [0.18, 0.22, 0.25, 0.28, 0.31, 0.35, 0.40]`, `conformal_floor in [0.44, 0.49, 0.54, 0.58, 0.62, 0.67, 0.72]`, and `rebalance_days in [1, 2, 3, 4, 5, 6, 7]` on six champions (`C7_12H_P0`, `C7_12H_P4`, `C7_4H`, `C7_8H_P0`, `C7_1D`, `C7_12H_KRAKEN_VIP`) and benchmarks every point against `R15 V1` (`+17.50%`) and `R16 P2` (`+22.01%`).
- **Diagnostic Conformal-Floor Invariance Note:** On `1d` top Stage-3 rows (`G5638..G5734`, `tv=0.36`, `r=1`, `f5`), `conformal_floor` values `0.48–0.64` yield identical OOS `CER_5 = +30.29%` because daily conformal ratios stay above the floor — transparently documenting parameter slack rather than hiding it.

## 3. Mathematical Formulation

### 3.1 Nested Expanding-Fold OOS Score & 3D Hypercube Plateau Fraction

$$
\overline{\operatorname{CER}}_5^{\text{OOS}}(\theta) = \frac{1}{8}\sum_{k=1}^{8} \operatorname{CER}_5\!\left(\{r_t(\theta)\}_{t \in [s_k, e_k)}\right), \qquad \theta = (\sigma^*, c_{\text{floor}}, d_{\text{reb}}, \mathbf{f}) \in \Theta_{6400} \tag{1}
$$

$$
P_{>\tau}(\mathcal{C}) = \frac{1}{343}\sum_{(\sigma^*, c_{\text{floor}}, d_{\text{reb}}) \in \mathcal{G}_{7\times 7\times 7}} \mathbf{1}\!\left(\operatorname{CER}_5(\sigma^*, c_{\text{floor}}, d_{\text{reb}}) > \tau\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $[s_k, e_k)$ | Eight consecutive non-overlapping pre-2025 OOS folds spanning the final `70%` (`2021–2024`) of the sealed daily return series |
| $\mathcal{G}_{7\times 7\times 7}$ | `343`-point 3D Cartesian hypercube over `target_vol` (`0.18..0.40`), `conformal_floor` (`0.44..0.72`), and `rebalance_days` (`1..7`) |
| $\tau \in \{17.50\%, 22.01\%\}$ | Prior-round benchmark hurdles (`R15 V1` `+17.50%` and `R16 P2` `+22.01%` pre-2025 `CER_5`) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — BROAD 3D PLATEAU VERIFIED ON 1D & 4H, ZERO FRAGILE KNIFE-EDGES (LIVE_ENABLED = False, ORDER_ROUTING_MODE = SHADOW_PAPER_ONLY) — 6,400/6,400 configs positive OOS (top +30.29% OOS CER_5 on 1d, bottom honest floor +6.21% on 12h_p4 kraken_vip_15bp); 2,058 3D hypercube points prove C7_1D clears R15 V1 (+17.50%) on 100.0% of points and R16 P2 (+22.01%) on 85.7% (median +24.70%), C7_4H clears R15 V1 on 95.9% and R16 P2 on 67.1% (median +23.34%), while 8h/12h single clocks sit cleanly in +5.14%..+15.05%.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Deep, G., Deep, A., & Lamptey, W. (2025).** *Interpretable Hypothesis-Driven Trading: A Rigorous Walk-Forward Validation Framework.* (DOI: `10.48550/arXiv.2512.12924`)
2. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
3. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
4. **Oliveira, D. C., Guzman, G., & Firoozye, N. (2025).** *(Non-Parametric) Bootstrap Robust Optimization for Portfolios and Trading Strategies.* (DOI: `10.48550/arXiv.2510.12725`)
5. **Zarei, M., & MohammadpourAzari, A. (2026).** *Conformal Risk Certificates for Portfolio Optimization Under Uncertainty.* (DOI: `10.48550/arXiv.2611.14699`)
6. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* Annals of Statistics (DOI: `10.1214/23-AOS2276`)
7. **Pardo, R. (2008).** *The Evaluation and Optimization of Trading Strategies.* 2nd ed., Wiley.
8. **Harvey, C. R., Liu, Y., & Zhu, H. (2016).** *... and the Cross-Section of Expected Returns.* Review of Financial Studies, 29(1), 5–68.
9. **López de Prado, M. (2018).** *Advances in Financial Machine Learning.* Wiley.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pyracmon,
  author      = {{Black Candle Research}},
  title       = {Pyracmon: Round 18 Stages 3 \& 4 — Deep 6,400-Config Nested Expanding Walk-Forward Grid \& 6 × (7×7×7) (2,058-Point) 3D Parameter Stability Hypercubes},
  institution = {Black Candle Research},
  number      = {BCR-WP-195},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round18-u3-nested-wf-6400-grid-and-7x7x7-3d-hypercubes/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-194 Dodekatheon](./round18-u2-12coin-causal-universe-expansion-multiclock.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-196 Astraea →](./round18-u4-exhaustive-cpcv-6221-and-romano-wolf-spa-5000.md)
