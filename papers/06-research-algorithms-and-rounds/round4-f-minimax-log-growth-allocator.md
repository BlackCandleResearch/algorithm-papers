[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Deimos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round4-f-minimax-log-growth-allocator/)

# BCR-WP-109 · Deimos

**Round 4 Family F — Minimax Worst-Block Log-Growth Allocator**

*Deimos — The Worst-Quarter Minimax Allocator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-109` |
| **Designation** | **Deimos** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC meta-allocation governing a fast 4h sleeve (p150_rv60_canonical) and a slow weekly sleeve (tangent) under one standardized notional cash constraint |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), 2 sleeves + Cash on spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Deimos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round4-f-minimax-log-growth-allocator/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 2 Family E showed that combining five highly correlated 4h trend parents produced `exact-zero` internal netting savings and diluted the best sleeve (`p150`). Round 4 Family F instead paired two genuinely **distinct-clock sleeves** inside one `standardized notional` shared spot ledger:

1. **Fast Sleeve:** `p150_rv60_canonical` (`4h` breakout, `~23.5%` exposure, continuous 1m `2 × ATR14` stop).
2. **Slow Sleeve:** Weekly linear drift control (`#45` `tangent`, `~50%` exposure, smooth weekly rebalance).

To guard against overfitting sleeve weights to a single bull quarter, Family F formulated a **multi-prior minimax worst-quarter log-growth optimization** (Garlappi, Uppal & Wang, 2007; Busseti, Ryu & Boyd, 2016) with 50% positive drift shrinkage and explicit turnover cost:

> *Does dynamically choosing `(w_fast, w_slow, w_cash)` to maximize the minimum 13-week quarterly mean log growth across the trailing 4 quarters (52 weeks) — with sleeve-isolated continuous 1m stops and zero double-charging — beat static `50/50` netting (`F_C2`) and exposure-matched `P150 + Cash` after `80 bp/side` friction?*

## 2. Algorithm Specification

- **Two Decoupled Cost-Embedded Reference Sleeves:**
- Compute net weekly returns $`\{r_{\text{fast},\tau}^{\text{net}}, r_{\text{slow},\tau}^{\text{net}}\}_{\tau=0}^{51}`$ over the trailing 52 weeks with execution friction already embedded (preventing double-charging of internal sleeve turnover).
- **Conservative 50% Positive Drift Shrinkage:**
- For each sleeve $`s \in \{\text{fast}, \text{slow}\}`$, shrink positive trailing 52-week mean returns downward by 50% before forming the 4 quarterly blocks.
- **Minimax 4×13-Week Log-Growth Objective:**
- Evaluate candidate simplex allocations $`c = (w_{\text{fast}}, w_{\text{slow}}, w_{\text{cash}}) \in \Delta_3`$ over a frozen discrete simplex grid.
- Score each candidate by the **worst (minimum)** of the four 13-week quarterly mean log-growth rates minus the incremental rebalance cost from current weight $`u_t`$.
- **Exact Shared Spot Ledger & Zero-Residual Attribution Bridge:**
- Virtual sleeve inventories `qty_fast + qty_slow == physical_qty` (`Decimal` exact), isolating P150's fill-anchored `2 × ATR14` 1m protective stop exclusively to `qty_fast`.
- Exact telescoping attribution bridge from segregated `50/50` (`F_C1`) $`\to`$ netted `50/50` (`F_C2`) $`\to`$ intermediate control (`F_C3`) $`\to`$ `F_P1`.
- **Comparators & Controls:**
- `F_C1`: Segregated `50/50` (`standardized notional` fast + `standardized notional` slow).
- `F_C2`: Static shared-cash netted `50/50` (`standardized notional`).
- `P150 + Cash`: Exposure-matched cash-diluted Native P150.
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`), `standardized notional` shared spot wallet, strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Slow Reference Sleeve (`tangent`) Target Weight

With trailing 13-week sum of causally 26-week-standardized clipped weekly returns $`S_t`$ and $`a = \exp(-13 \cdot 0.35^2 / 2)`$:

```math
w_{\text{slow}}^{\text{rec}}(t) = \operatorname{clip}\!\left(\frac{0.4 + 0.9 a + 0.245 a S_t}{1 + 2a},\; 0.10,\; 0.80\right) \tag{1}
```

### 3.2 50% Positive Drift Shrinkage

For each sleeve $`s \in \{\text{fast}, \text{slow}\}`$ and trailing week $`\tau \in \{0, \dots, 51\}`$:

```math
\tilde{r}_{s,\tau}^{\text{net}} = \max\!\left(-0.95,\; r_{s,\tau}^{\text{net}} - 0.50\,\max\!\left(0,\; \bar{r}_{s,52\text{w}}^{\text{net}}\right)\right) \tag{2}
```

### 3.3 Minimax Worst-Quarter Log-Growth Objective

Partition the 52 trailing weeks into 4 non-overlapping 13-week quarters $`b \in \{0, 1, 2, 3\}`$. For candidate allocation $`w = (w_{\text{fast}}, w_{\text{slow}}, w_{\text{cash}}) \in \Delta_3`$ and current allocation $`u`$:

```math
\mathcal{J}(w) = \min_{b \in \{0, 1, 2, 3\}} \left(\frac{1}{13}\sum_{\tau = 13b}^{13b + 12} \ln\!\left(1 + w_{\text{fast}} \tilde{r}_{\text{fast},\tau}^{\text{net}} + w_{\text{slow}} \tilde{r}_{\text{slow},\tau}^{\text{net}}\right)\right) - \operatorname{cost}(w, u) \tag{3}
```

```math
w^\star = \arg\max_{w \in \Delta_3^{\text{grid}}} \mathcal{J}(w) \tag{4}
```

### 3.4 Structural Cash-Lock Pathology

Notice why $`\max_w \min_b`$ collapses to `100%` cash in crypto: **cash ($`w_{\text{fast}} = w_{\text{slow}} = 0`$) guarantees $`\mathcal{J}(\text{cash}) = 0`$ across every quarter $`b`$.** Whenever *any single one* of the trailing 4 quarters had a negative return for both sleeves (especially after subtracting 50% of positive mean drift), **every risky allocation satisfies $`\min_b g_b(w) \lt 0 = \mathcal{J}(\text{cash})`$**, mathematically forcing $`w^\star = (0, 0, 1)`$ (`100%` cash).

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`r_{s,\tau}^{\text{net}}`$ | Cost-embedded weekly net return of sleeve $`s \in \{\text{fast}, \text{slow}\}`$ |
| $`\tilde{r}_{s,\tau}^{\text{net}}`$ | Drift-shrunk weekly sleeve return (50% haircut on positive 52w mean) |
| $`b \in \{0, 1, 2, 3\}`$ | Index of the four 13-week quarterly blocks inside the trailing 52-week window |
| $`\operatorname{cost}(w, u)`$ | Linear one-way turnover cost amortized over the planning horizon |
| $`\Delta_3`$ | 3-simplex of non-negative weights summing to 1 over `(fast, slow, cash)` |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — 9,965.18 (CER_5 = -0.06%), cash-locked on 2,190/2,191 decisions by negative trailing quarters; lost -89,573.12 vs 50/50 (99,538.30) and -10,712.14 vs P150+Cash; p_IUT = 0.9227, p_Holm = 1.0
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Garlappi, L., Uppal, R., & Wang, T. (2007).** *Portfolio Selection with Parameter and Model Uncertainty: A Multi-Prior Approach.* Review of Financial Studies, 20(1), 41–81 (`R668-0232`).
2. **Busseti, E., Ryu, E. K., & Boyd, S. (2016).** *Risk-Constrained Kelly Gambling.* Journal of Investing, 25(3), 118–134 (`R668-0207`).
3. **Palczewski, J., & Stettner, Ł. (2008).** *Growth-Optimal Portfolios under Transaction Costs.* Stochastic Processes and their Applications, 120(11), 2195–2219 (`R668-0231`).
4. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* International Journal of Theoretical and Applied Finance, 8(1), 13–58 (`R668-0203`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026deimos,
  author      = {{Black Candle Research}},
  title       = {Deimos: Round 4 Family F — Minimax Worst-Block Log-Growth Allocator},
  institution = {Black Candle Research},
  number      = {BCR-WP-109},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round4-f-minimax-log-growth-allocator/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-108 Tithonus](./round4-e-right-tail-exit-extension.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-110 Theseus →](./round4-pilot-14-weekly-intraday-rules.md)
