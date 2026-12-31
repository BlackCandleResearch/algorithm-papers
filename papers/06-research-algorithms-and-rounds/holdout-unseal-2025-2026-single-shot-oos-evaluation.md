[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/holdout-unseal-2025-2026-single-shot-oos-evaluation.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/holdout-unseal-2025-2026-single-shot-oos-evaluation/)

# BCR-WP-142 · Alcyoneus

**Stage-2 Single-Shot 2025–2026 Out-of-Sample Holdout Unseal Evaluation Harness (Charter R9 Burn-Once Protocol)**

*Alcyoneus — The Single-Shot Out-of-Sample Crucible and Irrevocable Seal*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-142` |
| **Designation** | **Alcyoneus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Continuous causal warmup (2016..2024-12-31) across 1m/5m/60m/240m/1440m Kraken bars -> fresh standardized notional pure-Decimal reset at 2025-01-01T00:00:00Z -> 638 strictly out-of-sample 20:00 UTC daily marks (365 in 2025 + 273 in 2026 YTD) averaged over 7 weekday schedules (W0_MON..W6_SUN) |
| **Universe** | 12-coin Kraken spot (XBT, ETH + 10 trial-02 alts) from read-only external holdout-2025-2026-kraken-vault (60/60 CSVs, 41,933,676 rows = 31,315,247 pre-2025 warmup + 10,618,429 holdout rows; 0 OHLCV data stored in git) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/holdout-unseal-2025-2026-single-shot-oos-evaluation.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/holdout-unseal-2025-2026-single-shot-oos-evaluation/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Across Rounds 1–9 (`47` formal primaries), all development and selection occurred strictly prior to `2025-01-01T00:00:00Z` (`holdout_rows_parsed == 0`). **Charter R9** pre-registered an irrevocable, single-shot burn-once out-of-sample unseal of `2025-01-01T00:00:00Z .. 2026-09-30T20:00:00Z` (`638` days) restricted to **`M_HOLDOUT = 3` frozen pre-committed finalists** (`F1 = R7-S-0021`, `F2 = R8-Y6-0043`, `F3 = R9-Z1-0025`), `3` non-claiming diagnostics (`D1–D3`), and `7` mandatory benchmarks — with `0` parameter edits and `11/11` cryptographic SHA-256 verification against Round 9 `r9-study-complete-v1`.

> *Do the three frozen Rounds 7–9 Objective-2 champions preserve their drawdown-specialist edge out-of-sample across the unseen `2025–2026` crypto drawdown regime (`BTC/ETH 50/50 B&H` `-61.05%` MaxDD) under empirical Kraken L2 execution and strict `Holm M_HOLDOUT = 3` control?*

## 2. Algorithm Specification

- **Cryptographic Pin Verification (`11/11` Exact):** Verifies `core_r9/`, , , `families/family_z1..z6`, `shadow_paper_r9/`, and `shadow_paper_r9/` before AND after execution (`0` mutations).
- **Continuous Warmup & `standardized notional` Reset:** Streams `2016..2026-09-30` Kraken `1m/5m/60m/240m/1440m` bars so `P150`, `Weekly Linear`, `T_S1`, `V_M1`, `126d` covariance, `PCA-AR`, and `Chop-SPRT` roll seamlessly across `2024-12-31 -> 2025-01-01`, resetting account capital to exact `standardized notional` `Decimal` cash at `ts = 1735689600`.
- **Pre-2025 Risk-Matched Comparator (`theta_2025`):** Calibrated exclusively on `2024` (`366` days, `max_ts = 1735675200 < 1735689600`, `holdout_rows_used = 0`): `theta_2025 = 0.827395` (`sd_F3_2024 = 0.0104` / `sd_Static4_L2_2024 = 0.0126`).
- **Irrevocable Contamination Seal:** Emits `SEAL_CONTAMINATION_CERTIFICATE.json` permanently marking `2025-01-01..2026-09-30` as `CONTAMINATED_RETROSPECTIVE` (`post_unseal_retuning_permitted = 0`), forbidding any future OOS claims on that window in Rounds 10–13.
- **Independent Two-Stage Zero-Import Audits (`ho_reviewer`):** Stage 2A Vault Audit (`6/6` PASS, `41,933,676` rows, `0` violations) + Stage 2B Final Audit (`5/5` PASS, `816/816` rows reconciled, `exact-zero` Decimal residual, `6/6` pytest PASS, `24/24` `SHA256SUMS_HOLDOUT.txt`, `0` external mutations across R1–R9 & `7` VeraCrypt archives).

## 3. Mathematical Formulation

### 3.1 Strictly Pre-2025 Risk-Matched Scaling & Charter R9 Objective-2 Gate

$$
\theta_{2025} = \frac{\hat{\sigma}_{\text{F3},\,2024}}{\hat{\sigma}_{\text{Static4-L2},\,2024}} = \frac{0.0104}{0.0126} = 0.827395, \qquad r_{\text{RM+Cash},t} = \theta_{2025}\,r_{\text{Static4-L2},t} \quad (t \in [2025\text{-}01\text{-}01,\, 2026\text{-}09\text{-}30]) \tag{1}
$$

### 3.2 Synchronized Politis–Romano Stationary Bootstrap & Berger IUT (`M_HOLDOUT = 3`)

$$
p_{\text{IUT},i}^{(L)} = \max_{b \in \{\text{BTC P150},\,\text{Static4-L2}\}} \frac{1 + \sum_{s=1}^{B} \mathbf{1}\!\left(\Delta \text{CER}_{5,i,b}^{*(s)} \le 0\right)}{1 + B}, \qquad B = 10{,}000,\; L \in \{30, 60, 90\}\,\text{days} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\theta_{2025}$ | Frozen pre-2025 (`2024` only) volatility-matching scalar (`0.827395`) applied to `Static 4-Sleeve L2 + USD Cash` |
| $\text{CER}_5$ | Annualized Constant-Relative-Risk-Aversion Certainty-Equivalent Return at risk aversion $\gamma = 5$ |
| $p_{\text{IUT},i}^{(L)}$ | Berger Intersection-Union bootstrap p-value for finalist $i \in \{F_1, F_2, F_3\}$ at stationary block length $L$ |
| $B, M_{\text{HOLDOUT}}$ | Bootstrap resamples (`10,000`, `seed = 20261228`) and Holm multiplicity (`3` formal finalists) |

## 5. Governance & Research Firewall

- **Status:** IRREVOCABLE BURN-ONCE OOS COMPLETE — 2/3 FORMAL OBJ-2 PASS — Formal Objective-1 (M_HOLDOUT = 3, Holm <= 5%) 0 / 3 PASS (Holm 30d = 0.6932); Formal Objective-2 (5/5 Drawdown Specialist) 2 / 3 PASS. D3 (Z4_P1) confirmed0.00 streaming parity across 14/14 runs + idx=339 checkpoint. Window 2025-01-01..2026-09-30 permanently sealed CONTAMINATED_RETROSPECTIVE (LIVE_ENABLED = False, all 7/7 BLOCKER-* holds active).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (DOI: `10.1007/s10107-017-1172-1`).
2. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (DOI: `10.3905/jpm.2004.110`).
3. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* BCR Validation & Microstructure Monograph (`HRP-VALIDATION-LOCAL`).
4. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII, LNM 986, 227–239 (DOI: `10.1007/BFb0068318`).
5. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (DOI: `10.1093/jjfinec/nbh001`).
6. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in Volatility.* Rev. Econ. Stat., 89(4), 701–720 (DOI: `10.1162/rest.89.4.701`).
7. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (DOI: `10.1080/1350486X.2018.1434009`).
8. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (DOI: `10.1007/s11579-016-0162-z`).
9. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (DOI: `10.1080/14697680701381228`).
10. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (DOI: `10.1214/23-STS894`).
11. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
12. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
13. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
14. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econom. Rev., 23(1), 53–70 (DOI: `10.1081/ETC-120028836`).
15. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
16. **Hansen, P. R., Lunde, A., & Nason, J. M. (2011).** *The Model Confidence Set.* Econometrica, 79(2), 453–497 (DOI: `10.3982/ecta5771`).
17. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (DOI: `10.1017/9781108883658`, SSRN `3469961`).
18. **Kritzman, M., Li, Y., Page, S., & Rigobon, R. (2011).** *Principal Components as a Measure of Systemic Risk.* J. Portf. Manag., 37(4), 112–126 (DOI: `10.3905/jpm.2011.37.4.112`).
19. **Creal, D., Koopman, S. J., & Lucas, A. (2013).** *Generalized Autoregressive Score Models with Applications.* J. Appl. Econom., 28(5), 777–795 (DOI: `10.1002/jae.1279`).
20. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
21. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026alcyoneus,
  author      = {{Black Candle Research}},
  title       = {Alcyoneus: Stage-2 Single-Shot 2025–2026 Out-of-Sample Holdout Unseal Evaluation Harness (Charter R9 Burn-Once Protocol)},
  institution = {Black Candle Research},
  number      = {BCR-WP-142},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/holdout-unseal-2025-2026-single-shot-oos-evaluation/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-141 Arachne](./scanner-btc-pattern-studies.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-143 Asclepius →](./round10-x1-champion-fusion-multihorizon-y6-z1-l2.md)
