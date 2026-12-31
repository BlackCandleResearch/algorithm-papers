[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round11-h5-hydra-exec-ridgemlofi-hawkes-cj-laggedvip-capacity.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round11-h5-hydra-exec-ridgemlofi-hawkes-cj-laggedvip-capacity/)

# BCR-WP-153 · Melicertes

**Round 11 Head H5 (HYDRA-EXEC) — Dual-Lane RidgeMLOFI (L1..L5), Hawkes–Stoikov Microprice, Cartea–Jaimungal Switcher, Real Kraken L2 Winner's Curse Markout & 1-Day Lagged VIP Curve**

*Melicertes — The Harbor-Patron of Real L2 Markout and Lagged VIP Execution*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-153` |
| **Designation** | **Melicertes** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Dual-Lane Zero-Fabrication: Lane A real tick-level Kraken WS v2 L2 replay (94,812 ticks, 10s/60s/5m markout); Lane B 1-day causally lagged Kraken 30d VIP curve (10k..10M, 7-weekday mean) |
| **Universe** | Lane A: real live Kraken BTC/USD & ETH/USD WS v2 L2 books (>= 2026-12-01); Lane B: canonical 12-coin Kraken spot (< 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + quarantined retro diagnostic |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round11-h5-hydra-exec-ridgemlofi-hawkes-cj-laggedvip-capacity.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round11-h5-hydra-exec-ridgemlofi-hawkes-cj-laggedvip-capacity/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Naive touch-fill simulations ignore the "Winner's Curse" of passive limit orders (fills occur disproportionately when adverse price moves run through the quote), while contemporaneous VIP volume lookups risk subtle intra-day leakage. **Round 11 Head H5 (`HYDRA-EXEC` / Melicertes)** closes both gaps via a **Dual-Lane Zero-Fabrication Engine**: Lane A replays `RidgeMLOFI (L1..L5)`, Hawkes-adjusted Stoikov Microprice, Cartea–Jaimungal maker/taker switching, and dependent queue-sweep `10s/60s/5m` adverse markout directly on **`94,812` real live Kraken L2 ticks**; Lane B evaluates a strictly **`1`-day causally lagged** Kraken 30d VIP capacity curve across `standardized notional..standardized notional` AUM.

> *How large is empirical 60-second Winner's Curse adverse markout on live Kraken L2 books, and how much wealth lift does `1`-day lagged VIP maker execution retain over flat `80bp` retail taker fees up to `standardized notional` AUM?*

## 2. Algorithm Specification

- **Frozen New Parameters (`<= 3`):** `ridge_lambda = 10.0`, `eta_hawkes = 0.40`, `weekend_depth_ratio_floor = 0.75`.
- **Lane A (`94,812` Real Kraken L2 Ticks, `book_continuity_fabricated_across_gaps == False`):** Evaluates `12` `(BTC/ETH x BUY/SELL x 0/2/5 bp)` passive offset cells with exact queue-sweep + price-through fills and `10s/60s/5m` adverse markout vs missed-move opportunity cost.
- **Lane B (`1`-Day Lagged VIP Curve `standardized notional..standardized notional`):** Strictly lags rolling 30d volume by `1` full calendar day (`V_30d(t-1d)`), clearing BOTH flat `80bp` retail gate (`H5_S1`) and lagged VIP schedule + weekend depth floor (`0.75`).
- **Unpruned Matrix (`101` cells, `R11-H5-0001..0101`):** `611/611` global R11 reconciliation (`0` failed).

## 3. Mathematical Formulation

### 3.1 Ridge-Regularized Multi-Level OFI & Hawkes–Stoikov Microprice

$$
\hat{\beta}_{\text{MLOFI}} = \left(\mathbf{O}^\top \mathbf{O} + \lambda_{\text{ridge}} I_5\right)^{-1}\mathbf{O}^\top \Delta m, \qquad p_{\text{micro},t} = m_t + \frac{s_t}{2}\!\left(I_{1,t} + \eta_{\text{Hawkes}}\,\frac{\lambda_t^{\text{buy}} - \lambda_t^{\text{sell}}}{\lambda_t^{\text{buy}} + \lambda_t^{\text{sell}}}\right) \tag{1}
$$

### 3.2 Empirical 60-Second Winner's Curse Adverse Markout Gap

$$
\text{WC}_{60\text{s}} = \mathbb{E}\!\left[\text{MissedMove}_{60\text{s}} \;\middle\vert\; \text{Unfilled}\right] - \mathbb{E}\!\left[\text{Markout}_{60\text{s}} \;\middle\vert\; \text{Filled}\right] \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathbf{O},\, \lambda_{\text{ridge}}$ | `L1..L5` multi-level order-flow imbalance design matrix and Ridge penalty (`10.0`) |
| $p_{\text{micro},t},\, \eta_{\text{Hawkes}}$ | Hawkes-adjusted Stoikov microprice and buy/sell self-exciting intensity skew (`0.40`) |
| $\text{WC}_{60\text{s}}$ | Winner's Curse gap (bps) between unfilled adverse drift and filled 60s markout on live Kraken L2 |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — REAL WINNER'S CURSE MARKOUT & standardized notional VIP LIFT (0/6 R11 OBJ-1/OBJ-2) — Objective-1 FAIL (Holm 60d = 1.0000, RW 60d = 0.9987); Objective-2 FAIL (2/5). Verified Microstructure Breakthrough: Maker/lagged-VIP execution lifted ending wealth over flat 80bp retail taker H5_S1 (67,541.11) by +27,881.98 (+5.93 pp CER_5, -4.14 pp DD), measured exact 60s Winner's Curse adverse markout across 94,812 real live Kraken L2 ticks (0 gap fabrication), and verified monotonic 1-day lagged VIP compression up to10,000,000 AUM.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Cont, R., & de Larrard, A. (2013).** *Price Dynamics in a Markovian Limit Order Market.* SIAM J. Financ. Math., 4(1), 1–25 (DOI: `10.1137/110856605`).
2. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (DOI: `10.1080/14697688.2016.1190030`).
3. **Lehalle, C.-A., & Mounjid, O. (2017).** *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency.* Mark. Microstruct. Liq., 3(1), 1750009 (DOI: `10.1142/S2382626617500095`).
4. **Kato, T. (2014).** *Non-linearity of Market Impact Functions: Empirical and Simulation-Based Studies.* Trans. JSIAM (DOI: `10.11540/jsiamt.24.3_203`).
5. **Wu, Lin, Jin & Tang (2025).** *Constrained Optimal Risk Sensitive Execution Problem with Stochastic LOB Depth.* Chin. J. Manag. Sci. (DOI: `10.16381/j.cnki.issn1003-207x.2023.1408`).
6. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (DOI: `10.1080/1350486X.2018.1434009`).
7. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (DOI: `10.1007/s11579-016-0162-z`).
8. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (DOI: `10.1080/14697680701381228`).
9. **Huang, W., Lehalle, C.-A., & Rosenbaum, M. (2015).** *Simulating and Analyzing Order Book Data: The Queue-Reactive Model.* J. Am. Stat. Assoc., 110(509), 107–122 (DOI: `10.1080/01621459.2014.982278`).
10. **Xu, K., Gould, M. D., & Howison, S. D. (2019).** *Multi-Level Order-Flow Imbalance in a Limit Order Book.* Mark. Microstruct. Liq., 4(3–4), 1950011 (`arXiv:1907.06230`).
11. **Ardia, D., Guidotti, E., & Kroencke, T. A. (2024).** *Efficient Estimation of Bid-Ask Spreads from Open, High, Low, and Close Prices.* J. Financ. Econ., 161, 103916 (DOI: `10.1016/j.jfineco.2024.103916`).
12. **Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015).** *Hawkes Processes in Finance.* Mark. Microstruct. Liq., 1(1), 1550005 (DOI: `10.1142/s2382626615500057`).
13. **Morariu-Patrichi, M., & Pakkanen, M. S. (2021).** *State-dependent Hawkes processes and their application to limit order book modelling.* Quant. Finance, 22(3), 563–583 (DOI: `10.1080/14697688.2021.1983199`).
14. **Hansen, P. R., Kim, C., & Kimbrough, W. (2022).** *Periodicity in Cryptocurrency Volatility and Liquidity.* J. Financ. Econom., 22(1), 224–251 (DOI: `10.1093/jjfinec/nbac034`).
15. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
16. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
17. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
18. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
19. **Almgren, R., & Chriss, N. (2001).** *Optimal Execution of Portfolio Transactions.* J. Risk, 3(2), 5–39 (DOI: `10.21314/JOR.2001.041`).
20. **Moallemi, C. C., & Yuan, K. (2017).** *A Model for Queue Position Valuation in a Limit Order Book.* Columbia Business School Research Paper.
21. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* J. Financ. Econom., 12(1), 47–88 (DOI: `10.1093/jjfinec/nbt003`).
22. **Cont, R., Cucuringu, M., & Zhang, C. (2023).** *Cross-Impact of Order Flow Imbalance in Equity Markets.* Quant. Finance, 23(10), 1373–1393 (DOI: `10.1080/14697688.2023.2236159`).
23. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026melicertes,
  author      = {{Black Candle Research}},
  title       = {Melicertes: Round 11 Head H5 (HYDRA-EXEC) — Dual-Lane RidgeMLOFI (L1..L5), Hawkes–Stoikov Microprice, Cartea–Jaimungal Switcher, Real Kraken L2 Winner's Curse Markout \& 1-Day Lagged VIP Curve},
  institution = {Black Candle Research},
  number      = {BCR-WP-153},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round11-h5-hydra-exec-ridgemlofi-hawkes-cj-laggedvip-capacity/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-152 Machaon](./round11-h4-hydra-alloc-tyler-tailherc-wdro-adv-singlethrottle.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-154 Mentor →](./round11-h6-hydra-prime-unified-6head-delayed-eg-cpcv-liveops.md)
