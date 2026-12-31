[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hermes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/microstructure-router-and-hawkes/)

# BCR-WP-011 · Hermes

**MicrostructureExecutionRouter + CausalHawkesIntensityTracker**

*Hermes — The Winged Microstructure Router*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-011` |
| **Designation** | **Hermes** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | Event-driven at order arrival t_arr using live L2 depth (quote_age <= 12 s) and trade tape (120 s Hawkes window) |
| **Universe** | Single-asset spot across Kraken Pro/Retail and Hyperliquid tiers (100% quote- & base-unit scale-invariant) |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hermes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/microstructure-router-and-hawkes/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`MicrostructureExecutionRouter` bridges Card 01 (fee tiers), Card 04 (execution/liquidity), and Issue `#643` into a deterministic pure-stdlib execution planner. Given an order side, quantity, urgency, fee tier, L2 snapshot, and causal Hawkes trade-burst snapshot, it computes:

1. **Exact L2 Book-Walk & Stoikov Microprice Features:** Depth-decayed 5-level Order Book Imbalance (`OBI_5`), opposite-volume-weighted microprice skew, visible VWAP walk impact, and top-10 CRC32-verified depth bounds.
2. **Unit-Invariant $`O(1)`$ Bivariate Exponential-Kernel Hawkes Tracker:** Tracks directional buy/sell trade-arrival intensities $`(\lambda_t^+, \lambda_t^-)`$, total burst ratio, counter-flow pick-off toxicity, and co-directional runaway momentum with exact invariance under `1000x` quote or base-unit rescaling.
3. **Inventory- & Toxicity-Adjusted Avellaneda–Stoikov Post-Only Quote:** Anchors to a 50/50 mid/microprice fair value and retreats passively when counter-flow Hawkes toxicity surges (`never` crossing as taker into an opposing dump).
4. **Asymmetric Routing Law & Precedence Hierarchy:**
5. **Rule 0:** `PROTECTIVE_STOP` / `CATASTROPHIC_EXIT` → **unconditional `0 ms` market order**.
6. **Thin-Book Guard (above `< 1.23 bps` fee gate):** Caps size to `35%` of top-10 CRC32-verified opposing depth (`SKIP_THIN_BOOK` with `order_type="none"` if below `ordermin`/`costmin`, or `EXECUTE_PASSIVE_ONLY` post-only limit).
7. **Fee-Breakeven Gate (`maker_taker_diff >= 1.23 bps`):** Crosses immediately if maker–taker fee savings cannot clear passive adverse-selection cost.
8. **Expected Implementation Shortfall Comparison:** Routes `EXECUTE_PASSIVE_ONLY`, `adaptive_ttl` (`post_only_limit` → escalation), or immediate crossing based on net expected IS savings vs. Hawkes runaway chase risk.

## 2. Algorithm Specification

### Inputs

- `side` (`+1` buy / `-1` sell), `qty`, `urgency: ExecutionUrgency`, `fee_tier: FeeTierSpec`, `book: L2BookSnapshot | None`, `hawkes_snap: HawkesStateSnapshot | None`, `vol300_bps`, `inventory_weight`, `target_weight`, `passive_ttl_mult`.

### Invariants

- Strictly causal trade ingestion: `on_trade(ts, ...)` raises `ValueError` if `ts < last_ts`.
- Non-submittable thin-book aborts emit `should_submit=False, order_type="none"` (R41 P1-21 fail-loud invariant).
- `resolve_causal_kraken_pro_fee_tier(rolling_30d_volume_usd)` maps trailing 30d volume deterministically onto Kraken Pro fee brackets.

## 3. Mathematical Formulation

**Stoikov Microprice & Exponentially Decayed 5-Level OBI:**

```math
p_\mu = \frac{b_1 q_1^a + a_1 q_1^b}{q_1^b + q_1^a}, \qquad s_{\text{micro}} = 10^4 \frac{p_\mu - M}{M}, \qquad M = \frac{b_1 + a_1}{2} \tag{1}
```

```math
\text{OBI}_5 = \frac{B_5 - A_5}{B_5 + A_5}, \qquad B_5 = \sum_{k=0}^{4} e^{-0.20 k}\, b_{k+1} q_{k+1}^b, \qquad A_5 = \sum_{k=0}^{4} e^{-0.20 k}\, a_{k+1} q_{k+1}^a \tag{2}
```

**Unit-Invariant Bivariate Exponential-Kernel Hawkes Intensities ($`\beta = \ln 2 / 15\text{ s}^{-1}`$):** For aggressor trades $`(\tau_k, q_k, s_k)`$ with $`\tau_k \le t`$ and clamped impulse $`I_k = \operatorname{clip}(\vert q_k\vert / q_{\text{ref}},\, 0.1,\, 8.0)`$:

```math
\lambda_t^+ = \mu + \alpha \sum_{\tau_k \le t,\; s_k > 0} I_k\,e^{-\beta(t - \tau_k)}, \qquad \lambda_t^- = \mu + \alpha \sum_{\tau_k \le t,\; s_k < 0} I_k\,e^{-\beta(t - \tau_k)} \tag{3}
```

```math
\text{burst}_t = \max\!\left(1,\; \frac{\lambda_t^+ + \lambda_t^-}{2\mu}\right), \qquad \text{tox}_t(d) = -d \frac{\lambda_t^+ - \lambda_t^-}{\lambda_t^+ + \lambda_t^-}, \qquad \text{runaway}_t(d) = -\text{tox}_t(d) \tag{4}
```

**Avellaneda–Stoikov Reservation Price & Post-Only Quote Retreat:**

```math
p_{\text{fair}} = (1 - \xi) M + \xi p_\mu, \qquad r = p_{\text{fair}} \Bigl(1 - (w_{\text{inv}} - w^*)\,\gamma\,\sigma_{\text{sec}}^2\,T_{\text{ttl}}\Bigr) \tag{5}
```

```math
\delta_{\text{AS}} = \frac{1}{2}\gamma\,\sigma_{\text{bps,sec}}^2\,T_{\text{ttl}} + \frac{1}{\gamma}\ln\!\left(1 + \frac{\gamma}{\kappa}\right) \tag{6}
```

```math
\text{retreat}_{\text{bps}} = \min\!\Bigl(14.0,\;\; \text{vol\_excess}_{\text{bps}} + \text{tox\_retreat}_{\text{bps}} + \text{inv\_retreat}_{\text{bps}}\Bigr) \tag{7}
```

**Expected Implementation Shortfall Comparison:**

```math
\text{IS}_{\text{cross}} = f_{\text{taker}} + \max(0, \Delta p_{\text{walk}}), \qquad \text{IS}_{\text{passive}} = f_{\text{maker}} - \text{improve}_{\text{bps}} + \text{adverse}_{\text{bps}} \tag{8}
```

```math
\mathbb{E}[\text{IS}_{\text{routed}}] = \hat{p}_{\text{fill}}\,\text{IS}_{\text{passive}} + (1 - \hat{p}_{\text{fill}})\bigl(\text{IS}_{\text{cross}} + \text{runaway}_{\text{bps}}\bigr), \qquad \text{edge}_{\text{net}} = \text{IS}_{\text{cross}} - \mathbb{E}[\text{IS}_{\text{routed}}] \tag{9}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`p_\mu, \text{OBI}_5`$ | Stoikov microprice and depth-decayed 5-level OBI |
| $`\lambda_t^+, \lambda_t^-`$ | Causal Hawkes buy and sell arrival intensities |
| $`\text{tox}_t(d), \text{runaway}_t(d)`$ | Counter-flow pick-off toxicity & co-flow runaway momentum |
| $`r, \delta_{\text{AS}}`$ | AS reservation price & optimal half-spread |
| $`\hat{p}_{\text{fill}}, \text{edge}_{\text{net}}`$ | Estimated passive fill probability & expected net IS saving (bps) |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Core Engine & Meta-Bot Gate 3/6 Router (LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Avellaneda, M., & Stoikov, S. (2008). *High-Frequency Trading in a Limit Order Book*
2. Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015). *Hawkes Processes in Finance*
3. Cartea, Á., & Jaimungal, S. (2016). *Incorporating Order-Flow into Optimal Execution*
4. Cont, R., & de Larrard, A. (2013). *Price Dynamics in a Markovian Limit Order Market*
5. Guéant, O., Lehalle, C.-A., & Fernandez-Tapia, J. (2013). *Dealing with the Inventory Risk*
6. Guéant, O. (2017). *Optimal Market Making*
7. Stoikov, S. (2018). *The Micro-Price: A High-Frequency Estimator of Future Prices*. Quantitative Finance, 18(12), 1959–1966. DOI: `10.1080/14697688.2018.1489139`.
8. Hawkes, A. G. (1971). *Spectra of Some Self-Exciting and Mutually Exciting Point Processes*. Biometrika, 58(1), 83–90. DOI: `10.1093/biomet/58.1.83`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hermes,
  author      = {{Black Candle Research}},
  title       = {Hermes: MicrostructureExecutionRouter + CausalHawkesIntensityTracker},
  institution = {Black Candle Research},
  number      = {BCR-WP-011},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/microstructure-router-and-hawkes/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-010 Enceladus](./m3-shock-clustering.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-012 Atlas →](./p150-rv60-benchmark.md)
