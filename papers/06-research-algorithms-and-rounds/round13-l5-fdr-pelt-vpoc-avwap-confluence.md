[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round13-l5-fdr-pelt-vpoc-avwap-confluence.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l5-fdr-pelt-vpoc-avwap-confluence/)

# BCR-WP-165 · Phorcys

**Round 13 Family L5 — Benjamini–Hochberg (FDR)-Screened PELT, VPOC/VA70 & Anchored-VWAP Confluence**

*Phorcys — The Hidden-Reef Warden of Verified Liquidity Shelves*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-165` |
| **Designation** | **Phorcys** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Causal 1h PELT L_2 changepoint scan + BH-FDR screening + rolling VPOC / 70% VA & Anchored-VWAP confluence across wf_2019_2024 7-schedule mean |
| **Universe** | 12-coin pre-2025 Kraken vaults (1h/4h/1d multi-clock, < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round13-l5-fdr-pelt-vpoc-avwap-confluence.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l5-fdr-pelt-vpoc-avwap-confluence/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Discretionary chartists rely heavily on support/resistance shelves, Volume Point of Control (`VPOC`), `70%` Value Areas (`VAH/VAL`), and Anchored `VWAP` — yet unscreened technical levels suffer massive multiple-testing false discovery. **Round 13 Family L5 (Phorcys)** formalizes structural reference levels strictly causally by running Killick `PELT` changepoint detection on completed bars `closes[:t]`, screening every candidate shelf with Benjamini–Hochberg `FDR` ($q = 0.10$), and testing whether verified `VPOC/AVWAP` confluence sharpens `1h` breakouts and Hyperliquid `ALO` limit placement.

> *Does BH-`FDR` multiplicity screening eliminate spurious `PELT` reference shelves, and does verified `PELT + VPOC/VA70 + AVWAP` confluence improve `1h` breakout timing or `ALO` passive fill quality?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `fdr_q = 0.10`, `pelt_penalty_scale = 6.0`, `shelf_front_run_bps = 1.5`.
- **Causal `PELT` + BH-`FDR` Pipeline:** Minimizes $\sum \mathcal{C}(x_{(t_{m-1}+1):t_m}) + \beta_{\text{pen}} K$ strictly on `closes[:t]`, computes historical reaction $z$-stats / two-sided $p$-values per candidate level, and retains only levels clearing BH step-up $p_{(k)} \le (k/m) q$.
- **`ALO` Shelf Front-Running:** Places passive Hyperliquid `ALO` quotes `1.5 bp` ahead of FDR-confirmed liquidity shelves (`mean_alo_offset = 1.8978 bp`).
- **Unpruned Matrix Coverage (`84` cells):** `82 VERIFIED` (`77` pre-2025 + `5` retro) + `2 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Causal `PELT` Changepoint Objective, BH-`FDR` Step-Up & Anchored `VWAP`

$$
\min_{0 = t_0 < t_1 < \dots < t_K < t} \left\{ \sum_{m=1}^{K+1} \mathcal{C}_{L_2}\!\left(x_{(t_{m-1}+1):t_m}\right) + \beta_{\text{pen}} K \right\}, \qquad k^\star = \max\!\left\{k : p_{(k)} \le \frac{k}{m} q\right\} \tag{1}
$$

$$
\text{AVWAP}_{t^\star}(t) = \frac{\sum_{u=t^\star}^{t} P_u^{\text{typ}} V_u}{\sum_{u=t^\star}^{t} V_u} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathcal{C}_{L_2}, \beta_{\text{pen}}$ | Causal `PELT` quadratic segment cost and penalty scale (`6.0`) |
| $q, k^\star$ | Benjamini–Hochberg `FDR` control level (`0.10`) and number of confirmed shelves (`81/1,013` raw = `93.28%` rejection) |
| $\text{AVWAP}_{t^\star}(t)$ | Volume-weighted average price anchored strictly at the most recent FDR-confirmed `PELT` changepoint $t^\star$ |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9829, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9923); Objective-2 NOT_QUALIFIED (1/5). Verified False-Shelf Filtering Law: Benjamini–Hochberg (FDR, q = 0.10) eliminated 93.28% of raw PELT structural levels (1,013 raw -> 81 FDR-confirmed, 6.72% pass rate), and ALO shelf front-running (mean_offset = 1.898 bp) added +13.41 over naive ALO, though VPOC/AVWAP confluence did not overcome top-level portfolio hurdle rates (delta_usd_vs_base = -17.39).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Killick, R., Fearnhead, P., & Eckley, I. A. (2012).** *Optimal Detection of Changepoints with a Linear Computational Cost (PELT).* (DOI: `10.1080/01621459.2012.737745`)
2. **Genet, R. (2025).** *Deep Learning for VWAP Execution in Crypto Markets: Beyond the Volume Curve.* (DOI: `10.48550/arXiv.2502.13722`)
3. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (DOI: `10.1007/s11579-016-0162-z`)
4. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* (DOI: `10.1080/1350486X.2018.1434009`)
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
7. **Benjamini, Y., & Hochberg, Y. (1995).** *Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.* JRSS-B, 57(1), 289–300 (DOI: `10.1111/j.2517-6161.1995.tb02031.x`).
8. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
9. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
10. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026phorcys,
  author      = {{Black Candle Research}},
  title       = {Phorcys: Round 13 Family L5 — Benjamini–Hochberg (FDR)-Screened PELT, VPOC/VA70 \& Anchored-VWAP Confluence},
  institution = {Black Candle Research},
  number      = {BCR-WP-165},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l5-fdr-pelt-vpoc-avwap-confluence/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-164 Priam](./round13-l4-vrp-term-inversion-memm-tail-dial.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-166 Sarpedon →](./round13-l6-hydra-apex-grand-multipod-wic-soak-rvine100k.md)
