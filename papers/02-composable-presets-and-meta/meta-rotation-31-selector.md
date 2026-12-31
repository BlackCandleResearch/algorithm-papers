[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Athena.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/meta-rotation-31-selector/)

# BCR-WP-014 · Athena

**meta-rotation-1 — Isolated 31-Strategy BTC/USD Paper Rotation Selector**

*Athena — The Strategic Selector of Thirty-One Sleeves*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-014` |
| **Designation** | **Athena** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | 5 s worker poll observing 31 sources across native clocks (5m, 15m, 1h, 4h, 1d); common 4h regime ensemble |
| **Universe** | Single-asset Kraken BTC/USD spot |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Athena.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/meta-rotation-31-selector/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`meta-rotation-1` is an opt-in, strictly isolated single-position BTC/USD paper rotation selector layered atop `SingleWalletMetaBot`. Rather than allocating across multiple simultaneous sleeves like V1, it **shadows every confirmed eligible entry across all 18 baseline (or 31 expanded) strategy feeds**, scores each rule purely from its prior closed shadow opportunities using an **age-decayed, cross-regime-discounted, uncertainty-penalized after-cost score**, and funds at most **one** winning strategy per opportunity window—never rotating out of a held position until its own source exit or independent protective stop triggers.

Because the 20 December 2026 historical replay lost money against cash and the 7-source V1 wallet, rotation remains **off by default** (`BC_META_ROTATION=1`, `BC_META_ROTATION_EXPANDED=1`, `BC_META_ROTATION_OBSERVE_ONLY` defaults to observe-only) in a separate SQLite store (`state/meta-rotation/meta-rotation.sqlite3`).

## 2. Algorithm Specification

### 31-Source Roster (`EXPANDED` = 18 Baseline + 13 Expanded)

- **14 Primary sources:** 6 V1-map sleeves (`breakout-55-20_v2`, `bc_p150_rv60_4h`, `bc_lb015_eight_ma_4h`, `bc_lb150_svapo_4h`, `obv_v2`, `sma100_v2`) + `tan_v2` (5m), `hudson_v2` (15m), `breakout-55-20-daily_v2` (4h), `breakout-20-10-daily_v2` (4h), `ar_v2` (1d), `fixed-allocation_v2` (1d), `net-pnl_v2` (1d), `long-term-cycle-profit_v2` (1d).
- **4 Venue sources:** `btc-range-reversion_v2`, `donat-vpt200_v2`, `corbet-fma-10-50-band1-hold20_v2`, `lazybear-sqzmom-3-2_v2`.
- **6 Native Intraday Rules :** `rot-bollinger` (1h), `rot-rsi` (15m), `rot-vwap` (15m), `rot-keltner` (1h), `rot-support` (1h), `rot-squeeze` (1h).
- **7 Satellite sources :** `dsrvt_v2`, `dsrvt_v3` (trial-only 10% floor), and 5 `Black Candle668-*` portfolios (`rv60`, `flow`, `positioning`, `carry`, `intelligence`).
- **Role split:** `24` trend/breakout sources (admitted in `BULL`), `7` range/recovery sources (admitted in `RANGE`); `BEAR`, `CRASH`, `UNKNOWN`, or stale regimes block all 31 from new entries while keeping stops/exits active.

### Step-by-Step Rules (`observe` → `ranking_score` → `size_limit` → `select`)

1. **Shadow Observation (`observe`):** Records unit-notional quote-to-quote episodes for every confirmed source opening (even while wallet holds another trade). Keeps trailing `64` closes per rule within `3 years`. Never imports historical seeds.
2. **After-Cost Uncertainty-Penalized Ranking (`score` / `ranking_score`):** Requires $`\ge 3`$ prior closed opportunities strictly before `now`. Caps positive log returns at `+2,000 log bps` while retaining full losses; halves weights of cross-regime observations; decays weights with 1-year half-life; shrinks toward zero with 4 neutral pseudo-observations; subtracts modeled two-sided log switching cost (`fee + 4 bp` impact each way).
3. **Selection & Hold-Until-Exit (`select`):** If wallet already holds a position or pending entry, emit reductions/exits only (higher score elsewhere **never** forces a switch). Otherwise select the highest positive-scoring eligible rule once per source bar window (tie-break by `sleeve_id`) and pass to `SingleWalletMetaBot` Gates 1–6.
4. **Risk-Tapered Position Sizing (`size_limit`):** Caps entry weight at the minimum of: source target, loss-budget bisection (`1%` equity tapering linearly to `0%` at `10%` drawdown), `15%` annual vol target (trailing 21–30 completed daily closes), `40%` BTC cap, and `10%` of top-of-book liquidity.
5. **Optional Multi-Timeframe Monitor :** Independent 57-bar `SMA20/SMA55` vs `0.5×ATR14` classifier across `1h`, `4h`, and `1d` charts (`off`, `shadow` [template default], or experimental `confirm` veto), plus diagnostic 12-bar efficiency `transition_warning` (cannot place orders).

## 3. Mathematical Formulation

**Shadow Opportunity Return & Decay Weights:** For prior closed episodes $`\{(t_i, g_i, \rho_i)\}`$ with $`0 \lt t_{\text{now}} - t_i \le 3\text{ yr}`$ and $`\rho_i = 10^4 \ln(P_{\text{exit},i}/P_{\text{entry},i})`$:

```math
\tilde{\rho}_i = \min(2000,\; \rho_i), \qquad w_i = \begin{cases} 1, & g_i = g_{\text{now}} \\ 0.5, & g_i \ne g_{\text{now}} \end{cases} \cdot 2^{-(t_{\text{now}} - t_i) / (365\text{ d})} \tag{1}
```

```math
W = \sum_i w_i, \qquad m = \frac{\sum_i w_i \tilde{\rho}_i}{W}, \qquad v = \frac{\sum_i w_i (\tilde{\rho}_i - m)^2}{W} \tag{2}
```

**Conservative After-Cost Ranking Score (Heuristic, Not a Significance Test):**

```math
P_{\text{eff}} = \begin{cases} W, & \text{default} \\ W^2 / \sum_i w_i^2, & \text{Kish } N_{\text{eff}} \text{ flag} \end{cases}, \qquad S_{\text{net}} = \left(m - \sqrt{\frac{v}{P_{\text{eff}}}}\right)\frac{W}{W + 4} - 10^4\,\kappa_{\text{rt}}(f, 4\text{ bps}) \tag{3}
```

*(Optional `regime_rank`: blends same-regime score $`S_{\text{local}}`$ with $`S_{\text{net}}`$ via $`S_{\text{net}} + (S_{\text{local}} - S_{\text{net}})\frac{W_{\text{local}}}{W_{\text{local}} + 4}`$ when $`\ge 3`$ matching-regime closes exist.)*

**Drawdown-Tapered Single-Position Size Cap (`size_limit`):**

```math
L_{\text{eff}} = 0.01 \cdot \max\!\left(0,\; 1 + \frac{\text{DD}_t}{0.10}\right) \quad (\text{DD}_t \le 0) \tag{4}
```

```math
w_{\max}^{\text{rot}} = \min\!\left(w_{\text{bisect}}\!\left(1 - \frac{P_{\text{stop}}}{P_t},\; f,\; L_{\text{eff}}\right),\;\; \frac{0.15}{\max(\hat{\sigma}_{30d}, 0.01)},\;\; \frac{\text{Liq}_{\text{USD}}}{E_t},\;\; 0.40\right) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\tilde{\rho}_i, w_i`$ | Upside-capped shadow return (log bps) and decayed weight |
| $`W, m, v`$ | Total weight mass, weighted mean, weighted variance |
| $`S_{\text{net}}`$ | After-cost heuristic ranking score (must be $`\gt 0`$ to qualify) |
| $`w_{\max}^{\text{rot}}`$ | Maximum permitted single-position weight |

## 5. Governance & Research Firewall

- **Status:** Kept OFF by Default & Isolated from V1 (2026-12-20 decision: initial comparison lost money vs. cash and 7-source V1; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Mourtada, J., & Maillard, O.-A. (2017). *Efficient Tracking of a Growing Number of Experts*. PMLR 76
2. Altschuler, J., & Talwar, K. (2018). *Online Learning over a Finite Action Set with Limited Switching*. PMLR 75
3. Emamjomeh-Zadeh, E., Wei, C.-Y., Luo, H., & Kempe, D. (2021). *Adversarial Online Learning with Changing Action Sets*. PMLR 132
4. Flaspohler, G. E., et al. (2021). *Online Learning with Optimism and Delay*. PMLR 139
5. Nguyen, Q. M., & Mehta, N. (2024). *Near-Optimal Per-Action Regret Bounds for Sleeping Bandits*. PMLR 238
6. Herbster, M., & Warmuth, M. K. (1998). *Tracking the Best Expert*. Machine Learning
7. White, H. (2000). *A Reality Check for Data Snooping*
8. Hansen, P. R. (2005). *A Test for Superior Predictive Ability*

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026athena,
  author      = {{Black Candle Research}},
  title       = {Athena: meta-rotation-1 — Isolated 31-Strategy BTC/USD Paper Rotation Selector},
  institution = {Black Candle Research},
  number      = {BCR-WP-014},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/meta-rotation-31-selector/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-013 Zeus](./meta-bot-single-wallet-allocator.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-015 Plutus →](./preset-bellman-spot-perp-carry.md)
