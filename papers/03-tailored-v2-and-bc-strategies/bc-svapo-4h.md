[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Chiron.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bc-svapo-4h/)

# BCR-WP-024 · Chiron

**Black Candle SVAPO 4h**

*Chiron — The Split-Lock Oscillator Marksman*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-024` |
| **Designation** | **Chiron** |
| **Series** | [03 · Tailored V2 & Black Candle Strategies](./README.md) |
| **Decision Clock** | 4h (14400s bar, 60s release delay, 60s stop resolution, minimum_bars = 170) |
| **Universe** | BTC/USD spot (paper-only) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Chiron.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bc-svapo-4h/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Black Candle SVAPO 4h (`lb150_no_volume_svapo`) is a 4-hour BTC/USD Short-Term Volume and Price Oscillator breakout strategy (no-volume variant using close price as flow, derived from Vervoort 2007). In `2023–24` backtesting it was a top catalogue standout (`+357.80%`, `-26.95%` MaxDD across `10` trades under wide stops vs `+236.68%` under tight `2×ATR`). It pairs SVAPO lower-band bullish crossings with a Split Profit-Lock exit (one-time `50%` Chandelier trim after `+2.0×ATR` activation + `50%` uncapped breakeven runner) and a wide `3.25×` HAR-RV/DATR protective stop.

## 2. Algorithm Specification

- **Entry Rule:** While flat (and after `C2c` `off_then_on` reset observing `SVAPO <= -1.3 * SD_100(SVAPO)`), enter long (`minimum_bars = 170`) when `SVAPO` crosses strictly above its lower standard-deviation band $`-1.3\,\sigma_{100}(S)`$ (`length = 8`, `cutoff = 1`, `dev_low = 1.3`, `dev_high = 1.5`, `stdev_period = 100`).
- **Ordinary Exit Rule (`held_no_volume_svapo_below_lower_stdev_band_plus_split_profit_lock_50pct_chandelier_trim_and_be_runner`):** Two-component ordinary exit (`held_no_volume_svapo_below_lower_stdev_band_plus_split_profit_lock_50pct_chandelier_trim_and_be_runner`): (1) full exit if `SVAPO` falls below its lower band $`-1.3\,\sigma_{100}(S)`$, PLUS (2) Split Profit-Lock: once unrealized gain exceeds `profit_lock_activation_atr_mult = 2.0×ATR`, arm a `1.5×ATR` Chandelier trail on `50%` (`split_trim_target_weight = 0.50`) while leaving the remaining `50%` as an uncapped runner with a breakeven floor.
- **Protective Stop (`wide_3p25x_har_rv_datr_entry_frozen_stop_with_be_fee_runner_floor_1m_and_bid`):** Immutable per-lot wide HAR-RV/DATR catastrophe stop (`3.25×` vol unit) on completed `1m` lows and fresh live bid (`0ms` market). Fixed `+5%` profit caps (which collapsed bull return to `+16.38%`) and tight `2×ATR` initial stops are explicitly banned.
- **Post-Sale `C2c` Re-Entry Reset:** `c2c_off_then_on_svapo_at_or_below_lower_band` (protective exits remain independent and never blocked by entry gates).
- **`M100` Dust Sweep & Lot Accounting:** `per_lot_independent_stops = True`, `prefer_1m_stops = True`, `can_emit_full_exit = True`, `uses_microstructure_router = True`. Sub-minimum residuals are swept cleanly via `M100` dust sweep.
- **Explicitly Banned / Falsified Exits:** `2atr_4h_tight_stop_minus_121pp`, `2atr_4h_trail`

## 3. Mathematical Formulation

For `no_volume_svapo` (`length` $`L = 8`$, `cutoff` $`= 1`$, `stdev_period` $`= 100`$, using close $`C_i`$ in place of volume flow):

**Smoothed Price Flow & Signed Activity:** Let $`a_t = \frac{1}{40}\sum_{j=1}^{40} C_{t-j}`$ be the prior 40-bar average close, $`\hat{C}_t`$ be the smoothed typical close, and $`s_i \in \{-1, 0, +1\}`$ be the cutoff-filtered signed slope indicator of $`\hat{C}_i`$. Define the raw 8-bar normalized flow sum and its Triple Exponential Moving Average (`TEMA_8`):

```math
S_t = \operatorname{TEMA}_8\!\left(\frac{\sum_{i=t-7}^{t} s_i \min(C_i, 2 a_i)}{1 + a_t}\right) \tag{1}
```

where $`\operatorname{TEMA}_8(x) = 3\text{EMA}_8(x) - 3\text{EMA}_8^2(x) + \text{EMA}_8^3(x)`$.

**100-Bar Adaptive Bands & Signals:**

```math
B^{\text{low}}_t = -1.3\,\operatorname{SD}_{100}(S)_t, \qquad B^{\text{high}}_t = +1.5\,\operatorname{SD}_{100}(S)_t \tag{2}
```

```math
\text{Enter}_t = \mathbf{1}\{\text{flat}_t \land \text{reset}_t \land S_{t-1} \le B^{\text{low}}_{t-1} \land S_t > B^{\text{low}}_t\} \tag{3}
```

```math
\text{ExitFull}_t = \mathbf{1}\{\text{held}_t \land S_t < B^{\text{low}}_t\}, \qquad \text{SplitTrim}_{50\%}: \text{if } C^{\max}_t - P_{\text{fill}} \ge 2.0\,\text{ATR} \land C_t \le C^{\max}_t - 1.5\,\text{ATR} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`S_t`$ | No-volume SVAPO oscillator (`TEMA_8` of signed capped close flow divided by $`1 + a_t`$) |
| $`a_t`$ | Prior 40-bar simple moving average of close (`prior SMA_40(C)`) |
| $`B^{\text{low}}_t, B^{\text{high}}_t`$ | Lower (`-1.3σ`) and upper (`+1.5σ`) 100-bar standard-deviation bands of $`S_t`$ |
| $`C^{\max}_t`$ | Post-entry peak close used by the Split Profit-Lock `1.5×ATR` Chandelier trim |

## 5. Governance & Research Firewall

- **Status:** Registered Phase 3 Tailored V2 / Black Candle strategy · LIVE_ENABLED = False · shadow_only = False
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Lo, Mamaysky & Wang (2000) — *Foundations of Technical Analysis*
2. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?*
3. **In-Repo Bot Doc:** V1 vs. V2 Tailored Exit Matrix (§E.2)
4. **External Citation:** Vervoort, S. (2007). Short-Term Volume and Price Oscillator (SVAPO). *Technical Analysis of Stocks & Commodities*, 25(11), 22–28.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026chiron,
  author      = {{Black Candle Research}},
  title       = {Chiron: Black Candle SVAPO 4h},
  institution = {Black Candle Research},
  number      = {BCR-WP-024},
  series      = {Quantitative Algorithm White Paper Series (03 · Tailored V2 & Black Candle Strategies)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bc-svapo-4h/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-023 Astraeus](./bc-p150-rv60-4h.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-025 Bellerophon →](./breakout-20-10-v2.md)
