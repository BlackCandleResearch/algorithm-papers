[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round10-x5-l2-queue-impact-and-kraken-vip-aum-capacity.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round10-x5-l2-queue-impact-and-kraken-vip-aum-capacity/)

# BCR-WP-147 · Galatea

**Round 10 Family X5 — Track E Cont–de Larrard Top-10 L2 Queue-Position & Book-Impact Simulator + Causal Kraken Pro 30-Day Rolling VIP AUM Capacity Curve (multi-scale institutional notional)**

*Galatea — The Deep-Book Sea-Diviner of Queue Priority and Ten-Million Scale*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-147` |
| **Designation** | **Galatea** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Real 480,000-tick Kraken WS v2 L1..L10 depth-calibrated execution + TWAP/VWAP/CJ-Skewed multi-clip slicing + causal 30d rolling Kraken Pro VIP tier schedule (16/26 -> 0/10 bp) over R9-Z1-0025 (7-weekday mean) |
| **Universe** | Joint XBTUSD + ETHUSD (R9-Z1-0025, R8-Y6-0043, X1_P1) + 12-coin (R9-Z3-0029, 2.5x altcoin L2 friction scaling), strictly < 2025-01-01T00:00:00Z + 480,000 prospective live Kraken WS v2 L2 ticks + 6 quarantined retro cells |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round10-x5-l2-queue-impact-and-kraken-vip-aum-capacity.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round10-x5-l2-queue-impact-and-kraken-vip-aum-capacity/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Institutional deployment requires proving whether a strategy's edge survives multi-level limit-order-book impact at `multi-scale institutional notional` AUM, and how Kraken Pro's 30-day rolling VIP fee schedule interacts with orderbook depth. **Round 10 Family X5 (Galatea)** calibrates a Cont–de Larrard / Moallemi–Yuan `L1..L10` queue-position and book-impact simulator directly on **`480,000` live prospective Kraken WS v2 top-10 ticks** (`240k BTC` + `240k ETH`, zero gap fabrication) and maps a `99`-point `multi-scale institutional notional` AUM capacity curve across all `4` Black Candle champions.

> *Does causal 30-day Kraken Pro VIP fee compression plus CJ-skewed multi-clip passive slicing outweigh `L1..L10` book-walk impact up to institutional AUM (`>= multi-scale institutional notional`), and does it set new pre-2025 risk-adjusted records?*

## 2. Algorithm Specification

- **Real `L1..L10` Book Calibration (`480,000` Ticks):** Empirical one-sided depth ($D_{t,k}$, cumulative $C_{t,k}$: `BTC` `multi-scale institutional notional`, `ETH` `multi-scale institutional notional` in normal regime; `2.5x` altcoin multiplier) + square-root tail impact beyond `L10`.
- **Queue Priority & Multi-Clip Slicing (`TWAP`, `VWAP`, `CJ-Skewed`):** Evaluates queue-ahead fill probability, partial fills, adverse selection, and inventory-skewed slicing vs single-clip sweeps across `standardized notional, standardized notional, standardized notional, standardized notional, standardized notional, standardized notional, standardized notional, standardized notional, standardized notional, standardized notional`.
- **Causal 30d Rolling Kraken Pro VIP Tiers:** Strictly trailing 30-day cumulative USD volume compresses maker/taker fees from `16/26 bp` (`exact-zero`) down to `0/10 bp` (`>= standardized notional`), contrasted against flat-fee decay baselines (`16/26 bp` & `25/80 bp`).
- **Unpruned Matrix (`190` cells, `R10-X5-0001..0190`):** `181` pre-2025 verified + `6` quarantined retro + `3` excluded (`0` failed).

## 3. Mathematical Formulation

### 3.1 Empirical Top-10 Cumulative Depth & Book-Walk Impact

$$
D_{t,k} = \frac{1}{2}\!\left(p_{t,k}^{\text{bid}} q_{t,k}^{\text{bid}} + p_{t,k}^{\text{ask}} q_{t,k}^{\text{ask}}\right), \qquad C_{t,k} = \sum_{j=1}^{k} D_{t,j}, \qquad \delta_{t,k}^{\text{bps}} = \frac{10^4}{2 m_t}\!\left((p_{t,k}^{\text{ask}} - m_t) + (m_t - p_{t,k}^{\text{bid}})\right) \tag{1}
$$

### 3.2 Causal 30-Day Rolling VIP Fee Compression vs Book Impact Crossover

$$
V_{30\text{d}}(t) = \sum_{\tau \in [t - 30\text{d},\, t)} \text{Notional}_\tau, \qquad \text{NetCost}_{\text{bps}}(Q, t) = f_{\text{VIP}}\!\left(V_{30\text{d}}(t)\right) + \text{Impact}_{L_1..L_{10}}(Q_{\text{clip}}) + \text{AS}_{\text{queue}}(Q_{\text{clip}}) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $D_{t,k},\, C_{t,k}$ | Empirical one-sided USD depth at book level $k \in \{1,\dots,10\}$ and cumulative depth up to level $k$ |
| $\delta_{t,k}^{\text{bps}},\, m_t$ | Mid-relative price distance in basis points at level $k$ and book midprice $m_t$ |
| $V_{30\text{d}}(t),\, f_{\text{VIP}}(\cdot)$ | Strictly causal trailing `30d` USD volume and Kraken Pro maker/taker VIP fee tier (`16/26 -> 0/10 bp`) |
| $Q_{\text{clip}},\, \text{AS}_{\text{queue}}$ | Sliced child-order USD notional (`CJ-Skewed`) and passive queue adverse-selection cost |

## 5. Governance & Research Firewall

- **Status:** CONTINUE RESEARCH (EXPLORATORY) / QUALIFIED_DRAWDOWN_SPECIALIST (5/5 OBJ-2 PASS) — Objective-1 FAIL (p_IUT = 0.0949 / 0.0712 / 0.0524 — closest Obj-1 contender in program history at 90d block length; Holm M=6 = 0.5693, RW StepM = 0.2043); Objective-2 PASS (5/5) (7th cumulative specialist across R1–R10). Verified Discovery R10_DISC_1: Set All-Time Rounds 1–10 Pre-2025 Records, proving causal 30d VIP fee compression outweighs top-10 book impact up to Multi-Scale AUM with >= standardized notional institutional ceiling across all 4/4 champions.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (DOI: `10.1007/s10107-017-1172-1`).
2. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* BCR Validation & Microstructure Monograph (`HRP-VALIDATION-LOCAL`).
3. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
4. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18, 1–37 (DOI: `10.1007/s00780-013-0210-y`).
5. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII, LNM 986, 227–239 (DOI: `10.1007/BFb0068318`).
6. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* JSAI SIG-FIN 2019 (DOI: `10.11517/jsaisigtwo.2019.FIN-022_19`).
7. **Cont, R., & de Larrard, A. (2013).** *Price Dynamics in a Markovian Limit Order Market.* SIAM J. Financ. Math., 4(1), 1–25 (DOI: `10.1137/110856605`).
8. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (DOI: `10.1080/14697688.2016.1190030`).
9. **Lehalle, C.-A., & Mounjid, O. (2017).** *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency.* Mark. Microstruct. Liq., 3(1), 1750009 (DOI: `10.1142/S2382626617500095`).
10. **Kato, T. (2014).** *Non-linearity of Market Impact Functions: Empirical and Simulation-Based Studies.* Trans. JSIAM (DOI: `10.11540/jsiamt.24.3_203`).
11. **Wu, Lin, Jin & Tang (2025).** *Constrained Optimal Risk Sensitive Execution Problem with Stochastic LOB Depth.* Chin. J. Manag. Sci. (DOI: `10.16381/j.cnki.issn1003-207x.2023.1408`).
12. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (DOI: `10.1080/1350486X.2018.1434009`).
13. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (DOI: `10.1007/s11579-016-0162-z`).
14. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (DOI: `10.1080/14697680701381228`).
15. **Huang, W., Lehalle, C.-A., & Rosenbaum, M. (2015).** *Simulating and Analyzing Order Book Data: The Queue-Reactive Model.* J. Am. Stat. Assoc., 110(509), 107–122 (DOI: `10.1080/01621459.2014.982278`).
16. **Xu, K., Gould, M. D., & Howison, S. D. (2019).** *Multi-Level Order-Flow Imbalance in a Limit Order Book.* Mark. Microstruct. Liq., 4(3–4), 1950011 (`arXiv:1907.06230`).
17. **Ardia, D., Guidotti, E., & Kroencke, T. A. (2024).** *Efficient Estimation of Bid-Ask Spreads from Open, High, Low, and Close Prices.* J. Financ. Econ., 161, 103916 (DOI: `10.1016/j.jfineco.2024.103916`).
18. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (DOI: `10.1214/23-STS894`).
19. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
20. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
21. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
22. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
23. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (DOI: `10.1017/9781108883658`, SSRN `3469961`).
24. **Almgren, R., & Chriss, N. (2001).** *Optimal Execution of Portfolio Transactions.* J. Risk, 3(2), 5–39 (DOI: `10.21314/JOR.2001.041`).
25. **Moallemi, C. C., & Yuan, K. (2017).** *A Model for Queue Position Valuation in a Limit Order Book.* Columbia Business School Research Paper.
26. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* J. Financ. Econom., 12(1), 47–88 (DOI: `10.1093/jjfinec/nbt003`).
27. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (DOI: `10.1086/296071`).
28. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
29. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026galatea,
  author      = {{Black Candle Research}},
  title       = {Galatea: Round 10 Family X5 — Track E Cont–de Larrard Top-10 L2 Queue-Position \& Book-Impact Simulator + Causal Kraken Pro 30-Day Rolling VIP AUM Capacity Curve (multi-scale institutional notional)},
  institution = {Black Candle Research},
  number      = {BCR-WP-147},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round10-x5-l2-queue-impact-and-kraken-vip-aum-capacity/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-146 Epimetheus](./round10-x4-grossman-zhou-dd15-cushion-and-20000path-clayton-copula.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-148 Hecatoncheires →](./round10-x6-multi-champion-shadow-daemon-parity-and-7blocker-dossier.md)
