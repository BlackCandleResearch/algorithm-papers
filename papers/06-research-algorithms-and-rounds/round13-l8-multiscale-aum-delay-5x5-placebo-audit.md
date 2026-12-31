[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round13-l8-multiscale-aum-delay-5x5-placebo-audit.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l8-multiscale-aum-delay-5x5-placebo-audit/)

# BCR-WP-168 · Vulcan

**Round 13 Family L8 — Multi-Scale AUM Capacity, 0m–60m Delay Ladder, 5×5 Cube & Placebo Null Audit**

*Vulcan — The Roman Master Forger of Scale, Latency, and Placebo Trials*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-168` |
| **Designation** | **Vulcan** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Multi-scale AUM impact sweep + 1m-OHLCV signal-to-fill delay replay (0/1/5/15/60m) + 25-cell 5×5 perturbation cube + 200-perm placebo null engine |
| **Universe** | 12-coin pre-2025 Kraken vaults (1m OHLCV delay replay + wf_2019_2024 7-schedule mean, holdout_rows_parsed == 0) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round13-l8-multiscale-aum-delay-5x5-placebo-audit.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l8-multiscale-aum-delay-5x5-placebo-audit/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Even backtests that survive multiple-testing controls can collapse in live trading due to market impact at institutional AUM, signal-to-fill execution latency, knife-edge parameter sensitivity, or subtle lookahead bias. **Round 13 Family L8 (Vulcan)** institutionalizes all four adversarial falsification audits in one pre-registered battery (`9`-tier `multi-scale institutional notional` AUM ladder, `5`-point `0m/1m/5m/15m/60m` real-`1m` delay ladder, `25`-point `5×5` cube, and `200`-perm shuffled/block placebo null test).

> *Does the Phase 13 core stack survive `multi-scale institutional notional` square-root market impact, `0m–60m` execution delays, `±20%` `5×5` parameter perturbations, and `200`-permutation block-permuted placebo null testing?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `impact_coeff_y = 0.45`, `crypto_adv_usd = 2,500,000,000.0`, `n_placebo_perms = 200`.
- **4 Institutional Audit Pillars:** (1) `9` AUM tiers (`standardized notional, standardized notional, ..., standardized notional`) fusing Hyperliquid 14d VIP compression with Kyle/Almgren–Chriss square-root impact; (2) real-`1m` OHLCV fill-shift latency replay (`0m, 1m, 5m, 15m, 60m`); (3) `25`-point `5×5` `{-20%,-10%,0%,+10%,+20%}` grid; (4) `200`-permutation `20d` block-permuted & shuffled-timestamp placebo null engine (`seed = 20261237`).
- **Unpruned Matrix Coverage (`96` cells):** `94 VERIFIED` (`89` pre-2025 + `5` retro) + `2 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Almgren–Chriss Square-Root Impact & Placebo Null Test Statistic

$$
\text{Impact}_{\text{bps}}(\text{AUM}) = Y \cdot \sigma_d \cdot \sqrt{\frac{Q(\text{AUM})}{\text{ADV}_{\text{USD}}}} \times 10^4, \qquad c_{\text{total}}(\text{AUM}) = f_{\text{HL-VIP}}(\text{AUM}) + \text{Impact}_{\text{bps}}(\text{AUM}) \tag{1}
$$

$$
p_{\text{block}} = \frac{1 + \sum_{b=1}^{200} \mathbf{1}\!\left(\text{SR}^{(b)}_{\text{null}} \ge \text{SR}_{\text{obs}}\right)}{201}, \qquad z_{\text{placebo}} = \frac{\text{SR}_{\text{obs}} - \bar{\text{SR}}_{\text{null}}}{\hat{s}_{\text{null}}} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $Y, \text{ADV}_{\text{USD}}$ | Frozen square-root market-impact coefficient (`0.45`) and crypto average daily volume (`standardized notional`) |
| $Q(\text{AUM}), \sigma_d$ | Trade notional at given AUM tier (`5.788x` annualized turnover) and daily return volatility |
| $p_{\text{block}}, z_{\text{placebo}}$ | Empirical `20d` block-permutation p-value (`0.6219`) and standardized z-score (`-0.3115`) over `200` permutations |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9834, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9923); Objective-2 NOT_QUALIFIED (1/5). Honest Institutional Audit Verdict: Proved zero latency illusion across 0m -> 60m (228 real-1m fills: multi-scale institutional notional), smooth 5×5 surface (72.00% within 2 pp), and bounded square-root impact, while the 200-perm 20d block-placebo null test honestly reported observed Sharpe 0.4507 < block-null 0.5709 (p_block = 0.6219, z = -0.3115, max_positive_cer5_aum_usd = exact-zero) — preventing false promotion.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Alfonsi, A., Fruth, A., & Schied, A. (2009).** *Optimal Execution Strategies in Limit Order Books with General Shape Functions.* (DOI: `10.1080/14697680802595700`)
2. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* (arXiv: `1011.6402v3`)
3. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
4. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
5. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
6. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
7. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
8. **Almgren, R., & Chriss, N. (2001).** *Optimal Execution of Portfolio Transactions.* Journal of Risk, 3(2), 5–39 (DOI: `10.21314/JOR.2001.041`).
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026vulcan,
  author      = {{Black Candle Research}},
  title       = {Vulcan: Round 13 Family L8 — Multi-Scale AUM Capacity, 0m–60m Delay Ladder, 5×5 Cube \& Placebo Null Audit},
  institution = {Black Candle Research},
  number      = {BCR-WP-168},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l8-multiscale-aum-delay-5x5-placebo-audit/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-167 Tethys](./round13-l7-regime-gated-bull-only-hwm-ratchet.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-169 Pelops →](./round15-v1-y6-v2-cubic-skorokhod-h3-adaptive-atr.md)
