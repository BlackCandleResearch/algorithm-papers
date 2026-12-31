[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round9-z4-shadow-paper-engine-parity-and-law1-killswitch.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round9-z4-shadow-paper-engine-parity-and-law1-killswitch/)

# BCR-WP-138 · Philoctetes

**Round 9 Family Z4 — Track D Standalone Shadow-Paper Streaming Engine Zero-Drift Parity (350/350 Runs) & 480,000-Tick Kraken WS v2 L2 Law I Hysteresis Kill-Switch Stress**

*Philoctetes — The Zero-Drift Shadow Marksman and Hysteresis Sentinel*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-138` |
| **Designation** | **Philoctetes** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Event-driven streaming pure-Decimal ShadowBrokerEngine (shadow_paper_r9/, SHADOW_PAPER_ONLY) matching core_r9/ event-for-event + tick-level Kraken WS v2 depth-10 Law1KillSwitch state machine |
| **Universe** | Joint XBTUSD + ETHUSD (trial-01/) & 12-coin Z2_P1 (trial-01/ + trial-02/, < 2025-01-01T00:00:00Z) + 480,000 real prospective Kraken WS v2 top-10 L2 ticks (240,000 BTC/USD + 240,000 ETH/USD, book_continuity_fabricated_across_gaps == False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round9-z4-shadow-paper-engine-parity-and-law1-killswitch.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round9-z4-shadow-paper-engine-parity-and-law1-killswitch/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Before any future post-research shadow/paper observation can be trusted, two engineering risks must be mathematically closed offline: (1) **backtest-to-streaming engine drift** between batch research ledgers and event-driven streaming order engines, and (2) **live L2 microstructure kill-switch chatter** where single-tick spread/depth noise flickers a naive Law I maker-pause gate on and off thousands of times per session.

**Round 9 Family Z4 (Philoctetes)** builds and certifies the standalone, strictly offline-safe `shadow_paper_r9/` package (`LIVE_ENABLED = False`, `0` exchange API keys, `0` HMAC signing, `0` private REST/WS order URLs, AST-audited with `0` violations), proves exact **`exact-zero` (`<= standardized notional e-8`)** dual-engine parity against `core_r9/` across `350` runs including mid-stream atomic checkpoint recovery, and runs a `480,000`-tick Kraken WS v2 L2 Law I hysteresis & adversarial disconnect stress suite.

> *Does standalone `shadow_paper_r9/` achieve bit-exact `exact-zero` event-by-event streaming parity across all `2`-coin and `12`-coin Round 7–9 champions (`350/350` runs + atomic checkpoint resume) while eliminating Law I false-trip flicker across `480,000` real prospective Kraken WS v2 L2 ticks?*

## 2. Algorithm Specification

- **Hard Pre-Committed Gate (`R9-Z4-0146` `GATE_Z4_SHADOW_PARITY_AND_SAFETY`):** Must pass `100%` of: (a) AST safety audit (`0` live order endpoints/keys/HMAC), (b) `350/350` dual-engine streaming replay runs (`max_parity_usd_diff == exact-zero`), (c) mid-stream atomic JSON checkpoint/reload determinism (`idx = 1154`, `712` fills, `exact-zero` drift), and (d) `6/6` adversarial fail-closed disconnect/CRC32/zombie-bid stress tests. If any check fails, `p_holm_input` clamps to `1.0`.
- **Standalone `shadow_paper_r9/` Streaming Architecture (`SHADOW_PAPER_ONLY`):**
- : immutable safety constants (`LIVE_ENABLED = False`, `ORDER_ROUTING_MODE = "SHADOW_PAPER_ONLY"`) + AST audit harness.
- : Kraken WS v2 depth-10 order book maintaining CRC32 checksum validation, zombie-bid truncation beyond level 10, `15.0s` staleness guard, and `book_continuity_fabricated_across_gaps == False`.
- : 4-state hysteresis automaton (`NORMAL`, `MAKER_PAUSED_TAKER_FALLBACK`, `CASH_PARK`, `HALTED_DISCONNECT_RESNAPSHOT`) wired to `core_r9/` (`BTC`: Spread `P90 = 2.279 bp`, Depth `P10 = standardized notional`, OFI `abs(z) P95 = 0.740`; `ETH`: Spread `P90 = 3.410 bp`, Depth `P10 = standardized notional`, OFI `abs(z) P95 = 0.845`).
- , , : pure-`Decimal` streaming `ShadowBrokerEngine` with `exact-zero` accounting conservation (`<= standardized notional e-8`) and atomic JSON checkpointing.
- **Unpruned Matrix Coverage (`150` pre-registered cells: `R9-Z4-0001..0150`):** `146 VERIFIED` + `4 BLOCKED` (`R9-Z4-0147..0148` no historical 2015–2024 Kraken L2 archive; `R9-Z4-0149` Iron Shadow Safety Seal; `R9-Z4-0150` Iron Holdout Seal `2025+`) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Stateful Law I `low_liquidity` Hysteresis State Machine

At each valid WS v2 depth-10 tick $k$ (with CRC32 valid, book age $\Delta \tau_k \le 15.0\text{s}$, and zero gap fabrication), define the empirical Law I breach indicator:

$$
B_k = \mathbf{1}\!\left\{\text{Spread}_k > S_{P90} \;\lor\; \text{Depth}_{10,k} < D_{P10} \;\lor\; \lvert z_{\text{OFI},k} \rvert > Z_{P95}\right\} \tag{1}
$$

Consecutive breach and clean counters $c_{\text{bad},k}, c_{\text{ok},k}$ govern stateful hysteresis transitions parameterized by $(K_{\text{enter}}, K_{\text{recover}}) \in \{1, 3, 5\} \times \{3, 5, 10\}$:

$$
S_k = \begin{cases} \text{HALTED\_DISCONNECT\_RESNAPSHOT} & \text{if } \neg\text{CRC32}_k \lor \Delta \tau_k > 15\text{s} \lor \neg\text{Anchored}_k \\ \text{ACTIVE\_KILLSWITCH} & \text{if } S_{k-1} = \text{NORMAL} \land c_{\text{bad},k} \ge K_{\text{enter}} \\ \text{NORMAL} & \text{if } S_{k-1} \in \{\text{MAKER\_PAUSED}, \text{CASH\_PARK}\} \land c_{\text{ok},k} \ge K_{\text{recover}} \\ S_{k-1} & \text{otherwise} \end{cases} \tag{2}
$$

### 3.2 Pure-`Decimal` Conservation & Event-Exact Dual-Engine Parity Invariant

$$
\max_{r \in \{1..350\}} \max_{t} \left\lvert E_t^{\text{shadow}}(r) - E_t^{\text{batch}}(r) \right\rvert = \mathrm{C}_{\mathrm{notional}} \le \mathrm{C}_{\mathrm{notional}}^{-8}, \qquad \left\lvert \text{Cash}_t + \sum_a q_{a,t} P_{a,t} - E_t \right\rvert = \mathrm{C}_{\mathrm{notional}} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $S_{P90}, D_{P10}, Z_{P95}$ | Certified empirical Kraken WS v2 L2 Law I thresholds (`BTC`: `2.279 bp`, `standardized notional`, `0.740`; `ETH`: `3.410 bp`, `standardized notional`, `0.845`) |
| $K_{\text{enter}}, K_{\text{recover}}$ | Hysteresis entry persistence ticks (`3` optimal) and clean recovery confirmation ticks (`5` optimal) |
| $E_t^{\text{shadow}}, E_t^{\text{batch}}$ | Marked USD equity from standalone `shadow_paper_r9/` vs reference `core_r9/` |

## 5. Governance & Research Firewall

- **Status:** CONTINUE RESEARCH (EXPLORATORY) / QUALIFIED_DRAWDOWN_SPECIALIST — Objective-1 Full Replacement FAIL (p_IUT = 0.2307, p_Holm (M_R9=6) = 1.0000, p_RW StepM = 0.3001, live_enabled = false, paper_deployment_enabled = false, order_routing_mode = "SHADOW_PAPER_ONLY"); Objective-2 Lower-Drawdown Specialist PASS (5/5) (cumulative 6/47 across Rounds 1–9). Verified Breakthrough R9_DISC_4: Passed GATE_Z4_SHADOW_PARITY_AND_SAFETY with 0.00 max USD discrepancy across 350/350 dual-engine streaming runs (Z4_S3 == Z2_P1 =53,746.70), 0.00 mid-stream atomic JSON checkpoint-resume parity (idx = 1154, 712 fills), 6/6 fail-closed disconnect/CRC32/zombie-bid stress tests, and 0.00% false-trip flicker at (K_enter=3, K_recover=5) across 480,000 real prospective Kraken WS v2 L2 ticks (down from 65.32% BTC / 71.92% ETH at K_enter=1), while R9-Z4-0031 compounded to62,816.07.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* (`ESFAHANI-KUHN-2018-WDRO`).
2. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* (`ACERBI-2002-ES`).
3. **Vallois, P. (1983).** *Le problème de Skorokhod sur R.* (`VALLOIS-1983-SKOROKHOD`).
4. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* (`CDJ-2018-OBSIGNALS`).
5. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (`CJ-2016-EXEC`).
6. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* (`AS-2008-LOB`).
7. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* (`CONT-KUKANOV-2017-LOB`).
8. **Cont, R., & de Larrard, A. (2013).** *Price Dynamics in a Markovian Limit Order Market.* (`CONT-2013-MARKOV-LOB`).
9. **Huang, W., Lehalle, C.-A., & Rosenbaum, M. (2015).** *Simulating and Analyzing Order Book Data: The Queue-Reactive Model.* (`HLR-2015-QUEUE-REACTIVE`).
10. **Xu, K., Gould, M. D., & Howison, S. D. (2019).** *Multi-Level Order-Flow Imbalance in a Limit Order Book.* (`XGH-2019-MULTILEVEL-OFI`).
11. **Ardia, D., Guidotti, E., & Kroencke, T. A. (2024).** *Efficient Estimation of Bid-Ask Spreads from OHLC.* (`AGK-2024-OHLC-SPREAD`).
12. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (`RGVS-2023-SEQ`).
13. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* (`ZLH-2013-DDSTOP`).
14. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* (`BLDP-2014-DSR`).
15. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* (`R668-0002`).
16. **Patton, A., Politis, D. N., & White, H. (2009).** *Automatic Block-Length Selection Correction.* (`R668-0029`).
17. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (`R668-0032`).
18. **Cont, R., Kukanov, A., & Stoikov, S. (2014).** *The Price Impact of Order Book Events.* J. Financ. Econom., 12(1), 47–88 (`CKS-2014-OFI`, DOI: `10.1093/jjfinec/nbt003`).
19. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* (`PARKINSON-1980-RANGE`).
20. **Kaufman, P. J. (1995).** *Smarter Trading.* McGraw-Hill (`KAUFMAN-1995-ER`).
21. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* JASA, 89(428), 1303–1313 (`PR-1994-STATBOOT`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026philoctetes,
  author      = {{Black Candle Research}},
  title       = {Philoctetes: Round 9 Family Z4 — Track D Standalone Shadow-Paper Streaming Engine Zero-Drift Parity (350/350 Runs) \& 480,000-Tick Kraken WS v2 L2 Law I Hysteresis Kill-Switch Stress},
  institution = {Black Candle Research},
  number      = {BCR-WP-138},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round9-z4-shadow-paper-engine-parity-and-law1-killswitch/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-137 Peleus](./round9-z3-regime-breadth-core-sat-l2-and-10000path-stress.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-139 Teucer →](./round9-z5-proximal-eg-oco-universal-meta-portfolio.md)
