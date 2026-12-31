[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/preset-p150-har-tilt-asymmetric.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/preset-p150-har-tilt-asymmetric/)

# BCR-WP-019 · Achilles

**Phase 2 Preset · P150 HAR Tilt Asymmetric**

*Achilles — The Armored Breakout Flagship*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-019` |
| **Designation** | **Achilles** |
| **Series** | [02 · Composable Presets, Meta-Wallet & Guards](./README.md) |
| **Decision Clock** | 4h completed UTC candles (14,400 s bar width) + intraday/1s selective protective stop watch |
| **Universe** | Single-asset spot (BTC/USD primary; symbol-rebindable via for_symbol(...) which strips enable_btc_shock_trim on non-BTC) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/preset-p150-har-tilt-asymmetric.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/preset-p150-har-tilt-asymmetric/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`p150_har_tilt_asymmetric` is Black Candle's flagship composable 4-hour directional breakout strategy. It unifies all five verified Phase 1.5A/1.5B mathematical engines inside `Phase2StrategyEngine`:

- **Entry Backbone:** `P150` contiguous Donchian breakout (150h entry / 75l exit) wrapped in `StagedConvexityBuyer` (`mode="staged_m125"`, fee-aware 65%/35% split when effective fee `<= 25 bps`, single-tranche consolidated above).
- **Position Sizing:** `HarTiltM3Sizer` (20% vol target, 2.50% discrete loss-budget bisection, `M3` clustering penalty, Baker–McHale Kelly).
- **Regime Overlay:** `CausalRegimeModulator` (Law V continuous multipliers `size_mult`, `stop_width_mult`, `passive_ttl_mult`).
- **Exit & Protection:** `AsymmetricTrimExitPolicy` (`reset_mode="off_then_on"`, `enable_scale_out_tp=False` to preserve right-tail compounding, `enable_profit_lock_trail=True` split 50% Chandelier + 50% runner, `enable_btc_shock_trim=True` on BTC/XBT only, `M100` dust sweep, `C2c` reset).
- **Execution:** `MicrostructureExecutionRouter` + `CausalHawkesIntensityTracker` (maker-first on entries when `fee_diff >= 1.23 bps`, unconditional `0 ms` market on protective stops).

## 2. Algorithm Specification

### Bar Lifecycle Precedence (`Phase2StrategyEngine.on_completed_bar`)

1. **Intraday Stop Watch (higher priority than bar close):** `check_intraday_protection` monitors live bid / `1m` lows against every open lot's `current_stop_usd` (`0 ms` market exit; cancels pending Tranche 2).
2. **Causal Regime Sync:** Advance `CausalRegimeModulator` on strictly completed bars to obtain `(size_mult, deadband_mult, stop_width_mult, passive_ttl_mult)`.
3. **Completed-Bar Exit Evaluation:** Evaluate `AsymmetricTrimExitPolicy.on_completed_decision_bar` (`ordinary_full_exit` < 75-bar low, stale time-stop, Chandelier 50% trim, BTC shock trim) before any new entry.
4. **C2c & Partial-Stop Cooldown Gate:** Check `exit_policy.can_increase_exposure(...)` (`off_then_on` after full liquidation; `T+1` rising close after partial stop).
5. **Staged Entry & Sizer Scaling:** Compute `HarTiltM3Sizer` weight $w_{\text{sizer}}$, apply Law V `size_mult`, multiply by `StagedConvexityBuyer` tranche fraction ($\alpha \in \{1.0, 0.65, 0.35\}$), quantize to venue `ordermin`/`costmin`, and route through `MicrostructureExecutionRouter`.

### Invariants

- Enforced by `assert_mandatory_exit_policy`: `enable_scale_out_tp` must remain `False` (Composition Rule 2); `enable_btc_shock_trim` automatically flips to `False` on `ETH/USD` or any non-BTC symbol (Composition Rule 3).

## 3. Mathematical Formulation

Combining the component equations from Section `01-core-math-engines`:

$$
w_{\text{target},t} = m_{\text{size}}(t) \cdot w_{\text{HarTiltM3}}(t), \qquad \Delta w_{\text{tranche},t} = \alpha_t \cdot w_{\text{target},t} \tag{1}
$$

where $\alpha_t \in \{1.0,\; 0.65,\; 0.35\}$ is determined by `StagedConvexityBuyer`:

$$
\alpha_t = \begin{cases} 1.0, & f_{\text{eff}} > 25\text{ bps} \;\vee\; \bigl(g_{\min}(t_0) \ge 0.75 + 0.5\frac{\kappa_{\text{rt}}}{\sqrt{36}\,s_{\text{pre}}} \wedge \text{ER}_{36} \ge 0.25 \wedge \text{ER}_{72} \ge 0.18 \wedge A_{36} \ge 0.10\bigr) \\ 0.65, & \text{uncertified breakout at } t_0 \text{ with } f_{\text{eff}} \le 25\text{ bps} \\ 0.35, & \text{F2 shallow reclaim or delayed M125 confirmation on } t \in [t_0+1, t_0+6] \end{cases} \tag{2}
$$

Per-lot initial stop distance is scaled continuously by $m_{\text{stop}}(t) \in [1.0, 1.3]$:

$$
S_j(t_0) = \left\lfloor \frac{P_j - \operatorname{clip}\bigl(3.25\,m_{\text{stop}}(t_0)\,u_j,\; 0.025 P_j,\; 0.14 P_j\bigr)}{\Delta_{\text{tick}}} \right\rfloor \Delta_{\text{tick}} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $w_{\text{HarTiltM3}}(t)$ | Causal sizer weight (vol + M3 + Kelly + loss + capacity) |
| $m_{\text{size}}(t), m_{\text{stop}}(t)$ | Law V stress-modulated size & stop-width multipliers |
| $\alpha_t$ | Tranche fraction emitted by `StagedConvexityBuyer` |
| $f_{\text{eff}}$ | Effective entry fee (maker if L2 passive eligible, else taker) |

## 5. Governance & Research Firewall

- **Status:** Active Candidate Preset (Primary + 4-Venue Comparison; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Moreira, A., & Muir, T. (2017). *Volatility-Managed Portfolios*
2. Busseti, E., Ryu, E. K., & Boyd, S. (2016). *Risk-Constrained Kelly Gambling*
3. Avellaneda, M., & Stoikov, S. (2008). *High-Frequency Trading in a Limit Order Book*
4. Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015). *Hawkes Processes in Finance*
5. Component engines: `p150-rv60-benchmark` · `har-tilt-m3-sizer` · `m125-staged-convexity-buyer` · `causal-regime-modulator` · `asymmetric-trim-exit-and-hamilton` · `microstructure-router-and-hawkes`

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026achilles,
  author      = {{Black Candle Research}},
  title       = {Achilles: Phase 2 Preset · P150 HAR Tilt Asymmetric},
  institution = {Black Candle Research},
  number      = {BCR-WP-019},
  series      = {Quantitative Algorithm White Paper Series (02 · Composable Presets, Meta-Wallet & Guards)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/preset-p150-har-tilt-asymmetric/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-018 Artemis](./preset-f104-er-semivol-asymmetric.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-020 Aegis →](./risk-and-runtime-guards.md)
