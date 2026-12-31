[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round16-p2-v1-idle-cash-charon-carry-sweep.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round16-p2-v1-idle-cash-charon-carry-sweep/)

# BCR-WP-178 · Ceres

**Round 16 Family P2 — V1 + Idle-Cash Per-Asset Charon Carry Sweep**

*Ceres — The Abundant Harvester of Idle-Cash Funding Reserves*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-178` |
| **Designation** | **Ceres** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 4h/1m spot ledger + daily 20:00 UTC strictly causal t-1 idle-cash Charon carry sweep (G4 delta = 0.0, hl_funding_holdout_rows_parsed = 0) |
| **Universe** | 2-coin spot core (BTC/USD, ETH/USD) + 3-coin per-asset delta-neutral carry sweep (BTC/USD, ETH/USD, SOL/USD) on sealed pre-2025 vaults (2019–2024, 366 real 2024 HL days); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round16-p2-v1-idle-cash-charon-carry-sweep.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round16-p2-v1-idle-cash-charon-carry-sweep/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Volatility-targeted crypto trend strategies such as Round 15 `V1` spend over half of the calendar sitting largely in idle USD cash (mean `56.56%` sweepable idle capital in `P2`) whenever trends flatten or volatility spikes. **Round 16 Family P2 (Ceres)** converts that dormant reserve into a strictly causal, zero-beta yield engine (`_compute_per_asset_carry_returns` + `_compute_idle_cash_sweep_overlay`): using strictly day `t-1` completed spot exposure beyond a `15%` hot liquidity buffer (capped at `75%` sweep weight with a `5%` turnover deadband and exact perp friction), it sweeps idle USD into an asymmetric positive-APR (`>= 7.0%` trailing 3-day APR) `BTC/ETH/SOL` Charon funding-carry basket so negative funding on one coin never cancels positive carry on another.

> *Can sweeping lagged idle USD cash from `V1` into a strictly causal per-asset positive-APR delta-neutral Charon carry sleeve (paying exact perp turnover fees) statistically dominate Round 15's #1 winner `CTRL_R15_V1` on net `CER_5` and Sharpe while lowering MaxDD?*

## 2. Algorithm Specification

- **Per-Asset Asymmetric Positive-APR Selection (`_compute_per_asset_carry_returns`):** Runs independent `CharonCarryConfig` (`min_entry_funding_apr = 0.07`, `max_carry_weight = 0.85`, `hawkes_brake_threshold = 1.65`) on `BTC/USD`, `ETH/USD`, and `SOL/USD` using sealed real 2024 HL 1h funding (`366` real BTC days, `holdout_rows_parsed == 0`) + pre-2024 causal parametric baseline. On day `t`, allocates strictly to coins whose trailing 3-day APR (`[t-3, t-1]`) is `>= 7.0%`, weighted proportionally to APR (`1,808` positive carry days).
- **Strictly Causal Idle-Cash Sweep (`_compute_idle_cash_sweep_overlay`):** Sets $w_t^{\text{sweep}} = \min(0.75, \max(0, 1 - E_{t-1}^{\text{spot}} - 0.15))$ with a `5%` deadband ($|w_t^{\text{sweep}} - w_{t-1}^{\text{sweep}}| < 0.05 \implies$ hold), charges exact perp turnover cost $|\Delta w_t^{\text{sweep}}| \cdot \max(1.5, c_{\text{bps}})/10^4$, and adds `+29.36%` cumulative carry overlay (`mean_idle_sweep_weight = 0.5656` at `4 bp`).
- **Fee-Regime Sensitivity & Pod 2 Role:** Dominant at institutional fees (`+22.01% CER_5` 7-sched `hl_spot_4bp`, `p = 0.0005` vs `R15 V1`; `DSR_T1 = 0.9919`), while transparently degrading at `kraken_80bp` (`-10.22% CER_5`, `-32.30%` carry sleeve under 160 bp round-trip) — confirming why Hyperliquid / VIP fees unlock carry sweep. Anchors Pod 2 (`31.25%` mean weight) of `P8 HYDRA-META V3`.

## 3. Mathematical Formulation

### 3.1 Per-Asset Positive-APR Carry Selection & Lagged Idle-Cash Sweep

$$
\mathcal{A}_t^+ = \left\{ a \in \{\text{BTC}, \text{ETH}, \text{SOL}\} \;:\; \overline{\text{APR}}_{a,[t-3,t-1]} \ge 0.07 \;\land\; w_{a,t}^{\text{Charon}} > 10^{-4} \right\} \tag{1}
$$

$$
r_t^{\text{asym}} = \sum_{a \in \mathcal{A}_t^+} \frac{\overline{\text{APR}}_{a,[t-3,t-1]}}{\sum_{b \in \mathcal{A}_t^+} \overline{\text{APR}}_{b,[t-3,t-1]}} \, r_{a,t}^{\text{Charon}}, \qquad w_t^{\text{sweep}} = \min\!\left(0.75,\; \max(0,\; 1 - E_{t-1}^{\text{spot}} - 0.15)\right) \tag{2}
$$

$$
r_t^{\text{overlay}} = w_t^{\text{sweep}} r_t^{\text{asym}} - \left|w_t^{\text{sweep}} - w_{t-1}^{\text{sweep}}\right| \frac{\max(1.5, c_{\text{bps}})}{10{,}000} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $E_{t-1}^{\text{spot}}$ | Strictly lagged day `t-1` completed spot exposure ensuring `G4` prefix-invariance `delta == 0.0` |
| $w_t^{\text{sweep}} \in [0, 0.75]$ | Swept idle-cash fraction (`15%` hot buffer, `5%` turnover deadband; mean `0.5656` at `hl_spot_4bp`) |
| $\mathcal{A}_t^+, r_t^{\text{asym}}$ | Active positive-funding asset subset (`>= 7.0%` trailing 3d APR) and APR-weighted delta-neutral carry return |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #1 R16 PRE-2025 CHAMPION (CER_5, SHARPE & WEALTH) (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0070, Romano–Wolf p_adj = 0.0080 (< 0.01 vs 50/50 B&H), beats CTRL_R15_V1 by +4.56 pp CER_5 at p_boot = 0.0005 (95% CI [+3.56%, +5.65%]), Holm (M=8) p_Holm = 0.0560, DSR_T1 = 0.9919 (T1b = 0.9962, T2 = 0.8363). Top Round 16 pre-2025 arm: standardized notional, CER_5 = +22.01%, Sharpe = 1.4751, MaxDD_1m = 26.80% (-3.05 pp DD vs R15 V1), plus quarantined 2025–2026 standardized notional (20.13% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **He, S., Manela, A., Ross, O., & von Wachter, V. (2024).** *Fundamentals of Perpetual Futures.*
2. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
3. **Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015).** *Hawkes Processes in Finance.* Market Microstructure and Liquidity (DOI: `10.1142/s2382626615500057`)
4. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
5. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
8. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
9. **Bellman, R. (1957).** *Dynamic Programming.* Princeton University Press.
10. **Tauchen, G. (1986).** *Finite State Markov-Chain Approximations to Univariate and Vector Autoregressions.* Economics Letters, 20(2), 177–181.
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026ceres,
  author      = {{Black Candle Research}},
  title       = {Ceres: Round 16 Family P2 — V1 + Idle-Cash Per-Asset Charon Carry Sweep},
  institution = {Black Candle Research},
  number      = {BCR-WP-178},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round16-p2-v1-idle-cash-charon-carry-sweep/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-177 Calchas](./round16-p1-v1-multilag-hurst-v3-velocity.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-179 Coeus →](./round16-p3-yang-zhang-har-rv-vol-target.md)
