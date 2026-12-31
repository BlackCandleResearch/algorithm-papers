[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Daedalus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/execution-643-policies/)

# BCR-WP-006 · Daedalus

**Issue #643 — Five L2 Execution Policies (A–E) & Conservative Replay Engine**

*Daedalus — The Five-Path Execution Architect*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-006` |
| **Designation** | **Daedalus** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | Tick/frame-level L2 book snapshots (depth 25) + trade tape (142,660 prints across ~11.2 h / 2 independent days) |
| **Universe** | Kraken spot BTC/USD (XBTUSD), standardized notional intended order size, long-or-cash |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Daedalus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/execution-643-policies/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Issue `#643` evaluates five pre-registered Level-2 order-execution policies (**A–E**) against identical mechanical buy/sell intents on CRC32-verified Kraken spot BTC/USD L2 captures (`200,278` frames, 25 bid/ask levels on 100% of frames, zero CRC failures). It implements a **conservative back-of-queue passive fill simulator** (resting buys fill only on sell-aggressor prints at or below limit price after consuming all displayed queue ahead; cancellations never shrink queue ahead) and exact **Implementation Shortfall (IS)** accounting valued against a common pre-declared deadline midpoint $`M_D`$.

The study demonstrated that on Kraken's 1-tick (`0.02 bps` median) BTC/USD book, **nearly 100% of passive savings come from the maker–taker fee differential** (`15 bps` at Pro Tier 0: 25/40 bps), whereas at zero fees passive policies lose `multi-scale institutional notional` per `standardized notional` to adverse selection.

## 2. Algorithm Specification

### Five Pre-Registered Execution Policies (`bc643/`)

| Policy | Name | Execution Rule | Mandatory Exit Behavior |
| --- | --- | --- | --- |
| **A** | `immediate_market` | Walk visible opposing L2 book at $`t_{\text{arrival}}`$; pay taker fee on filled quantity. | Immediate market |
| **B** | `marketable_limit` | Cross up to $`M_0 (1 \pm 5\text{ bps})`$ IOC; cancel unfilled remainder. | Immediate market |
| **C** | `post_only` | Join best same-side quote (`post_only`); cancel unfilled remainder at `300 s` deadline. | Immediate market (`mandatory_exit=True`) |
| **D** | `passive_then_market` | Join best same-side quote, wait `60 s`, cancel (with `150 ms` cancel latency), cross remaining quantity as taker. | Immediate market |
| **E** | `adaptive` | Fee-aware expected-cost selector choosing among pure passive hold (`edge >= 8 bps`, `depth >= 2x`, `vol <= 30 bps`), bounded passive-then-market (`edge >= 1 bp`), or immediate market (stale/thin/toxic books). | Always immediate market |

### Invariants

- Never interpolates or carries books across reconnect gaps (14 fresh verified snapshots; `2,491,252` pre-snapshot updates quarantined).
- Never double-counts half-spread on top of fill-based markouts.

## 3. Mathematical Formulation

**Implementation Shortfall (`bc643/`, ):** For intended size $`U`$ (BTC), side $`d \in \{+1, -1\}`$, fills $`\{(u_i, P_i)\}`$, arrival midpoint $`M_0`$, common 300 s deadline midpoint $`M_D`$, and total fees $`F`$ (USD):

```math
\text{IS}_{\text{USD}} = d \left[\sum_i u_i (P_i - M_0) + \left(U - \sum_i u_i\right)(M_D - M_0)\right] + F, \qquad \text{IS}_{\text{bps}} = 10^4 \frac{\text{IS}_{\text{USD}}}{U \cdot M_0} \tag{1}
```

**Fill-Anchored Markout & Net Edge Reconciliation (Panels 05 + 10):**

```math
m_h = d\,(M_{t+h} - P_f), \qquad E_h = u\,\bigl[d\,(M_{t+h} - P_f) + R - f\bigr] \tag{2}
```

**Adaptive Policy E Expected-Cost Rule:**

```math
\text{cost}_{\text{market}} = \frac{S}{2} + \Delta p_{\text{walk}} + f_{\text{taker}}, \qquad \text{cost}_{\text{passive}} = f_{\text{maker}} + 0.5\,\sigma_{\text{wait}} + \text{flow\_penalty} \tag{3}
```

```math
\text{edge} = \text{cost}_{\text{market}} - \text{cost}_{\text{passive}} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`U, (u_i, P_i)`$ | Intended BTC quantity and executed partial fills |
| $`M_0, M_D`$ | Arrival midpoint and common 300 s deadline midpoint |
| $`\text{IS}_{\text{USD}}, \text{IS}_{\text{bps}}`$ | Implementation shortfall (positive = cost) |
| $`m_h`$ | Post-fill midpoint markout at horizon $`h`$ (positive = favorable) |

## 5. Governance & Research Firewall

- **Status:** Historical Research Study — Insufficient Evidence for Policy Change (2026-12-21 review disposition: 1,292 mechanical probes, 0 matched genuine strategy decisions; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Avellaneda, M., & Stoikov, S. (2008). *High-Frequency Trading in a Limit Order Book*
2. Cont, R., & de Larrard, A. (2013). *Price Dynamics in a Markovian Limit Order Market*
3. Curato, G., Gatheral, J., & Lillo, F. (2017). *Optimal Execution with Non-Linear Transient Market Impact*
4. Durin, B., Rosenbaum, M., & Szymanski, G. (2026). *The Two Square-Root Laws of Market Impact*
5. Eisler, Z., Bouchaud, J.-P., & Kockelkoren, J. (2012). *The Price Impact of Order Book Events: Market Orders, Limit Orders and Cancellations*
6. Gould, M. D., et al. (2013). *Limit Order Books*
7. Guéant, O., Lehalle, C.-A., & Fernandez-Tapia, J. (2013). *Dealing with the Inventory Risk*
8. Guéant, O. (2017). *Optimal Market Making*
9. `research/trading-bot/execution-643/` · [] · `references/` · `references/references.bib`
10. Perold, A. F. (1988). *The Implementation Shortfall: Paper vs. Reality*. Journal of Portfolio Management, 14(3), 4–9. DOI: `10.3905/jpm.1988.409150`.
11. Glosten, L. R., & Milgrom, P. R. (1985). *Bid, Ask and Transaction Prices in a Specialist Market with Heterogeneously Informed Traders*. JFE, 14(1), 71–100. DOI: `10.1016/0304-405X(85)90044-3`.
12. Almgren, R., & Chriss, N. (2001). *Optimal Execution of Portfolio Transactions*. Journal of Risk, 3(2), 5–39. DOI: `10.21314/JOR.2001.041`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026daedalus,
  author      = {{Black Candle Research}},
  title       = {Daedalus: Issue #643 — Five L2 Execution Policies (A–E) \& Conservative Replay Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-006},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/execution-643-policies/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-005 Proteus](./causal-regime-modulator.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-007 Atalanta →](./f104-multiscale-efficiency.md)
