[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Eurydice.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round4-c-failed-breakout-reclaim/)

# BCR-WP-106 · Eurydice

**Round 4 Family C — Failed-Breakout Reclaim Recovery**

*Eurydice — The Six-Bar Failed-Breakdown Reclaimer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-106` |
| **Designation** | **Eurydice** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour UTC bars (4h spot candles) with 1-minute stop execution |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen parameter transfer), spot long-only |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Eurydice.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round4-c-failed-breakout-reclaim/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Native `p150_rv60_canonical` spends roughly `76.5%` of all hours in cash (`~23.5%` BTC time-in-market), sitting idle during V-shaped shakeouts and stop-hunts below multi-week support levels. Prior range-reversion modules (`btc-range-reversion_v2`) bought inside lower zones without requiring an actual structural breakdown and recapture, while Round 2 Family D fired on 5m jump metrics.

Family C tested a classic **liquidity-sweep / failed-breakdown reclaim** mechanism restricted strictly to hours when Native P150 is flat:

> *When price closes below a frozen pre-breach 20-day (`120 × 4h` bar) channel low $`L_0`$ and subsequently reclaims $`L_0 + 0.5\,\text{ATR}_{0}`$ within 6 completed 4-hour bars (24 hours) while Native P150 is flat, does running this reclaim sleeve alongside Native P150 inside one `standardized notional` wallet (`C_P1_COMBINED_BOOK`) generate positive orthogonal alpha without cannibalizing parent breakout profits?*

## 2. Algorithm Specification

- **Pre-Breach Frozen Geometry (strictly excluding event candle $`i`$):**
- Requires `120` contiguous completed 4-hour bars (`20 days`) immediately prior to breach candle $`i_0`$.
- Frozen anchors computed strictly on $`\{i_0 - 120, \dots, i_0 - 1\}`$:
- Channel low $`L_0 = \min \text{Low}`$, channel high $`H_0 = \max \text{High}`$, midpoint $`M_0 = \tfrac{1}{2}(H_0 + L_0)`$, and pre-breach `ATR14` $`\text{ATR}_0`$.
- **Trigger & Reclaim Entry Rule:**
- **Breakdown event at bar $`i_0`$:** $`C_{i_0} \lt L_0`$. Freeze $`(L_0, H_0, M_0, \text{ATR}_0)`$.
- **Reclaim confirmation within $`t \in \{i_0 + 1, \dots, i_0 + 6\}`$ (24h window):** $`C_t \gt L_0 + 0.5\,\text{ATR}_0`$.
- **Flat-parent exclusivity gate:** Reclaim entry is allowed **only** while Native P150 is completely flat (`qty_p150 == 0`).
- **Risk Management & Exit Rules (Frozen across BTC and ETH):**
- Continuous 1-minute protective stop at $`2.0\,\text{ATR}_0`$ below entry fill.
- Midpoint / target exit or `30`-bar (5-day) maximum holding timeout.
- `HOLD_RECLAIM_RESIDUAL_CASH` accounting when P150 triggers a new breakout while a reclaim trade is still open (tracking exact displaced-parent opportunity cost).
- **Comparators & Controls:**
- Native P150 (`standardized notional` BTC / `standardized notional` ETH).
- `C_STANDALONE_RECLAIM`: Reclaim sleeve run in isolation from `standardized notional` cash.
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`), `standardized notional` start, strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Frozen Pre-Breach Channel Anchors

At breach candidate bar $`i_0`$ (with 120 contiguous prior 4h bars):

```math
L_0 = \min_{k \in \{i_0 - 120,\dots, i_0 - 1\}} \text{Low}_k, \qquad H_0 = \max_{k \in \{i_0 - 120,\dots, i_0 - 1\}} \text{High}_k, \qquad M_0 = \frac{H_0 + L_0}{2}, \qquad \text{ATR}_0 = \text{ATR}_{14}(i_0 - 1) \tag{1}
```

### 3.2 Breakdown & 6-Bar Reclaim Trigger

```math
\text{Breach}(i_0) \iff C_{i_0} < L_0 \tag{2}
```

```math
\text{ReclaimEntry}(t) \iff \exists\, i_0 \in \{t - 6, \dots, t - 1\} \text{ with } \text{Breach}(i_0) \;\land\; C_t > L_0 + 0.5\,\text{ATR}_0 \;\land\; \text{P150\_Flat}(t) \tag{3}
```

### 3.3 Exact Combined-Book Opportunity-Cost Decomposition

Comparing the shared-cash combined book $`W(\text{C\_P1})`$ against unmodified Native P150 $`W(\text{P150})`$:

```math
W(\text{C\_P1}) - W(\text{P150}) = \underbrace{\Delta W_{\text{reclaim}}}_{\text{direct reclaim sleeve P\&L}} + \underbrace{\Delta W_{\text{displaced}}}_{\text{parent profit lost while cash tied up}} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`L_0, H_0, M_0`$ | Frozen 120-bar (20-day) pre-breach low, high, and midpoint |
| $`\text{ATR}_0`$ | Pre-breach 14-bar Wilder ATR frozen at $`i_0 - 1`$ |
| $`i_0, t`$ | Breakdown bar index and reclaim confirmation bar index ($`1 \le t - i_0 \le 6`$) |
| $`\Delta W_{\text{reclaim}}, \Delta W_{\text{displaced}}`$ | Direct reclaim P&L and displaced Native P150 profit inside the shared wallet |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — 86,499.24 (CER_5 = +14.45%, 1m DD 43.48%), losing -2,037.49 vs Native P150; p_IUT = 0.6812, p_Holm = 1.0; standalone reclaim lost money on both BTC (9,769.87) and ETH (8,810.29)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Scaillet, O., Treccani, A., & Trevisan, C. (2018).** *High-Frequency Jump Analysis of the Bitcoin Market.* Journal of Financial Econometrics, 18(2), 209–232 (`R668-0071`).
2. **Badshah, I., Frijns, B., Knif, J., & Tourani-Rad, A. (2016).** *Asymmetries of the Intraday Return-Volatility Relation.* International Review of Financial Analysis, 48, 182–192.
3. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026eurydice,
  author      = {{Black Candle Research}},
  title       = {Eurydice: Round 4 Family C — Failed-Breakout Reclaim Recovery},
  institution = {Black Candle Research},
  number      = {BCR-WP-106},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round4-c-failed-breakout-reclaim/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-105 Pygmalion](./round4-b-causal-l1-trend-filtering.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-107 Phlegethon →](./round4-d-cross-asset-downside-spillover.md)
