[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/mix-08-liquidity-microstructure.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/mix-08-liquidity-microstructure/)

# BCR-WP-080 · Amphitrite

**MIX-08 · L2 Liquidity-Regime & Microstructure Adaptive Execution Overlay**

*Amphitrite — The Order-Book Depth Navigator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-080` |
| **Designation** | **Amphitrite** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | Real-time L2 snapshot synchronized to 4h / 1m order routing (l2_thin_spread_bps = 15, l2_exhausted_walk_bps = 45) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/mix-08-liquidity-microstructure.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/mix-08-liquidity-microstructure/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MIX-08` couples Black Candle's regime posterior with live **Channel `C7_L2_LIQUIDITY` order-book microstructure** (`NORMAL`, `THIN_PASSIVE`, `EXHAUSTED`, `UNKNOWN`). When L2 depth is exhausted (`book_walk_bps >= 45` bps or `+inf`), `MIX-08` vetoes all new entries (`SKIP`) and moves target sleeves to 100% cash; when the book is thin (`spread >= 15` bps, `book_walk >= 22.5` bps, or `LawI low_liquidity == TRUE`), it halves new directional sleeve sizes and enforces maker-only `post_only_limit` routing. On normal depth with an `F3` coil breakout launch and low venue taker fees ($\le 25$ bps), it upgrades to `marketable_limit` to avoid adverse-selection missed fills — while keeping protective stops strictly exempt at `0ms` market execution.

## 2. Algorithm Specification

### 2.1 Inputs

- Base `RouterDecision` + `post.l2_liquidity_state`, `coil_breakout_launch`, and `RouterConfig.venue_taker_bps` (default `40.0`).

### 2.2 L2 State Classification (`_resolve_l2_state`) & Routing Rules

| `L2LiquidityState` | Trigger Condition | Entry Permissions | Sleeve Sizing | Order Type |
| --- | --- | --- | --- | --- |
| **`EXHAUSTED`** | `book_walk_bps == +inf` OR `>= 45.0` bps | All archetypes `SKIP` | `100%` `cash_reserve` | `post_only_limit` |
| **`THIN_PASSIVE`** | `law1_low_liq == TRUE` OR `spread >= 15.0` bps OR `walk >= 22.5` bps | Baseline | Directional sleeves $\times 0.50$ | `post_only_limit` |
| **`NORMAL` / `UNKNOWN`** + `coil_breakout_launch` + `taker <= 25 bps` | Healthy depth + high-urgency breakout | Baseline | Baseline | `marketable_limit` |
| **`NORMAL` / `UNKNOWN`** (Default) | Standard conditions | Baseline | Baseline | `post_only_limit` |

- **Protective-exit priority**: `protective_exit_permission` is hard-locked to `ContextPermission.ALLOW` (`0ms` market exit, completely exempt from `EXHAUSTED` / `THIN_PASSIVE` entry restrictions).

## 3. Mathematical Formulation

L2 state classifier (strictly `UNKNOWN` if all three L2 measurements are `None`):

$$
L_t^{\text{L2}} = \begin{cases}
\text{EXHAUSTED} & \text{if } w_{\text{walk},t} = +\infty \;\lor\; w_{\text{walk},t} \ge 45\text{ bps},\\
\text{UNKNOWN} & \text{if } s_t^{\text{L2}} = d_t^{\text{L2}} = w_{\text{walk},t} = \text{None},\\
\text{THIN\_PASSIVE} & \text{if } \text{law1\_low\_liq}_t = \text{TRUE} \;\lor\; s_t^{\text{L2}} \ge 15\text{ bps} \;\lor\; w_{\text{walk},t} \ge 22.5\text{ bps},\\
\text{NORMAL} & \text{otherwise.}
\end{cases} \tag{1}
$$

Sleeve scaling and order-type dispatch:

$$
w_{k,t} = \begin{cases} 0 & L_t^{\text{L2}} = \text{EXHAUSTED},\\ 0.5\,w_{k,t}^{\text{base}} & L_t^{\text{L2}} = \text{THIN\_PASSIVE},\\ w_{k,t}^{\text{base}} & \text{otherwise,}\end{cases} \qquad \text{order}_t = \begin{cases}\text{marketable\_limit} & L_t^{\text{L2}} \notin \{\text{EXHAUSTED},\text{THIN}\} \land \text{launch}_t \land f_{\text{taker}} \le 25\text{ bps},\\ \text{post\_only\_limit} & \text{otherwise.}\end{cases} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $L_t^{\text{L2}}$ | `post.l2_liquidity_state` | Causal Channel 7 order-book liquidity state |
| $s_t^{\text{L2}}, w_{\text{walk},t}$ | `l2_spread_bps`, `book_walk_bps` | Live L2 spread and marginal book-walk slippage (bps) |
| $f_{\text{taker}}$ | `self.config.venue_taker_bps` | Venue taker fee rate in basis points |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Cont & Kukanov (2017) — *Optimal Order Placement in Limit Order Markets* (`Quantitative Finance`, DOI: `10.1080/14697688.2016.1190030`)
2. Cartea & Jaimungal (2016) — *Incorporating Order-Flow into Optimal Execution* (`Mathematics and Financial Economics`, DOI: `10.1007/s11579-016-0162-z`)
3. Lehalle & Mounjid (2017) — *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency* (`MML`, DOI: `10.1142/S2382626617500095`)
4. Bacry, Mastromatteo & Muzy (2015) — *Hawkes Processes in Finance* (`Market Microstructure and Liquidity`, DOI: `10.1142/s2382626615500057`)
5. Xu, Gould & Howison (2019) — *Multi-Level Order-Flow Imbalance in a Limit Order Book* (`arXiv:1907.06230`)
6. Wynne, Chen & Rahimi — *Short-Term Price Prediction Using Limit Order Book Data for Low-Liquidity Markets*
7. Cont, R., Kukanov, A., & Stoikov, S. (2014). "The price impact of order book events." *Journal of Financial Econometrics*, 12(1), 47–88. DOI: `10.1093/jjfinec/nbt003`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026amphitrite,
  author      = {{Black Candle Research}},
  title       = {Amphitrite: MIX-08 · L2 Liquidity-Regime \& Microstructure Adaptive Execution Overlay},
  institution = {Black Candle Research},
  number      = {BCR-WP-080},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/mix-08-liquidity-microstructure/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-079 Geryon](./mix-07-multiple-timeframes.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-081 Cassandra →](./own-btc-crash-hazard-v1.md)
