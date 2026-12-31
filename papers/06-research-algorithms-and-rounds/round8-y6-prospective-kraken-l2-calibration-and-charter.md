[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round8-y6-prospective-kraken-l2-calibration-and-charter.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round8-y6-prospective-kraken-l2-calibration-and-charter/)

# BCR-WP-134 · Leucothea

**Round 8 Family Y6 — Track C Prospective Live Kraken L2 Calibration, Empirical Law I low-liquidity Resolution, ε_queue = 5 bp Audit & Pre-Holdout Governance Charter**

*Leucothea — The Live Order-Book Depth Guardian and Drawdown Veil*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-134` |
| **Designation** | **Leucothea** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Prospective WS v2 top-10 L2 book calibration (480,000 ticks, ts >= 2026-12-01) bridged onto pre-2025 weekly 4-simplex zero-mean 50/50 NCO + l2-WDRO + PCA-AR + Chop-SPRT (7-weekday Mon..Sun mean) & 1m L2-calibrated execution |
| **Universe** | Prospective live Kraken WS v2 L2 (BTC/USD, ETH/USD, 0 historical 2025+ bars) calibrated onto pre-2025 XBTUSD_ETHUSD (trial-01/, < 2025-01-01T00:00:00Z) + 12-coin Y6_S1 |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round8-y6-prospective-kraken-l2-calibration-and-charter.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round8-y6-prospective-kraken-l2-calibration-and-charter/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Across Rounds 1–7, Five Laws Law I `low_liquidity` remained `UNKNOWN` and the passive-maker queue-adverse parameter `eps_queue = 5 bp` rested on uncalibrated OHLCV bar assumptions (`R7-FL-0005..0006` and `R7-W-0303..0305` explicitly `BLOCKED`).

**Round 8 Family Y6 (Leucothea)** resolves both microstructure blind spots without touching a single byte of historical `2025+` OHLCVT holdout (`holdout_rows_parsed == 0`). Ingesting **`480,000` strictly prospective live Kraken WS v2 top-10 L2 book ticks** (`240,000` `BTC/USD` across `11` valid snapshot sessions + `240,000` `ETH/USD` across `8` valid snapshot sessions, zero gap fabrication), Y6 empirically resolves Law I `low_liquidity` kill-switch thresholds, validates `eps_queue = 5 bp` against actual top-of-book queue depletion, applies those empirical L2 friction curves to pre-2025 `2019–2024` histories (`Y6_P1`, `Y6_S1`, `Y6_S2`), and locks the single-shot burn-once `2025+` Holdout Unsealing & Forward-Paper Governance Charter (`docs/`).

> *Architectural Precision Note:* Frozen (`r8-manifest-freeze-v1`) defines `R8-Y6-0043` (`Y6_P1_L2_CALIBRATED_EXEC_STRESS`) as the **2-coin 4-sleeve (`BTC+ETH` on `trial-01`) 50/50 NCO + Euclidean `l2`-WDRO + PCA Absorption + Chop-Damped Vol-SPRT Apex blend under empirical Kraken L2-calibrated execution** — whose exact unaugmented pre-L2 counterpart is `R8-Y5-0044` (`standardized notional`, `+17.75% CER_5`, `18.19%` MaxDD), NOT pure-NCO `R8-Y1-0023`.

> *Does empirical live Kraken L2 orderbook calibration validate `eps_queue = 5 bp`, resolve Law I `low_liquidity` thresholds, preserve pre-2025 edge under realistic spread/depth/queue friction, and qualify `Y6_P1` under Objective 1 (`Holm M_R8 = 6`) or Objective 2 (`5/5` drawdown specialist)?*

## 2. Algorithm Specification

- **Prospective Live Kraken WS v2 Top-10 L2 Parser (`core_r8/`):** Enforces `ts >= 2026-12-01T00:00:00Z` strictly on prospective captures (`prospective-kraken-btcusd-l2/`, `crossasset-eth-sc-20261209/l2/`), resets cleanly at session boundaries (`book_continuity_fabricated_across_gaps == False`), and measures `P10/P50/P90/P99` spreads, top-10 USD book depth, Cont–Kukanov–Stoikov (2014) BBO OFI (`impact_beta`, `|z| P95`), and queue-depletion survival across `{0, 2, 5, 10, 15, 25} bp` maker offsets.
- **Empirical Law I `low_liquidity` Resolution :** Upgrades all `216` verified Family Y6 cells from `UNKNOWN` to `PROSPECTIVE_L2_CALIBRATED_90P_SPREAD_10P_DEPTH`:
- `BTC/USD`: `Spread P90 = 2.279 bps`, `Top-10 Depth P10 = standardized notional`, `CKS OFI |z| P95 = 0.740`, empirical `eps_queue P50/P90 = 0.430 / 0.430 bps` (`< 5 bp` validated!).
- `ETH/USD`: `Spread P90 = 3.410 bps`, `Top-10 Depth P10 = standardized notional`, `CKS OFI |z| P95 = 0.845`, empirical `eps_queue P50/P90 = 0.911 / 0.911 bps` (`< 5 bp` validated!).
- **Pre-2025 L2-Calibrated Execution Bridge :** Transfers calibrated half-spreads (`normal 0.182 bp`, `low_liq 1.705 bp`), depth slippage (`0.05 / 0.25 bp`), `eps_queue = 5.0 bp`, `ofi_1m_gain_ratio = 0.50`, and `10%` low-liquidity fill haircut strictly onto `< 2025-01-01` histories (`Y6_P1`, `Y6_S1` 12-coin + `1.75x` altcoin depth scaling, `Y6_S2` R7 `S_P1`, Law I pause fallback, and `{0..25} bp` monotonic offset sweep).
- **Pre-Holdout & Forward-Paper Governance Charter:** Commits frozen module SHA-256 hashes (`R7-S-0021`, `R8-Y1-0023..R8-Y6-0043`), single-shot burn-once `2025+` unsealing thresholds (`<= 3` finalists, explicit written Owner sign-off, zero post-unseal edits), runtime kill-switches (`15.0s` stale-quote halt, Law I passive pause, `20.0%` paper drawdown circuit breaker, `exact-zero.000001` Decimal conservation halt), and preserves all `7` upstream `BLOCKER-*` holds (`live_enabled = false`).
- **Matrix Coverage (`220` pre-registered cells: `R8-Y6-0001..0220`):** `216 VERIFIED` + `4 BLOCKED` (`2` historical `2015–2024` Kraken L2 missing-archive honesty blocks + `2` Hyperliquid blocks) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Prospective Top-10 L2 Spread, Depth & Cont–Kukanov–Stoikov (2014) OFI

From top-10 reconstructed WS v2 book levels $(p_{b,l,n}, q_{b,l,n}, p_{a,l,n}, q_{a,l,n})_{l=1}^{10}$ with mid-price $m_n = \frac{1}{2}(p_{a,1,n} + p_{b,1,n})$:

$$
s_{\text{bps}, n} = 10^4\,\frac{p_{a,1,n} - p_{b,1,n}}{m_n}, \qquad D_{10,\text{USD}, n} = \sum_{l=1}^{10}\left(p_{b,l,n}\,q_{b,l,n} + p_{a,l,n}\,q_{a,l,n}\right) \tag{1}
$$

$$
e_n = \Delta W_n^b - \Delta W_n^a, \qquad \Delta m_n = \beta_{\text{OFI}}\,\text{OFI}_n + \eta_n \tag{2}
$$

### 3.2 Empirical Law I `low_liquidity` Kill-Switch & Pre-2025 L2 Execution Friction

$$
\mathcal{I}_{\text{low\_liq}, n} = \mathbf{1}\!\left(s_{\text{bps}, n} \ge Q_{0.90}(s_{\text{bps}}) \;\lor\; D_{10,\text{USD}, n} \le Q_{0.10}(D_{10,\text{USD}}) \;\lor\; |z_{\text{OFI}, n}| \ge Q_{0.95}(|z_{\text{OFI}}|)\right) \tag{3}
$$

$$
c_{\text{L2-exec}} = c_{\text{fee}} + \tfrac{1}{2}\hat{s}_{\text{L2}}(\text{regime}) + \hat{\psi}_{\text{depth}}(\text{regime}) + \varepsilon_{\text{queue}}, \qquad \varepsilon_{\text{queue}}^{\text{emp}} = \begin{cases} 0.430\text{ bp} < 5.0\text{ bp}, & \text{BTC/USD}, \\ 0.911\text{ bp} < 5.0\text{ bp}, & \text{ETH/USD.} \end{cases} \tag{4}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $s_{\text{bps}, n}, D_{10,\text{USD}, n}$ | Instantaneous top-of-book bid-ask spread (bps) and cumulative top-10-level USD book depth |
| $e_n, \beta_{\text{OFI}}$ | Cont–Kukanov–Stoikov BBO order-flow imbalance event (`exact-zero.191 bp / standardized notional`, `t = 98.60` on BTC) |
| $Q_{0.90}(s), Q_{0.10}(D_{10}), Q_{0.95}(\lvert z_{\text{OFI}} \rvert)$ | Empirically resolved Five Laws Law I `low_liquidity` trigger thresholds (`2.279/3.410 bps`, `standardized notional /standardized notional`, `0.740/0.845`) |
| $\varepsilon_{\text{queue}}^{\text{emp}}$ | Empirical L2 queue-depletion adverse-selection cost validating our conservative `5.0 bp` pass-through assumption |

## 5. Governance & Research Firewall

- **Status:** CONTINUE RESEARCH (EXPLORATORY) / QUALIFIED_DRAWDOWN_SPECIALIST (Exploratory) — Objective-1 Full Replacement FAIL (p_IUT = 0.4697, p_Holm (M_R8=6) = 1.0000, p_RW StepM = 0.8311, live_enabled = false, paper_deployment_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist PASS (5/5) — becoming only the SECOND pre-registered primary across Rounds 1–8 (2 / 41 alongside Round 7 R7-S-0021 Diomedes) to clear all 5/5 Obj-2 and ex_top_3 / ex_best_year concentration checks, and the FIRST verified under empirical live Kraken L2 spread, depth, and CKS OFI calibration.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* J. Financ. Econom., 12(1), 47–88 (`CKS-2014-OFI`, DOI: `10.1093/jjfinec/nbt003`, `arXiv:1011.6402v3`).
2. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (`CDJ-2018-OBSIGNALS`, DOI: `10.1080/1350486X.2018.1434009`).
3. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
4. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
5. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (`CONT-KUKANOV-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
6. **Cont, R., & de Larrard, A. (2013).** *Price Dynamics in a Markovian Limit Order Market.* SIAM J. Financ. Math., 4(1), 1–25 (`CONT-2013-MARKOV-LOB`, DOI: `10.1137/110856605`).
7. **Huang, W., Lehalle, C.-A., & Rosenbaum, M. (2015).** *Simulating and Analyzing Order Book Data: The Queue-Reactive Model.* J. Am. Stat. Assoc., 110(509), 107–122 (`HLR-2015-QUEUE-REACTIVE`, DOI: `10.1080/01621459.2014.982278`).
8. **Xu, K., Gould, M. D., & Howison, S. D. (2019).** *Multi-Level Order-Flow Imbalance in a Limit Order Book.* Market Microstructure and Liquidity, 4(3–4), 1950011 (`XGH-2019-MULTILEVEL-OFI`, DOI: `10.48550/arXiv.1907.06230`).
9. **Ardia, D., Guidotti, E., & Kroencke, T. A. (2024).** *Efficient Estimation of Bid-Ask Spreads from Open, High, Low, and Close Prices.* J. Financ. Econ., 161, 103916 (`AGK-2024-OHLC-SPREAD`, DOI: `10.1016/j.jfineco.2024.103916`).
10. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
11. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
12. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
13. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
14. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026leucothea,
  author      = {{Black Candle Research}},
  title       = {Leucothea: Round 8 Family Y6 — Track C Prospective Live Kraken L2 Calibration, Empirical Law I low-liquidity Resolution, ε_queue = 5 bp Audit \& Pre-Holdout Governance Charter},
  institution = {Black Candle Research},
  number      = {BCR-WP-134},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round8-y6-prospective-kraken-l2-calibration-and-charter/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-133 Agamemnon](./round8-y5-12coin-24sleeve-flagship-and-3000path-stress.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-135 Idomeneus →](./round9-z1-apex-core-nco-l2wdro-wklin-vm1-maker-sprt.md)
