[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Aether.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/ema200-context-v1/)

# BCR-WP-054 · Aether

**EMA200 Context-L2 & Archetype-Aware Policy B + BoundedWait C2**

*Aether — The Upper-Canopy Macro Context Filter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-054` |
| **Designation** | **Aether** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d multi-horizon causal EMA stack (EMA12, EMA20, EMA48, EMA50, EMA200, ATR14) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Aether.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/ema200-context-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`EMA200ContextRegime` implements the causal Context-L2 `ContextRecord` and the archetype-aware **`Policy B + StrictBoundedWait C2`** permission state machine. It encodes a critical empirical finding from Black Candle's regime attribution research :

- Gating **range-reversion** and **trend-pullback** strategies on non-bear `EMA200` delivers `+28.2%` to `+49.1%` performance improvement by preventing mean-reversion entries from catching falling knives in structural bear markets.
- Gating **4h directional breakouts** on daily `EMA200` forfeits `-30.0%` due to macro-average lag at cycle bottoms — therefore `DIRECTIONAL_BREAKOUT` is **explicitly exempt** from the `EMA200` bear veto.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `open`, `high`, `low`, `close`, `contiguous_prev`).
- Optional kwargs: `crash_active: TriBool = FALSE`, `high_volatility: TriBool = FALSE`.

### 2.2 State Variables & Config Defaults (`EMA200ContextConfig`)

- Recursive EMAs: `ema_macro_len = 200`, `ema_mid_len = 50`, `ema_fast_len = 12`, `ema_slow_len = 48`, `ema_ext_len = 20`; Wilder `atr_len = 14`; `slope_lag_bars = 5`; `warmup_bars = 50`.
- Cost hurdle: `round_trip_cost_bps = 50.0`, `min_range_net_bps = 15.0`.
- Non-resurrecting `BoundedWait C2` state: `max_wait_bars = 3`, `_wait_active`, `_wait_bars_elapsed`, `_wait_anchor_b_atr`, `_wait_invalidated_latched`.
- On `contiguous_prev = False`: resets all EMAs, ATR, slope buffer, and `_bars_seen`, and latches any active WAIT ticket as invalidated.

### 2.3 Archetype Permission Matrix (`evaluate_permission`)

1. **`is_protective_exit = True`**: Unconditionally returns `ContextPermission.ALLOW` (even during warmup, crash, or gap!).
2. **Warmup or `crash_active in {TRUE, UNKNOWN}`**: Returns `SKIP`.
3. **`DIRECTIONAL_BREAKOUT`**: Exempt from `EMA200` bear gate; returns `SKIP` only if $`M_{\text{net}} \lt 0`$ bps or (`high_vol` and $`b_{\text{ATR}} \gt 2.50`$); else `ALLOW`.
4. **`RANGE_REVERSION` / `TREND_PULLBACK`**: Returns `SKIP` on `macro == BEAR`, `high_vol`, `horizon_disagree`, $`M_{\text{net}} \lt 15`$ bps, or `_wait_invalidated_latched`; arms `WAIT` (up to `max_wait_bars = 3`) if $`b_{\text{ATR}} \gt 1.25`$; else `ALLOW`.
5. **Other archetypes**: `ALLOW`.

### 2.4 Regime Outputs & Protective-Exit Priority

- Emits `CRASH` if `crash_active == TRUE`; `BULL` (or `RANGE` on `horizon_disagree`) when $`d_{200} \gt 0.25`$; `BEAR` (`exposure_cap = 0.50`) when $`d_{200} \lt -0.25`$; `RANGE` otherwise.
- `authorize_protective_exit` statically guarantees unconditional `ContextPermission.ALLOW`.

## 3. Mathematical Formulation

With scale-anchored OHLC $`(o_t, h_t, l_t, c_t) = (O_t, H_t, L_t, C_t)/C_0`$, recursive $`\text{EMA}_L`$ ($`\alpha_L = \frac{2}{L+1}`$), and Wilder $`\text{ATR}_{14,t}`$ ($`\alpha_{\text{ATR}} = \frac{1}{14}`$ on true range $`\text{TR}_t = \max(h_t - l_t, \vert h_t - c_{t-1}\vert , \vert l_t - c_{t-1}\vert )`$):

```math
d_{200,t} = \frac{c_t - \text{EMA}_{200,t}}{\text{ATR}_{14,t}}, \qquad s_{50,t} = \frac{\text{EMA}_{50,t} - \text{EMA}_{50,t-5}}{\text{EMA}_{50,t-5}}, \qquad \tau_{4\text{h},t} = \frac{\text{EMA}_{12,t} - \text{EMA}_{48,t}}{\text{ATR}_{14,t}}, \tag{1}
```

```math
b_{\text{ATR},t} = \frac{c_t - \text{EMA}_{20,t}}{\text{ATR}_{14,t}}, \qquad M_{\text{net},t} = \frac{2.5 \cdot \text{ATR}_{14,t}}{c_t} \times 10{,}000 - c_{\text{rt}} \quad (\text{bps}). \tag{2}
```

Macro and local trend states:

```math
\text{macro}_t = \begin{cases}\text{BULL} & d_{200,t} > 0.25,\\ \text{BEAR} & d_{200,t} < -0.25,\\ \text{RANGE} & |d_{200,t}| \le 0.25,\end{cases} \qquad \tau_{\text{dir},t} = \begin{cases}\text{up} & \tau_{4\text{h},t} > 0.25,\\ \text{down} & \tau_{4\text{h},t} < -0.25,\\ \text{flat} & |\tau_{4\text{h},t}| \le 0.25.\end{cases} \tag{3}
```

Horizon disagreement is $`\text{disagree}_t = (\text{macro}_t = \text{BULL} \land \tau_{\text{dir},t}=\text{down}) \lor (\text{macro}_t = \text{BEAR} \land \tau_{\text{dir},t}=\text{up})`$.

**StrictBoundedWait C2 Invalidation Latch**: Once armed at anchor $`b_{\text{anchor}} = b_{\text{ATR},t_0}`$ ($`\gt 1.25`$), the ticket permanently latches invalidated if any of the following holds:

```math
(b_{\text{ATR},t} - b_{\text{anchor}} > 1.50) \;\lor\; (b_{\text{ATR},t} < -1.75) \;\lor\; (\Delta t_{\text{wait}} > 3) \;\lor\; (\text{crash}_t = \text{TRUE}), \tag{4}
```

and cannot resurrect until price mean-reverts to $`b_{\text{ATR},t} \le 1.00`$. Signal score is $`\tanh(d_{200,t}/3.0)`$ and confidence is $`\max(0.15, \vert \tanh(d_{200,t}/2.5)\vert )`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`d_{200,t}`$ | `d_ema200_atr` | ATR-normalized distance from EMA200 |
| $`s_{50,t}`$ | `s_ema50` | 5-bar relative slope of EMA50 |
| $`\tau_{4\text{h},t}`$ | `tau_4h` | ATR-normalized EMA12–EMA48 medium-horizon spread |
| $`b_{\text{ATR},t}`$ | `b_atr` | Extension above/below EMA20 in ATR units |
| $`M_{\text{net},t}`$ | `m_net_bps` | Net 2.5-ATR payoff room after round-trip fee $`c_{\text{rt}} = 50`$ bps |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Lo, Mamaysky & Wang (2000) — *Foundations of Technical Analysis* (`Journal of Finance`, DOI: `10.1111/0022-1082.00265`)
2. Hudson & Urquhart (2021) — *The Effectiveness of Technical Trading Rules in Cryptocurrency Markets* (`Finance Research Letters`)
3. Quartier-la-Tente (2024) — *Real-Time Trend-Cycle Estimation: Asymmetric Filters to Detect Turning Points*
4. Li & Hoi (2012) — *On-Line Portfolio Selection with Moving Average Reversion (OLMAR)* (`ICML 2012`)
5. Wilder, J. W. (1978). *New Concepts in Technical Trading Systems*. Trend Research (Wilder ATR).
6. Brock, W., Lakonishok, J., & LeBaron, B. (1992). "Simple technical trading rules and the stochastic properties of stock returns." *Journal of Finance*, 47(5), 1731–1764. DOI: `10.1111/j.1540-6261.1992.tb04681.x`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026aether,
  author      = {{Black Candle Research}},
  title       = {Aether: EMA200 Context-L2 \& Archetype-Aware Policy B + BoundedWait C2},
  institution = {Black Candle Research},
  number      = {BCR-WP-054},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/ema200-context-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-053 Pegasus](./ehlers-vhf-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-055 Nike →](./f104-multiscale-er-v1.md)
