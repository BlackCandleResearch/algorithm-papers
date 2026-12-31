[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round15-v3-x5-v2-dual-venue-l2-obi-smart-router.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round15-v3-x5-v2-dual-venue-l2-obi-smart-router/)

# BCR-WP-171 · Pylades

**Round 15 Family V3 — R10-X5 v2 Core-Satellite + M2 Dual-Venue L2 OBI & Stoikov Micro-Price Smart Router**

*Pylades — The Dual-Harbor Envoy of Order-Book Imbalance Routing*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-171` |
| **Designation** | **Pylades** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 12-coin 4h OHLCV + causal M2 dual-venue OBI/Stoikov micro-price routing (G4 delta = 0.0) |
| **Universe** | 12-coin pre-2025 Kraken vaults + empirical dual-venue spread calibration (Kraken Spot BTC/ETH + Hyperliquid Spot SOL/Alts); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round15-v3-x5-v2-dual-venue-l2-obi-smart-router.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round15-v3-x5-v2-dual-venue-l2-obi-smart-router/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 13's `4.0h` simultaneous Kraken + Hyperliquid live L2 soak revealed an asymmetric cross-venue liquidity law: Kraken offers ultra-tight spreads on `BTC/USD` (`0.56 bp`) and `ETH/USD` (`1.24 bp`), while Hyperliquid offers **`10.7x` tighter spreads on `SOL/USD` (`0.29 bp` vs Kraken `3.11 bp`)**. **Round 15 Family V3 (Pylades)** pairs an `80/20` breadth-gated (`breadth >= 0.45`) NCO Core-Satellite allocator with the **M2 Dual-Venue L2 OBI & Stoikov Micro-Price Smart Router** (`compute_l2_obi_microprice_v2`, `dual_venue_smart_route`), routing each asset to its tightest venue and estimating passive Stoikov spread capture aligned with causal order-book imbalance.

> *How much cumulative execution drag is recovered by routing `BTC/ETH` to Kraken Spot and `SOL`/altcoins to Hyperliquid Spot with Stoikov OBI-aligned passive placement, and how does V3 perform across all four fee schedules?*

## 2. Algorithm Specification

- **M2 Live & Historical Dual-Venue Router:** On live L2 snapshots, computes exact top-5 Order-Book Imbalance $\text{OBI}_5 = (Q_b - Q_a) / (Q_b + Q_a)$ and Stoikov micro-price $P_{\text{micro}} = (P_{b0} Q_{a0} + P_{a0} Q_{b0})/(Q_{b0} + Q_{a0})$. On pre-2025 historical 4h bars, computes strictly causal completed-bar Close-Location Value $\text{CLV} = (2C - H - L)/(H - L) \in [-1, 1]$ as the zero-lookahead OBI proxy.
- **Empirical Venue Assignment:** Routes `BTC/USD` (`0.56 bp`) and `ETH/USD` (`1.24 bp`) to `KRAKEN_SPOT`, `SOL/USD` (`0.29 bp` vs `3.11 bp` Kraken = `10.7x` tighter) and alts (`0.65 bp` vs `3.11 bp`) to `HYPERLIQUID_SPOT`, crediting up to `35%` half-spread passive capture when `trade_sign * obi_proxy < 0.25`.
- **High-Beta Wealth Engine:** Delivered `15.87x` starting capital (`standardized notional` 7-sched mean; `1,474.4` mean fills), demonstrating strong fee sensitivity (`standardized notional` at `80 bp` -> `standardized notional` at `1.5 bp`) and why M2 is best deployed inside V7's stop-protected risk envelope.

## 3. Mathematical Formulation

### 3.1 M2 Top-5 L2 OBI, Stoikov Micro-Price & Causal Dual-Venue Spread Savings

$$
\text{OBI}_5 = \frac{\sum_{\ell=1}^{5} Q_{b,\ell} - \sum_{\ell=1}^{5} Q_{a,\ell}}{\sum_{\ell=1}^{5} (Q_{b,\ell} + Q_{a,\ell})}, \qquad P_{\text{micro}} = \frac{P_{b0} Q_{a0} + P_{a0} Q_{b0}}{Q_{b0} + Q_{a0}}, \qquad \Delta_{\text{micro}} = 10^4 \cdot \frac{P_{\text{micro}} - P_{\text{mid}}}{P_{\text{mid}}} \tag{1}
$$

$$
\widehat{\text{OBI}}_t^{\text{CLV}} = \operatorname{clip}\!\left(\frac{2 C_t - H_t - L_t}{\max(H_t - L_t, 10^{-12})}, -1, 1\right), \qquad s_{\text{eff}} = \max\!\left(0.05,\; \tfrac{1}{2} s_{\text{best}}(a) \cdot \left(1 - 0.35 \cdot \mathbf{1}\{q_t \cdot \widehat{\text{OBI}}_t < 0.25\}\right)\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\text{OBI}_5, P_{\text{micro}}$ | Top-5 L2 order-book imbalance (`[-1, 1]`) and Stoikov volume-weighted micro-price (exact parity with Phase 14 `arena_math`) |
| $s_{\text{best}}(a)$ | Empirical venue spread: Kraken `BTC = 0.56 bp`, `ETH = 1.24 bp`; Hyperliquid `SOL = 0.29 bp`, Alts `0.65 bp` |
| $\text{savings}_t$ | $\sum_a \lvert \Delta w_{a,t} \rvert \cdot \max(0, \tfrac{1}{2} s_{\text{Kraken}}(a) - s_{\text{eff}}(a)) / 10^4$ (`46.24 bp` total saved pre-2025) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #1 R15 PRE-2025 ENDING WEALTH & VERIFIED M2 SMART-ROUTER SAVINGS (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0150, Romano–Wolf p_adj = 0.0220, Holm (M=8) p_Holm = 0.0810. Achieved Round 15's highest pre-2025 wealth, saving 46.24 bp via dual-venue routing (28 pre-2025 + 37 retro SOL routes to Hyperliquid at 10.7x tighter 0.29 bp spread vs Kraken 3.11 bp); high 57.76% MaxDD kept CER_5 = +0.40%.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* J. Financ. Econom., 12(1), 47–88 (arXiv: `1011.6402v3`)
2. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35
3. **Barbon, A., & Ranaldo, A. (2024).** *On The Quality Of Cryptocurrency Markets: Centralized Versus Decentralized Exchanges.*
4. **Ardia, D., Guidotti, E., & Kroencke, T. A. (2024).** *Efficient Estimation of Bid-Ask Spreads from Open, High, Low, and Close Prices.*
5. **Lehalle, C.-A., & Mounjid, O. (2017).** *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency.*
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
8. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Stoikov, S. (2018).** *The Micro-Price: A High-Frequency Estimator of Future Prices.* Quantitative Finance, 18(12), 1959–1966.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pylades,
  author      = {{Black Candle Research}},
  title       = {Pylades: Round 15 Family V3 — R10-X5 v2 Core-Satellite + M2 Dual-Venue L2 OBI \& Stoikov Micro-Price Smart Router},
  institution = {Black Candle Research},
  number      = {BCR-WP-171},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round15-v3-x5-v2-dual-venue-l2-obi-smart-router/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-170 Phineus](./round15-v2-z1-v2-local-hurst-core-satellite.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-172 Tydeus →](./round15-v4-h2-v2-multitf-trend-h3-stops-l7-hwm.md)
