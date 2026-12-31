[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/meta-bot-single-wallet-allocator.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/meta-bot-single-wallet-allocator/)

# BCR-WP-013 · Zeus

**meta-bot-single-wallet — Phase 4 Single-Wallet Six-Gate Meta-Bot Allocator (The Bot)**

*Zeus — The Sovereign Six-Gate Meta-Allocator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-013` |
| **Designation** | **Zeus** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | 5 s protective/valuation tick loop; 900 s (15 m) capped-entry retry interval; native sleeve bar clocks (4h / 1d) |
| **Universe** | Single-asset BTC/USD spot in V1 |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/meta-bot-single-wallet-allocator.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/meta-bot-single-wallet-allocator/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`The Bot` (`meta-bot-single-wallet`, Issue `#667`) consolidates signals from Black Candle's live independent paper strategy accounts into a **single standardized notional virtual Kraken BTC/USD spot wallet** with exact integer satoshi sleeve accounting ($\sum_s \text{sats}_s = \text{sats}_{\text{wallet}}$ asserted after every mutation), **zero-fee internal sleeve netting** before hitting the external order book, and **six deterministic sequential admission gates**—where risk-reducing exits and protective stops are strictly immune to Gates 2–6.

The live V1 bridge ( + ) reads the Primary and Venue SQLite databases through **read-only connections** (never mutating any V1/V2/Black Candle account row), writes only additive `meta_*` tables guarded by 10 SQLite `BEFORE INSERT/UPDATE` triggers forbidding `live_enabled != 0`, and consumes live Kraken BTC/USD 10-level REST depth + independent trade-flow Hawkes estimates .

## 2. Algorithm Specification

### V1 Blueprint Whitelist & Source Map (`DEFAULT_WHITELIST`, `V1_LIVE_SOURCES`)

| # | Blueprint Sleeve ID | Role | Edge Prior (bps) | Status |
| --- | --- | --- | --- | --- |
| 1 | `breakout-55-20_v2` | `breakout` | `200` | Active |
| 2 | `bc_p150_rv60_4h` | `trend` | `160` | Active |
| 3 | `bc_lb015_eight_ma_4h` | `trend` | `160` | Active |
| 4 | `bc_lb150_svapo_4h` | `trend` | `200` | Active |
| 5 | `obv_v2` | `trend` | `140` | Active |
| 6 | `sma100_v2` | `trend` | `120` | Active |
| 7 | `btc-range-reversion_v2` | `range_reversion` | `120` | Active |
| 8 | `bellman_spot_perp_carry` | `carry` | `80` | **Disabled in V1** (spot-only wallet) |

### Six Sequential Admission Gates (Exits & Protective Stops Immune to Gates 2–6)

1. **Gate 1 — Whitelist:** Rejects any `sleeve_id` not in `config.whitelist`.
2. **Gate 2 — Causal Regime & Bear Breadth:** Uses live 4h `OrthogonalRegimeEnsemble` posterior (`UNKNOWN`/stale fails closed). `CRASH` vetoes all directional buys (`carry` exempt); `BEAR` mutes `range_reversion`, halves gross cap (`0.50x`), and requires BTC `> SMA100`, `>= 50%` of 6 majors `> SMA100` (prospective floor 2026-10-01 → earliest complete 100d panel 2027-01-09 UTC), clear `F5` cash shield, and no defensive trim; `RANGE` mutes `breakout`/`trend`; `BULL` mutes `range_reversion`.
3. **Gate 3 — Expected Edge vs. Fee/L2/Hawkes Hurdle:** Verifies causality (`<= cycle_ts`), valid depth (`<= 12 s` old for buys), stop strictly below bid, and fresh `market_hawkes` (`<= 10 min`). Walks 10-level asks and reserves depth across sleeves. In V1, requires `expected_edge_bps >= 2 * round_trip_taker_fee + ask_walk_bps + hawkes_storm_penalty` (at 40 bp/side, fee hurdle alone is `160 bps`; at 80 bp/side, `320 bps` blocks all 7 sleeves).
4. **Gate 4 — Drawdown Circuit Breaker, `HarTiltM3Sizer` & Aggregate Caps:** Enforces `-10%` portfolio drawdown circuit breaker (`drawdown_breaker_pct = 0.10`), applies `HarTiltM3Sizer` on each sleeve's native clock with closed wallet episodes feeding Baker–McHale Kelly, and enforces per-asset cap (`0.40`) and gross spot exposure cap (`0.90`, halved to `0.45` in `BEAR`).
5. **Gate 5 — `C2c` Post-Stop Cooldown & Bellman Deadband:** Evaluates daily `C2c` `"decline_then_rise"` DFA at `c2c_decision_ts` (bars `<= 2 days` old) and checks Bellman cube-root no-trade deadband (28-day annualized log-return vol, `max_halfwidth = 0.02`).
6. **Gate 6 — Entry Safety, Mandatory Stop, Internal Netting & Optional `meta_f2` Staging:** Requires valid tick-aligned protective stop strictly below mark, clears exchange minimums, matches opposing buyer/seller sleeves internally at mid (**zero external fee/spread**, persisted in `meta_netting_receipts`), and executes staged `65%/35%` tranches (with optional M125/F2 bar 1–6 confirmation when `v1_m125_f2 = True`, off by default).

## 3. Mathematical Formulation

**Integer Satoshi Conservation & Internal Netting:**

$$
\sum_{s \in \mathcal{W}} n_{s,a}(t) = N_a^{\text{wallet}}(t) \quad \forall a, \qquad n_{\text{net}} = \min\!\left(\sum_{s \in \mathcal{B}} \Delta n_s^+,\;\; \sum_{s \in \mathcal{S}} \Delta n_s^-\right) \tag{1}
$$

$$
\text{Saved}_{\text{USD}} = \frac{n_{\text{net}}}{10^8} \cdot M_t \cdot \left(2 f_{\text{taker}} + s_{\text{spread}}\right) \tag{2}
$$

**Gate 3 V1 Cost Hurdle (Increases Only):**

$$
H_3(\text{bps}) = 2 \cdot (2 f_{\text{taker,bps}}) + \Delta p_{\text{walk,bps}}(\Delta Q) + 6.0 \cdot \mathbf{1}\!\left\{\text{burst}_t \ge 1.75\right\}, \qquad \text{pass}_3 \iff e_{\text{prior},s} \ge H_3 \tag{3}
$$

**Gate 4 Aggregate Allocation Constraints:**

$$
w_{s,t} \le \min\!\left(w_{s,t}^{\text{proposal}},\; w_{s,t}^{\text{HarTiltM3}}\right), \qquad \sum_{s \in \mathcal{W}_a} w_{s,t} \le 0.40, \qquad \sum_{s \in \mathcal{W}} w_{s,t} \le 0.90 \cdot \begin{cases} 0.50, & \text{BEAR} \\ 1.00, & \text{otherwise} \end{cases} \tag{4}
$$

**Gate 5 Volatility & Bellman Deadband:**

$$
\hat{\sigma}_{28,t} = \sqrt{365.25} \cdot \operatorname{SD}_{28}\!\left(\ln\frac{C_k}{C_{k-1}}\right), \qquad \delta_5 = \min\!\left(0.02,\; \delta_{\text{Bellman}}(\kappa_{\text{rt}}, \hat{\sigma}_{28,t})\right) \tag{5}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $n_{s,a}(t), N_a^{\text{wallet}}(t)$ | Virtual sleeve satoshis and physical wallet satoshis |
| $n_{\text{net}}$ | Internally matched satoshis avoiding external exchange fees |
| $e_{\text{prior},s}$ | Sleeve operator edge prior (`120–200 bps`) |
| $\delta_5$ | Gate 5 Bellman no-trade deadband half-width |

## 5. Governance & Research Firewall

- **Status:** Active Paper-Only V1 Service (bcbot-meta-bot.service, additive opt-in; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005). *Drawdown Measure in Portfolio Optimization*
2. Gârleanu, N., & Pedersen, L. H. (2013). *Dynamic Trading with Predictable Returns and Transaction Costs*
3. Busseti, E., Ryu, E. K., & Boyd, S. (2016). *Risk-Constrained Kelly Gambling*
4. Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015). *Hawkes Processes in Finance*

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026zeus,
  author      = {{Black Candle Research}},
  title       = {Zeus: meta-bot-single-wallet — Phase 4 Single-Wallet Six-Gate Meta-Bot Allocator (The Bot)},
  institution = {Black Candle Research},
  number      = {BCR-WP-013},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/meta-bot-single-wallet-allocator/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-012 Atlas](../01-core-math-engines/p150-rv60-benchmark.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-014 Athena →](./meta-rotation-31-selector.md)
