[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round12-hl6-hydra-hl-prime-shadow-router-copula20k.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round12-hl6-hydra-hl-prime-shadow-router-copula20k/)

# BCR-WP-160 · Orion

**Round 12 Family HL6 — HYDRA-HL-PRIME, 9/9 Shadow Ops Cert, Purged CPCV & 20,000-Path Clayton Copula Stress**

*Orion — The Constellation Hunter of Multi-Venue Shadow Order Books*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-160` |
| **Designation** | **Orion** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Unified multi-clock HYDRA-HL-PRIME organism + standalone shadow_paper_r12_hl/ streaming engine + 20,000-path 10-regime Marshall–Olkin Clayton copula stress |
| **Universe** | 12-coin pre-2025 Kraken vaults + real Hyperliquid meta/spotMeta/l2Book/funding public schemas (holdout_rows_parsed == 0, SHADOW_PAPER_ONLY) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round12-hl6-hydra-hl-prime-shadow-router-copula20k.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round12-hl6-hydra-hl-prime-shadow-router-copula20k/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 12 Family HL6 (Orion)** synthesizes all five preceding Hyperliquid modules (`HL1–HL5`) plus all Phase 11 empirical upgrades (`>= 75%` undiluted Core floor curing R11 `H6_EG`'s `standardized notional` dilution, `StaticBearBullOnlyHWMController`, `DynamicSpotPerpSelector`, and `HYDRA-SENSE` bear-perp hedging) into **`HYDRA-HL-PRIME`**, then subjects it to an institutional verification gauntlet: `9/9` real-schema `shadow_paper_r12_hl/` ops certification, `252`-combination Purged CPCV/PBO, `V7` anytime-valid E-Values, and `20,000`-path 10-regime Clayton lower-tail copula crisis stress.

> *Does the unified `HYDRA-HL-PRIME` architecture maintain `exact-zero` streaming parity and `< 50 ms` p99 shadow latency on real Hyperliquid metadata while surviving `20,000` Clayton lower-tail crisis paths, and what residual structural weaknesses remain for Phase 13?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `core_budget_floor = 0.80`, `dd_max = 0.22`, `bear_max_short_weight = 0.30`.
- **9/9 Shadow Ops Certification (`shadow_paper_r12_hl/`):** Verifies `standardized notional` min-notional & `szDecimals` across 12 coins, `ALO`/`IOC` DFA conservation, monotonic millisecond nonce & cancel-storm token bucket (with unconditional protective-stop bypass), live `meta`/`spotMeta` schema drift watchdog (`REAL_CAPTURED_HL_META`), SHA-256 crash-restart idempotency & FIFO CSV recon, **`p99 = 0.1124 ms <= 50 ms`**, **`exact-zero` batch-streaming parity**, and `0` AST violations across `18` modules.
- **20,000-Path Clayton Copula Stress:** `10` regimes × `2,000` paths (`seed = 20261229`) with exact lower-tail dependence $\lambda_L = 2^{-1/\theta} > 0.70$ and standardized Student-$t$ ($\nu = 3$) marginals.
- **Unpruned Matrix Coverage (`137` cells):** `133 VERIFIED` (`128` pre-2025 + `5` retro) + `4 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Undiluted Core Budget Floor & Marshall–Olkin Clayton Lower-Tail Copula

$$
w_{\text{core},t} \ge \max(0.75,\; w_{\text{floor}} = 0.80), \qquad w_{\text{sat},t} \le 1 - w_{\text{core},t} \tag{1}
$$

$$
C_\theta(u_1, \dots, u_d) = \left( \sum_{i=1}^d u_i^{-\theta} - d + 1 \right)^{-1/\theta}, \qquad \lambda_L = 2^{-1/\theta} > 0.70 \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $w_{\text{floor}}, \text{dd}_{\max}, w_{\text{short,max}}$ | Frozen Core floor (`0.80`), static-bear DD cap (`0.22`), and bear-perp cap (`0.30`) |
| $C_\theta, \lambda_L$ | Clayton copula generator parameter $\theta$ and exact lower-tail crash dependence $\lambda_L > 0.70$ |
| $\text{PBO}$ | Purged CPCV (`10` splits, `5` test groups, `252` combos, `purge=5d`, `embargo=5d`) Probability of Backtest Overfitting |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_Holm = 1.0000, p_RW (60d) = 0.9719); Objective-2 NOT_QUALIFIED (3/5 checks passed). Flagship Synthesis & Shadow Certification: Top R12 wf_2019_2024 CER_5 = +0.93%, segregated 2025–2026 crash champion, 9/9 Shadow Ops PASS (p99 = 0.1124 ms,0.00 parity), Purged CPCV PBO = 17.06%, and 20,000-path Clayton copula (95.06% survival; Spot-Only 96.81%) uncovering the SIDEWAYS_CHOP_24M_WHIPSAW vulnerability (50.85% vs 68.20%) directly inspiring Round 13 L1.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
2. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (DOI: `10.1007/s11579-016-0162-z`)
3. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* (DOI: `10.1080/1350486X.2018.1434009`)
4. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (DOI: `10.1214/23-STS894`)
5. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
8. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
9. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
10. **Marshall, A. W., & Olkin, I. (1988).** *Families of Multivariate Distributions.* J. Am. Stat. Assoc., 83(403), 834–841 (DOI: `10.1080/01621459.1988.10478671`).
11. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Mathematical Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).
12. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
13. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
14. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026orion,
  author      = {{Black Candle Research}},
  title       = {Orion: Round 12 Family HL6 — HYDRA-HL-PRIME, 9/9 Shadow Ops Cert, Purged CPCV \& 20,000-Path Clayton Copula Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-160},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round12-hl6-hydra-hl-prime-shadow-router-copula20k/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-159 Orestes](./round12-hl5-hl-lowfee-h3-exit-h2-alpha-staticbear-hwm.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-161 Orthrus →](./round13-l1-rvine-contagion-dy-spillover-chop-gate.md)
