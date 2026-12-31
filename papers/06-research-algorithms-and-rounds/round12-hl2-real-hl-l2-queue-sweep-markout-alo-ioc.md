[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round12-hl2-real-hl-l2-queue-sweep-markout-alo-ioc.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round12-hl2-real-hl-l2-queue-sweep-markout-alo-ioc/)

# BCR-WP-156 · Nauplius

**Round 12 Family HL2 — Real Public Hyperliquid L2 vs Kraken L2 Queue-Sweep Markout & ALO/IOC Router**

*Nauplius — The Master Navigator of Reef Depths and Queue Currents*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-156` |
| **Designation** | **Nauplius** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Real public wss://api.hyperliquid.xyz/ws tick replay (l2Book + bbo + trades on BTC/ETH/SOL) + 10s/60s/5m dependent queue-sweep adverse-markout model feeding wf_2019_2024 7-schedule simulation |
| **Universe** | Live public Hyperliquid WS capture head-to-head against prospective Kraken WS v2 L2 (94,812+ ticks) + 12-coin pre-2025 evaluation |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round12-hl2-real-hl-l2-queue-sweep-markout-alo-ioc.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round12-hl2-real-hl-l2-queue-sweep-markout-alo-ioc/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Passive maker backtests frequently overstate realized edge by ignoring queue position and Winner's Curse adverse selection (filled orders coincide with adverse post-fill drift, while missed passive orders chase favorable momentum). **Round 12 Family HL2 (Nauplius)** captures real public Hyperliquid WebSocket L2/BBO/trade feeds (`0` exchange keys) and runs the exact same `L2Depth5Snapshot` dependent queue-sweep `10s/60s/5m` markout engine head-to-head against `94,812+` real Kraken WS v2 L2 ticks.

> *What is the empirical Hyperliquid vs Kraken L2 realized execution shortfall under dependent queue-sweep adverse markout, and how does adaptive `ALO` (post-only) compare against pure `IOC` (immediate-or-cancel)?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `alo_base_offset_bps = 1.5`, `alo_mlofi_coeff_bps = 1.4`, `alo_max_offset_bps = 12.0`.
- **Dependent Queue-Sweep & Winner's Curse Markout:** Orders fill strictly when real subsequent trade volume sweeps ahead-of-queue depth; filled legs are marked at `+10s`, `+60s`, and `+5m` mid-prices, while unfilled legs accrue missed-move chase shortfall.
- **ALO vs IOC Routing:** `HyperliquidALOIOCRouter` widens passive `ALO` offsets proportionally to causal multi-level order-flow imbalance (`MLOFI`), guards against crossing the touch (`0` cross-rejects on BTC replay), and falls back to `IOC` on urgent stops or momentum bursts.
- **Unpruned Matrix Coverage (`96` cells):** `93 VERIFIED` (`88` pre-2025 + `5` retro) + `3 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 MLOFI-Adaptive `ALO` Passive Offset & Realized Shortfall Decomposition

$$
\delta_{\text{ALO}}(t) = \operatorname{clip}\!\left(\delta_0 + \beta_{\text{MLOFI}} \cdot \max(0, -s_t \cdot \text{MLOFI}_t),\; 0,\; \delta_{\max}\right) \tag{1}
$$

$$
\text{Shortfall}_{\text{realized}} = p_{\text{fill}} \cdot \left(f_{\text{maker}} - \delta_{\text{ALO}} + \text{Markout}_{60\text{s}}\right) + (1 - p_{\text{fill}}) \cdot \left(f_{\text{taker}} + \text{MissedMove}_{60\text{s}}\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\delta_0, \beta_{\text{MLOFI}}, \delta_{\max}$ | Frozen base `ALO` offset (`1.5 bp`), `MLOFI` widening coefficient (`1.4 bp`), and cap (`12.0 bp`) |
| $s_t \in \{-1, +1\}$ | Order side (`+1` buy, `-1` sell) |
| $p_{\text{fill}}$ | Empirical dependent queue-sweep fill probability (`60.92%` on real BTC `0 bp` replay) |
| $\text{Markout}_{60\text{s}}, \text{MissedMove}_{60\text{s}}$ | Post-fill `60s` adverse mid-price drift (`+0.725 bp` BTC) vs unfilled missed move (`+2.074 bp` BTC; Winner's Curse gap `1.349 bp`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_Holm = 1.0000, p_RW (60d) = 0.9830); Objective-2 NOT_QUALIFIED (2/5). Verified Microstructure Breakthrough: Across 1,915 real public Hyperliquid WS L2/BBO ticks + 1,008 trades (0 reconnects, 0 errors), realized execution shortfall spanned 2.08–5.53 bp vs 12.80–16.72 bp on real Kraken WS v2 L2 (94,812+ ticks) — a ~3x–5x real venue execution advantage lifting HL2_P1 (28,130.04) by +2,400.05 over Kraken L2 (HL2_S4), while pure IOC revealed that paying 4.5–7.0 bp for fill certainty can beat shallow passive ALO misses during momentum bursts.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (DOI: `10.1007/s11579-016-0162-z`)
2. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* (DOI: `10.1080/1350486X.2018.1434009`)
3. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* (arXiv: `1011.6402v3`)
4. **Mariotti, T., Lillo, F., & Toscano, G. (2022).** *From Zero-Intelligence to Queue-Reactive: Limit Order Book Modeling.* (DOI: `10.48550/arxiv.2202.12137`)
5. **Jain, K., Firoozye, N., Kochems, J., & Treleaven, P. (2024).** *Limit Order Book Simulations: A Review.* (arXiv: `2402.17359v2`)
6. **Alfonsi, A., Fruth, A., & Schied, A. (2009).** *Optimal Execution Strategies in Limit Order Books with General Shape Functions.* (DOI: `10.1080/14697680802595700`)
7. **Bodor, H., & Carlier, L. (2025).** *Deep Learning Meets Queue-Reactive: A Framework for Realistic Limit Order Book Simulation.* (DOI: `10.48550/arxiv.2501.08822`)
8. **Barbon, A., & Ranaldo, A. (2024).** *On The Quality Of Cryptocurrency Markets: Centralized Versus Decentralized Exchanges.*
9. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
10. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
11. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
12. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
13. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026nauplius,
  author      = {{Black Candle Research}},
  title       = {Nauplius: Round 12 Family HL2 — Real Public Hyperliquid L2 vs Kraken L2 Queue-Sweep Markout \& ALO/IOC Router},
  institution = {Black Candle Research},
  number      = {BCR-WP-156},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round12-hl2-real-hl-l2-queue-sweep-markout-alo-ioc/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-155 Nausicaa](./round12-hl1-hyperliquid-14d-weighted-vip-spot-perp.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-157 Nisus →](./round12-hl3-hl-1h-funding-attribution-dynamic-spot-perp.md)
