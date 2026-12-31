[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Ariadne.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/eth-mama-pullback-v2/)

# BCR-WP-030 · Ariadne

**ETH MAMA Pullback V2**

*Ariadne — The Adaptive-Thread Pullback Guide*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-030` |
| **Designation** | **Ariadne** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 0s release delay, 60s stop resolution, minimum_bars = 15) |
| **Universe** | ETH/USD spot (paper-only) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Ariadne.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/eth-mama-pullback-v2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

ETH MAMA Pullback V2 is a 4-hour ETH/USD adaptive trend-pullback strategy built on John Ehlers' MESA Adaptive Moving Average (`MAMA` / `FAMA`, `fast_limit = 0.5`, `slow_limit = 0.05`). V1 (`:354–361`) contained two severe bugs: (1) `if not (uptrend[i] and uptrend[i-1]): continue` suppressed `leave[i]` whenever a sharp selloff flipped `MAMA <= FAMA` on the same bar; and (2) 1-bar `close < MAMA` exits churned `275–281` round-trips (`+2.21%` gross -> `-98.86%` net, `standardized notional` fees) and left `< 0.001 ETH` sub-lot dust. V2 adds fee-aware impulse clearance, `ER36 >= 0.25` chop filtering, uptrend-ungated breakdown exits, a wide `5.0%` catastrophe stop (`native_stop5`), and `M100` `0.001 ETH` dust sweeps.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` fresh pullback at or below `MAMA`), enter long ETH/USD when `C` crosses back above `MAMA` with impulse clearance $`C_t - M_t \gt \max(0.25\,\text{ATR}_{14,4\text{h}},\; 1.25\,\kappa_{\text{rt}}\,C_t)`$, trend separation $`M_t - F_t \gt 0.25\,\text{ATR}_{14,4\text{h}}`$, and Kaufman efficiency $`\text{ER}_{36,t} \ge 0.25`$. Daily EMA200 filter is explicitly forbidden (`forbid_daily_ema200_lag = True`).
- **Ordinary Exit Rule (`unsuppressed_mama_at_or_below_fama_or_close_below_fama_or_2bar_falling_below_mama`):** 100% ordinary exit (`unsuppressed_mama_at_or_below_fama_or_close_below_fama_or_2bar_falling_below_mama`, **never gated by uptrend**): exit whenever $`M_t \le F_t`$ OR $`C_t \lt F_t`$ OR 2 consecutive falling closes print below `MAMA` ($`C_{t-1} \lt M_{t-1} \land C_t \lt M_t \land C_t \lt C_{t-1}`$). Full `M100` `0.001 ETH` dust sweep.
- **Protective Stop (`fixed_5pct_catastrophe_stop_1m_and_bid`):** Immutable per-lot fixed catastrophe stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(0.95\,P_{\text{fill},j})`$ (`5.0%`, `stop_mode = fixed_pct`, `native_stop5`) monitored on `1m` lows and fresh live bid. `policy_trail2` and 1-bar `close < MAMA` while `MAMA > FAMA` are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_fresh_pullback_at_or_below_mama_while_flat` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `v1_uptrend_gated_crash_hiding_exit`, `1bar_hair_trigger_close_below_mama`, `daily_ema200_lag_on_mama`, `2atr_4h_trail`

## 3. Mathematical Formulation

Using Ehlers' Hilbert Transform phase estimator (`fast_limit = 0.5`, `slow_limit = 0.05`) on `4h` ETH/USD median prices $`P_t = (H_t + L_t)/2`$:

```math
\alpha_t = \operatorname{clip}\!\left(\frac{0.5}{\max(\Delta\Phi_t, 1)},\; 0.05,\; 0.50\right) \tag{1}
```

```math
M_t = \alpha_t P_t + (1 - \alpha_t) M_{t-1}, \qquad F_t = 0.5\alpha_t M_t + (1 - 0.5\alpha_t) F_{t-1} \tag{2}
```

**Fee-Aware Pullback Recovery Entry:**

```math
\text{Enter}_t = \mathbf{1}\Bigl\{\text{flat}_t \land \text{reset}_t \land (C_{t-1} \le M_{t-1}) \land \bigl(C_t - M_t > \max(0.25\,\text{ATR}_{14,4\text{h}}, 1.25\kappa_{\text{rt}} C_t)\bigr) \land (M_t - F_t > 0.25\,\text{ATR}_{14,4\text{h}}) \land (\text{ER}_{36,t} \ge 0.25)\Bigr\} \tag{3}
```

**Uptrend-Ungated Ordinary Exit & Fixed 5% Stop:**

```math
\text{Exit}_t = \mathbf{1}\Bigl\{\text{held}_t \land \bigl(M_t \le F_t \;\lor\; C_t < F_t \;\lor\; (C_{t-1} < M_{t-1} \land C_t < M_t \land C_t < C_{t-1})\bigr)\Bigr\} \tag{4}
```

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(0.95\,P_{\text{fill},j}\bigr) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`M_t, F_t`$ | Causal Ehlers MESA Adaptive Moving Average (`MAMA`) and Following Adaptive Moving Average (`FAMA`) |
| $`\Delta\Phi_t, \alpha_t`$ | Hilbert Transform instantaneous phase rate of change and adaptive smoothing factor in `[0.05, 0.50]` |
| $`\text{ER}_{36,t}`$ | 36-bar Kaufman Efficiency Ratio (`>= 0.25` required) |
| $`P_{\text{stop},j}`$ | Immutable `5.0%` fixed catastrophe stop (`native_stop5`) |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Lo, Mamaysky & Wang (2000) — *Foundations of Technical Analysis*
2. **In-Repo PDF:** Technical Trading Rules in Cryptocurrency Markets (`b04`)
3. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§D.6)
4. **In-Repo Bot Doc:** Recipe Study #644
5. **External Citation:** Ehlers, J. F. (2001). *Rocket Science for Traders: Digital Signal Processing Applications*. Wiley (MAMA / FAMA Hilbert Transform phase-adaptive moving average).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026ariadne,
  author      = {{Black Candle Research}},
  title       = {Ariadne: ETH MAMA Pullback V2},
  institution = {Black Candle Research},
  number      = {BCR-WP-030},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/eth-mama-pullback-v2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-029 Poseidon](./donat-vpt200-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-031 Echo →](./eth-range-reversion-v2.md)
