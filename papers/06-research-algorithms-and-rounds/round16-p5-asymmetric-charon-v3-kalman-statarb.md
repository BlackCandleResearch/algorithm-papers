[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round16-p5-asymmetric-charon-v3-kalman-statarb.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round16-p5-asymmetric-charon-v3-kalman-statarb/)

# BCR-WP-181 · Vertumnus

**Round 16 Family P5 — Per-Asset Asymmetric Charon v3 + Kalman Pair Stat-Arb v3**

*Vertumnus — The Asymmetric Season-Turner of Zero-Beta Carry and Pairs*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-181` |
| **Designation** | **Vertumnus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC strictly causal per-asset funding-carry & Kalman pair-spread rebalancing (G4 causality delta = 0.0, hl_funding_holdout_rows_parsed = 0) |
| **Universe** | 3-coin per-asset delta-neutral carry (BTC/USD, ETH/USD, SOL/USD, net_beta = 0.0) + 2 dollar-neutral Kalman pairs (ETH/BTC, SOL/ETH) on sealed pre-2025 vaults (2019–2024); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round16-p5-asymmetric-charon-v3-kalman-statarb.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round16-p5-asymmetric-charon-v3-kalman-statarb/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 15 Family `V5` (`Midas`) blended single-asset BTC Charon carry (`60%`) with Kalman pair stat-arb (`40%`), achieving `1.77%` MaxDD and `1.1367` Sharpe (`+1.40% CER_5`). **Round 16 Family P5 (Vertumnus)** upgrades the carry sleeve to **Per-Asset Asymmetric Charon v3** (`65%` allocation), independently running `CharonCarryConfig` across `BTC/USD`, `ETH/USD`, and `SOL/USD` and allocating strictly to assets with trailing 3-day annualized funding `>= +7.0%` APR so negative alt funding never dilutes positive carry, combined with `35%` **Adaptive Kalman Moving-Band Stat-Arb v3** (`ETH/BTC` & `SOL/ETH`, `z_entry = 1.50`, `z_exit = 0.30`, `z_stop = 3.60`).

> *Does upgrading single-coin Charon carry to an asymmetric per-asset positive-APR `BTC/ETH/SOL` basket (`65/35` with Kalman pair stat-arb) multiply zero-beta Sharpe and `CER_5` while keeping MaxDD below `1.5%` in both pre-2025 and `-61%` crash regimes?*

## 2. Algorithm Specification

- **65% Per-Asset Asymmetric Charon v3 (`net_beta = 0.0`):** Uses sealed real 2024 HL 1h funding (`366` real BTC days, `holdout_rows_parsed = 0`) + causal parametric pre-2024 profile across `BTC/ETH/SOL`; active on `1,808` pre-2025 positive-carry days (`455` quarantined retro days) with Hawkes cascade brake (`1.65`) and exact `max(3.0, 2 * fee_bps)` round-trip friction.
- **35% Adaptive Kalman Moving-Band Stat-Arb v3:** Runs `MovingBandStatArbConfig` (`max_gross_pair_weight = 0.35`, `max_total_gross_weight = 0.55`, `l2_markout_bps = 0.8` on HL / `1.8` on Kraken) across `ETH/BTC` and `SOL/ETH`. Note: standalone stat-arb sleeve ended at `standardized notional` pre-2025 (`standardized notional` retro), proving the asymmetric multi-asset carry sleeve drives the `3.66` Sharpe engine.
- **Institutional Pod 3 Stabilizer:** Positive across all three institutional fee tiers (`+3.48%` at `kraken_vip_15bp`, `+5.21%` at `hl_spot_4bp`, `+4.77%` at `hl_perp_1p5bp`; negative `-4.37%` only at retail `kraken_80bp`), serving as the stabilizing `42.12%` mean-weight Pod 3 of `P8 HYDRA-META V3` (`42.68%` during the quarantined crash).

## 3. Mathematical Formulation

### 3.1 Asymmetric Multi-Asset Delta-Neutral Carry & 65/35 Zero-Beta Blend

$$
r_t^{\text{P5}} = 0.65 \sum_{a \in \mathcal{A}_t^+} \frac{\overline{\text{APR}}_{a,[t-3,t-1]}}{\sum_{b \in \mathcal{A}_t^+} \overline{\text{APR}}_{b,[t-3,t-1]}} r_{a,t}^{\text{Charon}} + 0.35\, r_t^{\text{Kalman-StatArb}}, \qquad \beta_{\text{BTC}}(r_t^{\text{Charon}}) = 0 \tag{1}
$$

$$
\text{Entry}_{\text{pair}}: |z_{p,t}| \ge 1.50, \qquad \text{Exit}_{\text{pair}}: |z_{p,t}| \le 0.30, \qquad \text{Stop}_{\text{pair}}: |z_{p,t}| \ge 3.60 \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathcal{A}_t^+, r_{a,t}^{\text{Charon}}$ | Coins in `{BTC, ETH, SOL}` with causal trailing 3-day funding `>= 7.0%` APR and delta-neutral Charon net return |
| $r_t^{\text{Kalman-StatArb}}$ | Dollar-neutral Kalman hedge-ratio moving-band pair return across `ETH/BTC` and `SOL/ETH` (`max_total_gross = 0.55`) |
| $z_{p,t}$ | Causal standardized Kalman innovation z-score governing pair entry (`1.50`), exit (`0.30`), and stop (`3.60`) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #1 R16 SHARPE (3.66) & LOWEST DRAWDOWN (1.46% PRE-2025 / 1.25% RETRO) ZERO-BETA STABILIZER (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0685, Romano–Wolf p_adj = 0.0685, Holm (M=8) p_Holm = 0.0685 (zero-beta stabilizer vs high-vol 50/50 B&H). Achieves Sharpe = 3.6629 (up +2.53 from R15 V5 1.1367), MaxDD_1m = 1.46% (CDaR_95 = 0.90%), CER_5 = +5.21%, plus quarantined 2025–2026 standardized notional (+4.58%, Sharpe = 2.2164, 1.25% MaxDD). Anchors Pod 3 (42.12% mean weight) of P8 HYDRA-META V3.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **He, S., Manela, A., Ross, O., & von Wachter, V. (2024).** *Fundamentals of Perpetual Futures.*
2. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
3. **Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015).** *Hawkes Processes in Finance.* Market Microstructure and Liquidity (DOI: `10.1142/s2382626615500057`)
4. **Greenberg, I., Yannay, N., & Mannor, S. (2023).** *Optimization or Architecture: How to Hack Kalman Filtering.*
5. **Boyd, S., Busseti, E., Diamond, S., Kahn, R. N., Koh, K., Nystrup, P., & Speth, J. (2017).** *Dynamic Moving-Band Baskets & Multi-Period Trading via Convex Optimization.*
6. **Krauss, C. (2017).** *The Profitability of Pairs Trading Strategies — Distance, Cointegration and Copula Methods.*
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Kalman, R. E. (1960).** *A New Approach to Linear Filtering and Prediction Problems.* J. Basic Eng., 82(1), 35–45.
10. **Gatev, E., Goetzmann, W. N., & Rouwenhorst, K. G. (2006).** *Pairs Trading: Performance of a Relative-Value Arbitrage Rule.* Rev. Financ. Stud., 19(3), 797–827.
11. **Bellman, R. (1957).** *Dynamic Programming.* Princeton University Press.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026vertumnus,
  author      = {{Black Candle Research}},
  title       = {Vertumnus: Round 16 Family P5 — Per-Asset Asymmetric Charon v3 + Kalman Pair Stat-Arb v3},
  institution = {Black Candle Research},
  number      = {BCR-WP-181},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round16-p5-asymmetric-charon-v3-kalman-statarb/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-180 Fides](./round16-p4-adaptive-conformal-prediction-sizing.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-182 Carmenta →](./round16-p6-path-signature-levy-area-crash-shield.md)
