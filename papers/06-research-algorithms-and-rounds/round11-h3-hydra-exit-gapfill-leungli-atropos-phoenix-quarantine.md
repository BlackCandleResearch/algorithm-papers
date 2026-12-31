[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round11-h3-hydra-exit-gapfill-leungli-atropos-phoenix-quarantine.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round11-h3-hydra-exit-gapfill-leungli-atropos-phoenix-quarantine/)

# BCR-WP-151 · Ladon

**Round 11 Head H3 (HYDRA-EXIT) — Jump-Adjusted 1m Gap-Fill Leung–Li Optimal Trailing Floor, Atropos Pro-Rata Trim, Phoenix C2c Re-Arm & Mandatory Cash Quarantine**

*Ladon — The Sleepless Guardian of Gap-Fill Trailing Floors and Cash Quarantine*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-151` |
| **Designation** | **Ladon** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Intraday 1m gap-fill stop execution (open*(1 - gap_slip) on downward gaps) + 4h drift-widened trailing floor + scheduled weekly rebalance cash-quarantine release (7-weekday mean) |
| **Universe** | Canonical 12-coin Kraken spot (trial-01/ + PIT-eligible trial-02/, < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + quarantined 2025–2026 retro diagnostic |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round11-h3-hydra-exit-gapfill-leungli-atropos-phoenix-quarantine.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round11-h3-hydra-exit-gapfill-leungli-atropos-phoenix-quarantine/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Naive fixed stops suffer both cliff stop-out whipsaw and unrealistic backtest fills during `1m` crash gaps, while immediately recycling stopped-out USD into surviving correlated alts amplifies contagion. **Round 11 Head H3 (`HYDRA-EXIT` / Ladon)** models exact jump-adjusted `1m` gap-fill execution (`open*(1 - gap_slip)` on downward gaps), a drift-widened Leung–Li optimal trailing stochastic floor, Atropos Hamilton pro-rata trimming, Asymmetric Phoenix `C2c` re-arming, a **Mandatory Cash-Quarantine Rule** holding stop-freed USD idle until the next clean scheduled rebalance, and a Dual-Tier Core (`18%`) / Satellite (`8%`) drawdown cushion.

> *How much tail drawdown does jump-adjusted Leung–Li trailing floor + mandatory cash quarantine remove compared to static stops, and how sensitive is active stop-exit churn to `80bp` taker fees?*

## 2. Algorithm Specification

- **Frozen New Parameters (`<= 3`):** `k_base_sigma = 3.2`, `drift_widen_beta = 1.25`, `sat_dd_max = 0.08` (vs `core_dd_max = 0.18`).
- **Jump-Adjusted `1m` Gap-Fill Leung–Li Trailing Floor:** Widens stop distance proportionally to causal positive drift (`k_eff = k_base + beta * drift_z`), filling strictly at `min(stop_level, bar_open) * (1 - gap_slip)` when `1m` bars gap downward.
- **Atropos Trim, Phoenix `C2c` Re-Arm & Cash Quarantine:** Pro-rata portfolio trim under heat breach; asymmetric confirmed re-arm; stopped-out USD is strictly quarantined until the next scheduled rebalance.
- **Unpruned Matrix (`87` cells, `R11-H3-0001..0087`):** `611/611` global R11 reconciliation (`0` failed); pruned cleanly by `H6`'s causal `<= 2021-12-31` prefix gate due to `80bp` stop-churn drag.

## 3. Mathematical Formulation

### 3.1 Drift-Widened Leung–Li Trailing Floor & Jump-Adjusted `1m` Gap Fill

$$
S_t = M_t \exp\!\left(-\left(k_{\text{base}} + \beta\,\max(0, \hat{\mu}_t / \hat{\sigma}_t)\right)\hat{\sigma}_t\right), \qquad P_{\text{fill},t} = \min\!\left(S_t,\; O_{1\text{m},t}\right)\cdot\left(1 - \delta_{\text{gap}}\right) \tag{1}
$$

### 3.2 Dual-Tier Core/Satellite Cushion & Cash Quarantine Conservation

$$
\text{DD}_{\max,\text{core}} = 0.18, \qquad \text{DD}_{\max,\text{sat}} = 0.08, \qquad \text{Cash}_{\text{quarantine},t} = \text{Cash}_{\text{quarantine},t-1} + \sum_{a \in \text{Stopped}_t} \text{Proceeds}_{a,t} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $M_t,\, S_t$ | Running peak price since entry and drift-widened Leung–Li optimal trailing floor (`k_base=3.2`, `beta=1.25`) |
| $O_{1\text{m},t},\, \delta_{\text{gap}}$ | Realized `1m` bar open on gap-through and downward gap-slippage penalty |
| $\text{Cash}_{\text{quarantine},t}$ | Stop-freed USD locked out of intra-week reallocation until next clean scheduled rebalance |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — MASSIVE DRAWDOWN COMPRESSION & FEE-UNLOCK PROOF (0/6 R11 OBJ-1/OBJ-2) — Objective-1 FAIL (Holm 60d = 1.0000, RW 60d = 0.9987); Objective-2 FAIL (3/5). Key Scientific Discovery: Cut MaxDD_1m by -29.06 pp vs static stop H3_S2 (54.13%), -14.40 pp vs P150, and held 2025–2026 crash DD to 20.28%, while proving 80bp taker fees over 155 stop-outs eroded compounding — directly unlocking Round 12's low-fee Hyperliquid HL5 breakthrough.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.* Int. J. Theor. Appl. Finance, 18(3), 1550020 (DOI: `10.1142/S0219024915500284`).
2. **Lipton, A., & López de Prado, M. (2020).** *A Closed-Form Solution for Optimal Mean-Reverting Trading Strategies.* Risk / SSRN (`closed-form-ou-exits.pdf`).
3. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (DOI: `10.1016/j.insmatheco.2013.10.006`).
4. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (DOI: `10.1142/S0219024905002767`).
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
6. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
7. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
9. **Kaminski, K. M., & Lo, A. W. (2014).** *When Do Stop-Loss Rules Stop Losses?* J. Financ. Mark., 18, 234–254 (DOI: `10.1016/j.finmar.2013.07.001`).
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026ladon,
  author      = {{Black Candle Research}},
  title       = {Ladon: Round 11 Head H3 (HYDRA-EXIT) — Jump-Adjusted 1m Gap-Fill Leung–Li Optimal Trailing Floor, Atropos Pro-Rata Trim, Phoenix C2c Re-Arm \& Mandatory Cash Quarantine},
  institution = {Black Candle Research},
  number      = {BCR-WP-151},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round11-h3-hydra-exit-gapfill-leungli-atropos-phoenix-quarantine/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-150 Meleager](./round11-h2-hydra-alpha-asymmetric-1h4h1d-gp-capmr-dualcash.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-152 Machaon →](./round11-h4-hydra-alloc-tyler-tailherc-wdro-adv-singlethrottle.md)
