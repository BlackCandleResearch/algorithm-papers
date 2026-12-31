[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Astraeus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bc-p150-rv60-4h/)

# BCR-WP-023 · Astraeus

**Black Candle P150 RV60 4h**

*Astraeus — The Star-Born P150 Campaign Winner*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-023` |
| **Designation** | **Astraeus** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 155) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Astraeus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bc-p150-rv60-4h/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Black Candle P150 RV60 4h is the canonical tailored Black Candle breakout benchmark running on `TailoredV2StrategyEngine` (and whitelisted in Phase 4 Meta-Bot). It enters on a fresh 4-hour close above the prior 150-bar high, exits below the prior 75-bar low, freezes a `2.0×` Wilder `ATR14` protective stop at fill, and sizes positions via trailing 60-return annualized volatility targeting (`20%` annual vol target). Note the subtle implementation parity detail documented in the Equation Index (`all[0]`): the offline P150 research benchmark uses $`\sqrt{2191.5} = \sqrt{365.25\times 6}`$ with sample SD, whereas `bc_p150_rv60_4h` uses `bars_per_year = 2190.0` (`365 × 6`) with population SD (`pstdev`) floored to integer basis points.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` combined 150-bar fresh breakout reset), enter long when $`C_t \gt \max_{j=1}^{150} H_{t-j}`$ (`minimum_bars = 155`). Target fraction $`w_t = \text{bp}(0.20 / R_{60,t})`$ where $`R_{60,t} = \sqrt{2190}\cdot\operatorname{pSD}_{60}(r)`$.
- **Ordinary Exit Rule (`donchian_75bar_prior_low_channel_exit`):** 100% ordinary exit (`donchian_75bar_prior_low_channel_exit`) when $`C_t \lt \min_{j=1}^{75} L_{t-j}`$ on a completed 4h close.
- **Protective Stop (`entry_frozen_2p0_wilder_atr14_4h_1m_low_and_live_bid_stop`):** Entry-frozen protective stop $`P_{\text{stop},j} = \text{round\_tick}_{\downarrow}(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}})`$ (`500`-bar capped Wilder ATR14, `stop_mode = atr_entry_frozen`) on `1m` lows and fresh live bid (`0ms` market). `L40` gain-tightening and `Lag60` vol-lag sizing are explicitly falsified and excluded.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_combined_150bar_fresh_breakout_reset` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `scanner_early_breakout_anchor_loss`, `40low_gain_channel_tighten`, `7d_climb_persistence_veto`, `lag60_vol_lag_sizing`, `2atr_trailing_stop`

## 3. Mathematical Formulation

On completed `4h` BTC/USD bars ($`N \ge 155`$), let $`r_i = \ln(C_i / C_{i-1})`$ for $`i = t-59, \dots, t`$:

**Trailing 60-Return Annualized Volatility & Basis-Point Vol-Target Weight:**

```math
R_{60,t} = \sqrt{2190} \cdot \sqrt{\frac{1}{60}\sum_{i=t-59}^{t} (r_i - \bar{r}_{60,t})^2}, \qquad w_t = \frac{\left\lfloor 10{,}000 \cdot \operatorname{clip}\!\left(\frac{0.20}{R_{60,t}},\; 0.01,\; 1.00\right) \right\rfloor}{10{,}000} \tag{1}
```

*(Offline P150 research benchmark `all[0]` uses $`\sqrt{2191.5}`$ and unbiased sample SD $`\text{sampleSD}_{60}(r)`$.)*

**Entry, Ordinary Exit & Entry-Frozen Wilder ATR Stop:**

```math
\text{Enter}_t = \mathbf{1}\bigl\{\text{flat}_t \land \text{reset}_t \land (C_t > \max_{j=1}^{150} H_{t-j})\bigr\}, \qquad \text{Exit}_t = \mathbf{1}\bigl\{\text{held}_t \land (C_t < \min_{j=1}^{75} L_{t-j})\bigr\} \tag{2}
```

```math
P_{\text{stop},j} = \text{round\_tick}_{\downarrow}\bigl(P_{\text{fill},j} - 2.0\,\text{ATR}_{14,4\text{h}}\bigr) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`R_{60,t}`$ | Annualized trailing 60-return volatility (`2190` bars/yr, population SD in tailored V2; `2191.5`, sample SD in research benchmark) |
| $`w_t`$ | Target equity fraction clipped to `[0.01, 1.00]` and floored to integer basis points (`0.0001`) |
| $`H^{(150)}_{t-1}, L^{(75)}_{t-1}`$ | Prior 150-bar highest high and prior 75-bar lowest low |
| $`\text{ATR}_{14,4\text{h}}`$ | 14-bar Wilder ATR frozen at entry fill |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Moreira & Muir (2017) — *Volatility-Managed Portfolios*
2. **In-Repo PDF:** Cederburg et al. (2020) — *On the Performance of Volatility-Managed Portfolios*
3. **In-Repo PDF:** Moskowitz, Ooi & Pedersen (2012) — *Time Series Momentum*
4. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
5. **External Citation:** Moreira, A., & Muir, T. (2017). Volatility-managed portfolios. *Journal of Finance*, 72(4), 1611–1644. DOI: `10.1111/jofi.12513`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026astraeus,
  author      = {{Black Candle Research}},
  title       = {Astraeus: Black Candle P150 RV60 4h},
  institution = {Black Candle Research},
  number      = {BCR-WP-023},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bc-p150-rv60-4h/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-022 Hyperion](./BCR_Hyperion.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-024 Chiron →](./BCR_Chiron.md)
