[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round18-u2-12coin-causal-universe-expansion-multiclock.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round18-u2-12coin-causal-universe-expansion-multiclock/)

# BCR-WP-194 · Dodekatheon

**Round 18 Stage 2 — Full 12-Coin Causal Multi-Phase Universe Expansion (Core-3 vs Top-6 vs All-12 across 4h/8h/12h/1d)**

*Dodekatheon — The Twelve-Fold Olympian Council of Cross-Asset Multi-Clock Expansion*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-194` |
| **Designation** | **Dodekatheon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Multi-clock cross-universe evaluation (4h, 8h_p0, 12h_p0, 12h_p4, 12h_p8, 1d) on strictly aligned BTC-anchored grids |
| **Universe** | 3 nested Kraken pre-2025 universes: CORE_3 (BTC, ETH, SOL), TOP_6 (+XRP, LINK, ADA), and ALL_12 (CANONICAL_12_COINS, holdout_rows_parsed == 0 for every coin & native timeframe) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round18-u2-12coin-causal-universe-expansion-multiclock.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round18-u2-12coin-causal-universe-expansion-multiclock/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 18 Stage 2 (`U2`, Dodekatheon)** stress-tests Round 17's flagship `C7_ITER3_FINAL` synthesis engine beyond the 3-coin core (`BTC/USD`, `ETH/USD`, `SOL/USD`) into **6 major coins (`TOP_6`: `+XRP, LINK, ADA`)** and the **full canonical 12-coin Kraken universe (`ALL_12`)** across six clocks (`4h`, `8h_p0`, `12h_p0`, `12h_p4`, `12h_p8`, `1d`) with strict `holdout_rows_parsed == 0` verification on every asset and native series.

> *Does expanding `C7` Iter 3 from `3` core assets to `6` or `12` liquid coins increase risk-adjusted `CER_5`, or does altcoin tail volatility dilute quadratic utility unless compressed onto `8h`/`12h` clocks?*

## 2. Algorithm Specification

- **Strict Causal Late-Listing Eligibility (`build_aligned_custom_panel`):** Coins that begin trading after `2019-01-01` remain `active = False` (`NaN` OHLC) until their first valid sealed bar, eliminating survivorship or backfill bias; causal forward-fill applies strictly to single missing bars *after* `first_valid`.
- **Three-Tier Nested Universe Ladder:** Evaluates identical `C7_ITER3_FINAL` parameters (`target_vol = 0.28`, `conformal_floor = 0.58`, `rebalance_days = 3`, `use_carry_sweep = True`, tweaks `2B/2C/3A` active) on `CORE_3`, `TOP_6`, and `ALL_12` at `hl_spot_4bp` with zero per-universe retuning.
- **Empirical Law of Altcoin Variance Scaling:** Expanding `CORE_3 -> TOP_6` raises ending wealth (`multi-scale institutional notional` on `4h`, `multi-scale institutional notional` on `1d`) while keeping `CER_5` near `+23.4%` (`C7_TOP_6_4h` clears Romano–Wolf FWER at `p_adj = 0.04099`). Expanding further to `ALL_12` pushes `1d` wealth to **`standardized notional`** (`+17.87x`), but higher cross-sectional volatility inflates MaxDD to `54.17%` and pulls `CER_5` down to `+8.09%`. On `12h` clocks, `ALL_12` *outperforms* `TOP_6` (`+7.22%` vs `+6.30%` CER_5) while capping MaxDD at `12.05%–15.28%`.

## 3. Mathematical Formulation

### 3.1 Quadratic Certainty-Equivalent Utility Penalty Under Universe Expansion

$$
\operatorname{CER}_5(\mathcal{U}, \Delta_T) = \left(365.25\,\hat{\mu}_{\mathcal{U},\Delta_T} - \frac{5}{2}\,365.25\,\hat{\sigma}^2_{\mathcal{U},\Delta_T}\right) \times 100\% \tag{1}
$$

$$
\mathcal{A}_{t,j} = \mathbf{1}\!\left(t \ge t_j^{\text{first\_valid}}\right), \qquad \mathbf{w}_t \in \Delta_{|\mathcal{U}|} : w_{t,j} = 0 \;\forall\, j \notin \{k : \mathcal{A}_{t,k}=1\} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathcal{U} \in \{\text{CORE}_3, \text{TOP}_6, \text{ALL}_{12}\}$ | Nested pre-2025 Kraken liquid spot universes (3, 6, and 12 coins) |
| $\mathcal{A}_{t,j}$ | Strictly causal active-listing mask preventing pre-inception lookahead for younger altcoins |
| $\operatorname{CER}_5$ | Risk-aversion $\gamma = 5$ continuous certainty-equivalent annualized return penalizing altcoin variance expansion |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — TOP-6 SWEET SPOT CONFIRMED & ALL-12 VARIANCE DILUTION QUANTIFIED (LIVE_ENABLED = False, ORDER_ROUTING_MODE = SHADOW_PAPER_ONLY) — C7_TOP_6_1d achieves +23.47% CER_5, 1.544 Sharpe, 173,729.86 (33.91% DD); C7_TOP_6_4h achieves +23.36% CER_5, 1.528 Sharpe,120,437.80 (RW p_adj = 0.04099 < 0.05!); C7_ALL_12_1d peaks raw wealth at standardized notional but quadratic variance penalty cuts CER_5 to +8.09% at 54.17% MaxDD, while C7_ALL_12_12h_p8 compresses MaxDD to 12.05% (+7.22% CER_5).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Barndorff-Nielsen, O. E., Hansen, P. R., Lunde, A., & Shephard, N. (2011).** *Multivariate Realised Kernels: Consistent Positive Semi-Definite Estimators of the Covariation of Equity Prices with Noise and Non-Synchronous Trading.*
2. **Mikhailov, A. Yu. (2020).** *Development of the Cryptocurrency Market: The Hurst Method.*
3. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
4. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`)
5. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (DOI: `10.1081/ETC-120028836`)
6. **Deep, G., Deep, A., & Lamptey, W. (2025).** *Interpretable Hypothesis-Driven Trading: A Rigorous Walk-Forward Validation Framework.* (DOI: `10.48550/arXiv.2512.12924`)
7. **Blitz, D., Huij, J., & Martens, M. (2011).** *Residual Momentum.* Journal of Empirical Finance, 18(3), 506–521 (DOI: `10.1016/j.jempfin.2011.01.003`).
8. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* Journal of Portfolio Management, 30(4), 110–119.
9. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification: How Inefficient is the 1/N Portfolio Strategy?* Review of Financial Studies, 22(5), 1915–1953.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026dodekatheon,
  author      = {{Black Candle Research}},
  title       = {Dodekatheon: Round 18 Stage 2 — Full 12-Coin Causal Multi-Phase Universe Expansion (Core-3 vs Top-6 vs All-12 across 4h/8h/12h/1d)},
  institution = {Black Candle Research},
  number      = {BCR-WP-194},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round18-u2-12coin-causal-universe-expansion-multiclock/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-193 Horae](./round18-u1-multiphase-clock-resampler-12h-8h-hydra-ultra-meta.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-195 Pyracmon →](./round18-u3-nested-wf-6400-grid-and-7x7x7-3d-hypercubes.md)
