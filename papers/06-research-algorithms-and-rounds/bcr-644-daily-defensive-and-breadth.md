[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Talos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bcr-644-daily-defensive-and-breadth/)

# BCR-WP-087 · Talos

**BCR #644 Daily Defensive Exits (drawdown_pressure, P_lot, Timing Contract v2.3) & BTC Hourly Breadth Early Warning**

*Talos — The Defensive Perimeter and Breadth Patrol*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-087` |
| **Designation** | **Talos** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily Defensive / P_lot: UTC 1d (00:00Z close → 04:00Z release) with 1m standing stops; Breadth Early Warning: UTC 1h vs 4h grid reconstructed from 1m positive-volume marks (≤ 900 s fresh) overlaid on 4h RV60 P150 |
| **Universe** | Kraken spot BTC/USD; Breadth panel adds 7 Kraken peers (ETH, LTC, XRP, ADA, LINK, DOT, SOL, 30-day UTC midnight eligibility) |
| **Formal Equations** | 6 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Talos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bcr-644-daily-defensive-and-breadth/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This folder unifies four tightly coupled `#644` defensive-exit and execution-integrity investigations:

1. **Daily Defensive Cash-Switching (`drawdown_pressure` vs `SMA100`):** Tests whether a 10-day downside semivariance share ($`P_t`$) paired with 60-day drawdown ($`D_t`$) improves daily BTC defensive trims (`50%` cap) or full exits (`0%` cash) over simpler `SMA100` (`±2%` hysteresis) and `buy_once_btc`.
2. **Per-Lot Fresh Stop (`P_lot`) & Buyback Stop Mechanics (`C2c` vs `C3` vs `P_lot`):** When `SMA100` buys back after a trim, `C2c` leaves the shared stop frozen on old basis, whereas `C3` ratchets the shared stop on the entire position (triggering collateral stop-outs of old low-basis BTC in `13/13` snapshots). `P_lot` isolates each newly added lot under its own fresh R39 stop (`max(entry - 2·ATR14, 0.90·entry)`) with exact Hamilton largest-remainder pro-rata satoshi trim allocation.
3. **Unified Timing Contract v2.3 (`bc.644.timing-contract.v2.3`):** Reconciles all causal execution, missing-release-minute (`04:01Z`), explicit `hourly_only` flag validation, strict predecessor close-time guard (`pred.close_ts <= cand_ts` before reading `volume`/OHLC), in-memory daily bar validity (`volume == 0` valid vs `volume < 0` invalid), split feed-clock vs pending-order counters, and `32/32` masked-vs-removed full-ledger invariance.
4. **BTC Hourly Cross-Coin Breadth Early Warning (`hourly_D`):** Tests whether checking hourly (`1h` vs `4h`) and watching peer altcoin breadth (`frac_falling`) inside an embargoed L2 logistic model predicting $`\ge 2\%`$ 4-hour BTC drops can exit open `RV60` P150 positions before their `2 × ATR14` stops trigger.

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Daily Defensive Detectors (`bc.daily-exits.features.v1`)

Evaluated at `00:00Z` completed UTC daily close $`C_t`$ (released at `04:00Z`):

- **`simple_trend` (`SMA100`):** Enter `DEFENSIVE` when $`C_t \lt 0.98 \cdot \text{SMA100}_t`$; leave when $`C_t \gt 1.02 \cdot \text{SMA100}_t`$.
- **`drawdown_alone`:** Enter when $`D_t \ge 0.10`$; leave when $`D_t \le 0.05`$.
- **`drawdown_pressure`:** Enter when $`D_t \ge 0.10 \land P_t \ge 0.70`$ for **2 consecutive days**; leave when $`P_t \lt 0.50 \land C_t \gt C_{t-1}`$ for **2 consecutive days** (sensitivities: `p65`, `p75`, `ablation_no_pressure_entry`, `ablation_simple_dd_recovery`).
- **Fail-Closed `UNKNOWN` Rule:** Any missing/gapped bar, invalid OHLC, `volume < 0`, or zero denominator ($`\sum r_i^2 = 0`$) sets `raw_state = "UNKNOWN"`, resets confirmation streaks, preserves active defensive caps, forbids exposure increases, and keeps standing stops operational.

### 2.2 Per-Lot Fresh Stop (`P_lot`) & Timing Contract v2.3 Invariants

- **Stop Assignment:** Every buy fill $`k`$ at adverse price $`p_k`$ creates an independent lot with quantity $`n_k`$ satoshis and frozen standing stop $`s_k = \max(p_k - 2 \cdot \text{ATR14}_t,\, 0.90\, p_k)`$ using native 14-day arithmetic mean True Range over 15 contiguous completed daily bars.
- **Trim Apportionment (Hamilton Largest-Remainder):** Any partial trim of $`Q`$ total satoshis across open lots $`\{n_k\}`$ allocates integer satoshis $`a_k`$ conserving $`\sum a_k = Q`$ to zero satoshi residual.
- **Timing Contract v2.3 Core Rules (5 Requirements):**
- Abolish implicit `None`-tape hourly fallback; raise `ValueError` on contradictory feed-mode flags or `"auto"`.
- Enforce `pred.open_ts < pred.close_ts <= cand_ts` **before** reading `pred.volume` or OHLC across all 4 slot callers.
- Enforce `is_valid_completed_daily` (`volume == 0` valid; `volume < 0` or malformed OHLC invalid $`\implies`$ `UNKNOWN` for 100 days) at both CSV admission and in-memory detectors.
- Split read-only feed/clock telemetry (`clock_checks`, `clock_missing_release_minute_slots`, `clock_unresolvable_slots`) from active pending-order counters (`pending_order_delayed_slots`, `stale_signal_expired`).
- Enforce 4-way (`engine/ref × masked/removed`) zero-drift parity across all `32/32` masked outage cases.

### 2.3 BTC Hourly Cross-Coin Breadth Early Warning (`hourly_D`)

- **Nested L2 Logistic Feature Sets (`A ⊂ B ⊂ C ⊂ D`):**
- `A` (BTC-only, 4): `r_btc_1h`, `r_btc_4h`, `r_btc_24h`, `rv_btc_24h`.
- `B` (`+ETH`, 5): `A` + `r_eth_4h`.
- `C` (`+peer summary`, 8): `B` + `med_peer_4h`, `neg_med_peer_flag`, `n_peers`.
- `D` (Primary Breadth, 9): `C` + `frac_falling` (fraction of eligible fresh peers with negative 4h log return); placebo `D_lag24h` lags `frac_falling` by 24h.
- **Freshness & Eligibility:** Peers enter strictly at the UTC midnight $`\ge 30\text{d}`$ after their first valid positive-volume 1m close; boundary marks must be $`\le 900\text{ s}`$ old; require $`\ge 3`$ eligible fresh peers.
- **Annual Purged Calibration:** Trained annually with 30-day embargo (`MIN_TRAIN_ROWS = 500`, $`\ge 25`$ pos/neg); alert threshold $`\tau_y`$ set to the exact higher 99th rational empirical quantile (`ceil(99n/100) - 1`) over trailing 180d pre-embargo scores ($`\sim 1\%`$ target alert rate). Alert triggers early exit of an open `RV60` P150 position.

## 3. Mathematical Formulation

### 3.1 Daily Drawdown, Downside Pressure $`P_t`$, Per-Lot Stop & Hamilton Apportionment

On completed UTC daily closes $`C_t`$ with contiguous log returns $`r_i = \ln(C_i / C_{i-1})`$:

```math
D_t = 1 - \frac{C_t}{\max_{0 \le j \le 59} C_{t-j}}, \qquad P_t = \frac{\sum_{i=t-9}^{t} \min(r_i,\, 0)^2}{\sum_{i=t-9}^{t} r_i^2} \in [0, 1], \qquad \text{SMA100}_t = \frac{1}{100}\sum_{j=0}^{99} C_{t-j}. \tag{1}
```

For lot $`k`$ bought at adverse tick-rounded price $`p_k`$ with 14-day arithmetic True Range $`\text{ATR14}_t = \frac{1}{14}\sum_{j=0}^{13} \text{TR}_{t-j}`$:

```math
s_k = \max\!\big(p_k - 2\,\text{ATR14}_t,\; 0.90\, p_k\big). \tag{2}
```

For a pro-rata partial trim of $`Q`$ satoshis across open lots with balances $`n_k`$ ($`N = \sum_k n_k`$):

```math
q_k = \left\lfloor \frac{Q\, n_k}{N} \right\rfloor, \qquad \text{rem}_k = (Q\, n_k) \bmod N, \qquad a_k = q_k + \mathbf{1}\!\left[k \text{ among top } \Big(Q - \sum_j q_j\Big) \text{ by } (-\text{rem}_k,\, k)\right]. \tag{3}
```

### 3.2 Hourly Breadth Target, Features & Exact Rational 99th Quantile

On contiguous hourly UTC timestamps $`t`$ with fresh positive-volume 1m boundary marks $`P_a(t)`$ ($`\text{age} \le 900\text{ s}`$) and eligible peer set $`\mathcal{E}(t)`$ ($`\vert \mathcal{E}(t)\vert \ge 3`$):

```math
y(t) = \mathbf{1}\!\left[\min_{k \in \{1,2,3,4\}} P_{\text{BTC}}(t + 3600k) \le 0.98\, P_{\text{BTC}}(t)\right], \tag{4}
```

```math
r_a^{(h)}(t) = \ln\!\frac{P_a(t)}{P_a(t - 3600h)}, \qquad \text{RV}_{24\text{h}}(t) = \sqrt{\sum_{k=0}^{23} \left(r_{\text{BTC}}^{(1)}(t - 3600k)\right)^2}, \tag{5}
```

```math
\text{frac\_falling}(t) = \frac{1}{|\mathcal{E}(t)|}\sum_{a \in \mathcal{E}(t)} \mathbf{1}\!\left[r_a^{(4)}(t) < 0\right], \qquad \tau_y = s_{\left(\left\lceil \frac{99\,n_{\text{cal}}}{100} \right\rceil\right)}, \qquad \text{alert}(t) = \mathbf{1}\!\left[\hat{p}_D(t) > \tau_y\right]. \tag{6}
```

## 4. Symbol Glossary

| Symbol |
| --- |
| $`D_t, P_t`$ |
| $`s_k, \text{ATR14}_t`$ |
| $`Q, n_k, a_k`$ |
| $`y(t)`$ |
| $`\mathcal{E}(t), \text{frac\_falling}(t)`$ |
| $`\tau_y`$ |

## 5. Governance & Research Firewall

- **Status:** ALL CLOSED / REJECTED (Tier D) — drawdown_pressure (Tier D), P_lot (POST_HOC_DIAGNOSTIC_REJECTED / Tier D), SMA100 (Tier C 6y / D 2y, permanently closed on Holm p=1.0 & 2022 concentration), hourly_D. bc.644.timing-contract.v2.3 RETAINED as engineering verification standard.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.*
2. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.*
3. **Gneiting, T., Balabdaoui, F., & Raftery, A. E. (2007).** *Probabilistic Forecasts, Calibration and Sharpness.*
4. **Dimitriadis, T., Gneiting, T., & Jordan, A. I. (2020).** *Evaluating Probabilistic Classifiers: Reliability Diagrams and Score Decompositions.*
5. **Romano, J. P., & Wolf, M. (2005)** & **Politis, D. N., & White, H. (2004).** Multiple testing & dependent block bootstrap. —
6. **Balinski, M. L., & Young, H. P. (2001).** *Fair Representation: Meeting the Ideal of One Man, One Vote* (2nd ed.). Brookings Institution Press (Hamilton largest-remainder apportionment).
7. **Hyndman, R. J., & Fan, Y. (1996).** *Sample Quantiles in Statistical Packages.* *The American Statistician*, 50(4), 361–365. DOI `10.1080/00031305.1996.10473566`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026talos,
  author      = {{Black Candle Research}},
  title       = {Talos: BCR #644 Daily Defensive Exits (drawdown_pressure, P_lot, Timing Contract v2.3) \& BTC Hourly Breadth Early Warning},
  institution = {Black Candle Research},
  number      = {BCR-WP-087},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bcr-644-daily-defensive-and-breadth/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-086 Briareus](./bc-63-campaign-277-studies.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-088 Kairos →](./bcr-644-e115-shock-timing.md)
