[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round18-u4-exhaustive-cpcv-6221-and-romano-wolf-spa-5000.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round18-u4-exhaustive-cpcv-6221-and-romano-wolf-spa-5000/)

# BCR-WP-196 · Astraea

**Round 18 Stages 5 & 6 — Exhaustive Purged CPCV (16×3, 18×3, 20×4 = 6,221 Splits) & 5,000-Perm Stationary Block Bootstrap + Romano–Wolf StepM + Hansen SPA**

*Astraea — The Star-Maiden of Impartial Scales, Six-Thousand Purged Folds, and Family-Wise Proof*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-196` |
| **Designation** | **Astraea** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily return matrix aligned across all 16 Stage 1–2 headline arms vs BTC Buy & Hold control (avg_block_len = 10d, embargo_days = 7d) |
| **Universe** | 16 multi-clock and multi-universe Round 18 arms (C7_1d, C7_4h, C7_TOP_6_4h, HYDRA_ULTRA_12H_META, 8h/12h phases, ALL_12) benchmarked against sealed pre-2025 BTC/USD Buy & Hold |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round18-u4-exhaustive-cpcv-6221-and-romano-wolf-spa-5000.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round18-u4-exhaustive-cpcv-6221-and-romano-wolf-spa-5000/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 18 Stages 5 & 6 (`U4`, Astraea)** elevate Black Candle's multiple-testing and overfitting firewall by two orders of magnitude: replacing Round 17's `66`-split `12×2` CPCV with **`6,221` exhaustive high-order purged combinatorial splits** (`16×3 = 560`, `18×3 = 816`, `20×4 = 4,845`, `7d` bilateral embargo) and running **`5,000` Politis–Romano stationary block bootstrap permutations** (`avg_block_len = 10d`) with step-down **Romano–Wolf StepM** family-wise error control and **Hansen's SPA** test on exact quadratic `CER_5` utility differentials against `BTC/USD` Buy & Hold.

> *After controlling for 16 competing multi-clock / multi-universe arms under `6,221` purged combinatorial splits and `5,000` dependent block-bootstrap draws, which Round 18 arms exhibit statistically significant outperformance (`p_adj < 0.05`) and non-degenerate OOS rank stability?*

## 2. Algorithm Specification

- **Exhaustive Vectorized Purged CPCV (`run_parallel_cpcv`):** Partitions the aligned `(T, 16)` return matrix into $N \in \{16, 18, 20\}$ contiguous blocks, selects all $\binom{N}{k}$ test combinations ($k \in \{3, 4\}$), purges a symmetric `7`-day embargo around every test boundary (`[s - 7, e + 7)`), selects the in-sample `CER_5` leader $m^* = \arg\max_m \operatorname{CER}_5^{\text{IS}}(m)$, evaluates its OOS rank $\omega_c \in (0, 1)$, and accumulates $\text{PBO} = \Pr(\operatorname{logit}(\omega_c) < 0)$ and $\Pr(\operatorname{CER}_5^{\text{OOS}} < 0)$.
- **Exact Quadratic-Utility Stationary Block Bootstrap (`run_parallel_bootstrap_romano_wolf`):** Transforms daily returns into per-day quadratic certainty-equivalent utility $u_{t,m} = r_{t,m} - 2.5(r_{t,m} - \bar{r}_m)^2$ (whose annualized mean equals exact `CER_5`), forms centered differentials $d_{t,m} - \bar{d}_m$ against `BTC B&H`, resamples circular geometric blocks (`p_stop = 1/10`), and enforces monotonic step-down Romano–Wolf adjusted $p$-values plus Hansen SPA $p_{\text{SPA}}$.
- **Honest Scientific Finding:** While `4 / 16` arms clear strict FWER `< 0.05` and Hansen SPA clears at `p = 0.03059`, `PBO` sits honestly at `27.94%–33.04%` (with `P05` OOS `CER_5` `-12.90%..-18.27%` in adverse regime splits), proving meaningful selection variance remains across 16 correlated arms.

## 3. Mathematical Formulation

### 3.1 Purged CPCV Logit & Quadratic-Utility Romano–Wolf / Hansen SPA

$$
\lambda_c = \ln\!\left(\frac{\omega_c}{1 - \omega_c}\right), \qquad \operatorname{PBO} = \frac{1}{|\mathcal{C}|}\sum_{c \in \mathcal{C}} \mathbf{1}(\lambda_c < 0), \qquad |\mathcal{C}| \in \{560,\, 816,\, 4845\} \tag{1}
$$

$$
u_{t,m} = r_{t,m} - \frac{\gamma}{2}(r_{t,m} - \bar{r}_m)^2 \;\;(\gamma = 5), \qquad d_{t,m} = u_{t,m} - u_{t,\text{BTC}}, \qquad t_m = \frac{\bar{d}_m}{\hat{s}_{d,m}/\sqrt{T}} \tag{2}
$$

$$
p_m^{\text{RW}} = \max_{j \le \text{rank}(m)} \frac{1 + \sum_{b=1}^{5000} \mathbf{1}\!\left(\max_{k \in \mathcal{R}_j} t_{k}^{*(b)} \ge t_{(j)}\right)}{5001}, \qquad p_{\text{SPA}} = \frac{1 + \sum_{b=1}^{5000} \mathbf{1}\!\left(\max_k t_k^{*(b)} \ge \max_k t_k\right)}{5001} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\omega_c, \lambda_c$ | Relative OOS `CER_5` rank of the IS-winning arm on purged split $c$ and its log-odds $\lambda_c$ |
| $u_{t,m}$ | Per-day quadratic utility whose annualized mean $365.25\,\bar{u}_m \times 100\%$ equals exact `CER_5` |
| $p_m^{\text{RW}}, p_{\text{SPA}}$ | Monotonicity-enforced Romano–Wolf StepM FWER $p$-value and Hansen SPA global null $p$-value |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — HANSEN SPA & 4/16 ROMANO-WOLF FWER PASS (< 0.05) WITH HONEST CPCV PBO (27.94%–33.04%) (LIVE_ENABLED = False, ORDER_ROUTING_MODE = SHADOW_PAPER_ONLY) — Hansen SPA p = 0.03059 (obs_max_t = 1.9228, 5,000 perms); 4 arms clear Romano-Wolf FWER p_adj < 0.05: C7_1d (0.03059), C7_4h (0.03539), C7_TOP_6_4h (0.04099), HYDRA_ULTRA_12H_META (0.04959); CPCV_18x3 PBO = 27.94% (median OOS CER_5 +20.60%, Sharpe 1.449), CPCV_20x4 (4,845 splits) PBO = 30.05% (median OOS CER_5 +17.59%, P(OOS<0) = 18.47%).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
2. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
3. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`)
4. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (DOI: `10.1081/ETC-120028836`)
5. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (DOI: `10.1080/07474930802459016`)
6. **Hansen, P. R., Lunde, A., & Nason, J. M. (2011).** *The Model Confidence Set.* Econometrica, 79(2), 453–497 (DOI: `10.3982/ecta5771`)
7. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Statistical Science (DOI: `10.1214/23-STS894`)
8. **Oliveira, D. C., Guzman, G., & Firoozye, N. (2025).** *(Non-Parametric) Bootstrap Robust Optimization for Portfolios and Trading Strategies.* (DOI: `10.48550/arXiv.2510.12725`)
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Hansen, P. R. (2005).** *A Test for Superior Predictive Ability.* Journal of Business & Economic Statistics, 23(4), 365–380 (DOI: `10.1198/073500105000000063`).
11. **White, H. (2000).** *A Reality Check for Data Snooping.* Econometrica, 68(5), 1097–1126.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026astraea,
  author      = {{Black Candle Research}},
  title       = {Astraea: Round 18 Stages 5 \& 6 — Exhaustive Purged CPCV (16×3, 18×3, 20×4 = 6,221 Splits) \& 5,000-Perm Stationary Block Bootstrap + Romano–Wolf StepM + Hansen SPA},
  institution = {Black Candle Research},
  number      = {BCR-WP-196},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round18-u4-exhaustive-cpcv-6221-and-romano-wolf-spa-5000/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-195 Pyracmon](./round18-u3-nested-wf-6400-grid-and-7x7x7-3d-hypercubes.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-197 Eurybia →](./round18-u5-5billion-path-garch-evt-student-t-clayton-copula.md)
