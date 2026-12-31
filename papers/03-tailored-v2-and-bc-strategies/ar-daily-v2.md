[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Tiresias.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/ar-daily-v2/)

# BCR-WP-021 · Tiresias

**AR V2**

*Tiresias — The Ten-Day Autoregressive Seer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-021` |
| **Designation** | **Tiresias** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 1d (86400s bar, 14400s release delay, 60s stop resolution, minimum_bars = 15) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Tiresias.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/ar-daily-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

AR V2 is a daily BTC/USD 10-step autoregressive AR(1) dip-reversion strategy using frozen daily paper coefficients (`a = 0.00090813`, `b = -0.08505538`). In V1, because the unconditional 10-day intercept sum is positive (`~+84.35 bps`), ordinary exit (`proj < 0`) required an extreme `>+11.36%` single-day rally, while low-fee venues (`4.5–7 bps`) fell below the intercept and sat `99.9%` permanently long with no horizon expiry. AR V2 enforces a venue-invariant signal floor (`max(H_fee + 20 bps, 100 bps)`), adds a mandatory `10`-day forecast-horizon expiry alongside bounce-completion exit (`proj <= 20 bps`), and attaches a `3.0×ATR14_1d` (`<= 12%`) protective stop.

## 2. Algorithm Specification

- **Entry Rule:** While flat (after `C2c` `off_then_on` reset below the 100 bps hurdle), enter long via `HarTiltM3Sizer` + `MicrostructureExecutionRouter` when the 10-step AR(1) cumulative log-return forecast exceeds the venue-invariant hurdle $`P_t \gt \max(H_{\text{fee}}(\text{venue}) + 0.0020,\; 0.0100)`$.
- **Ordinary Exit Rule (`ar_proj_10d_at_or_below_20bps_or_10day_forecast_horizon_expiry`):** 100% ordinary exit (`ar_proj_10d_at_or_below_20bps_or_10day_forecast_horizon_expiry`) when either (1) bounce completion $`P_t \le 0.0020`$ (`20 bps`) OR (2) `10` completed post-fill daily bars have elapsed (matching the 10-day AR forecast horizon).
- **Protective Stop (`3atr14_1d_or_12pct_catastrophe_floor_1m_and_bid`):** Immutable per-lot protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.0\cdot\text{ATR}_{14,1\text{d}},\; 0.88\,P_{\text{fill},j})\bigr)`$ (`<= 12%` floor, `stop_mode = wide_catastrophe_atr`), checked on `1m` lows and fresh live bid.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_off_then_on_below_100bps_signal_hurdle` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `unbounded_hold_until_11p36pct_1d_jump`, `raw_4p5bps_hl_fee_hurdle_distortion`, `2atr_1d_trailing_ratchet`

## 3. Mathematical Formulation

Let $`r_t = \ln(C_t / C_{t-1})`$ be the completed daily log return (`00:00 UTC` bar, executed at `04:00 UTC` under Timing Contract `v2.3`).

**Frozen 10-Step Iterated AR(1) Log-Return Forecast:**

```math
u_0 = r_t, \qquad u_j = \alpha + \phi\, u_{j-1} = 0.00090813165 - 0.08505537911\, u_{j-1} \quad (j = 1, \dots, 10) \tag{1}
```

```math
P_t = \sum_{j=1}^{10} u_j \approx 0.008435 - 0.078388\, r_t \tag{2}
```

**Venue-Invariant Entry Hurdle & Exit Conditions:**

```math
H_{\text{fee}}(\text{venue}) = \ln(1 + f_{\text{side}}) - \ln(1 - f_{\text{side}}), \qquad H_{\text{entry}} = \max\bigl(H_{\text{fee}}(\text{venue}) + 0.0020,\; 0.0100\bigr) \tag{3}
```

```math
\text{Enter}_t = \mathbf{1}\{\text{flat}_t \land \text{reset}_t \land P_t > H_{\text{entry}}\}, \qquad \text{Exit}_t = \mathbf{1}\{\text{held}_t \land (P_t \le 0.0020 \lor h_t \ge 10)\} \tag{4}
```

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(\max(P_{\text{fill},j} - 3.0\,\text{ATR}_{14,1\text{d}},\; 0.88\,P_{\text{fill},j})\bigr) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`r_t`$ | Completed daily log return $`\ln(C_t / C_{t-1})`$ |
| $`\alpha, \phi`$ | Frozen daily paper AR(1) coefficients (`0.00090813165`, `-0.08505537911`, model SHA-256 `02ee9748...`) |
| $`P_t`$ | 10-day cumulative iterated AR(1) log-return projection |
| $`H_{\text{fee}}`$ | Exact log round-trip fee hurdle for venue per-side rate $`f_{\text{side}}`$ |
| $`h_t`$ | Completed post-fill daily bars held (horizon expiry at `10` days) |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** The Effectiveness of Technical Trading Rules in Cryptocurrency Markets (`b04`)
2. **In-Repo PDF:** A Reality Check on Trading Rule Performance in the Cryptocurrency Market (`b05`)
3. **In-Repo PDF:** Liu, Tsyvinski & Wu (2022) — *Common Risk Factors in Cryptocurrency*
4. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§C.1)
5. **In-Repo Bot Doc:** Target Replay #644
6. **External Citation:** Frozen RU-CN daily research model (, SHA-256 `02ee9748ce24dc877c8829a709be0fd550db1129f798ba5d6a915de84ac0541f`).
7. **External Citation:** Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tiresias,
  author      = {{Black Candle Research}},
  title       = {Tiresias: AR V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-021},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/ar-daily-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-020 Aegis](../02-composable-presets-and-meta/risk-and-runtime-guards.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-022 Hyperion →](./bc-eight-ma-4h.md)
