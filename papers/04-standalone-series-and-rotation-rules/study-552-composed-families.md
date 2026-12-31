[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Cadmus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/study-552-composed-families/)

# BCR-WP-050 · Cadmus

**Study #552 Composed Price Families (3 Priority Hypothesis Families · 24 Arms)**

*Cadmus — The Founder of Three Strategy Lineages*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-050` |
| **Designation** | **Cadmus** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 4h primary (1h timing variants for select arms; optional completed 1d EMA200 regime filter) |
| **Universe** | BTC/USD and ETH/USD spot (pre-2025 discovery firewall < 2025-01-01Z) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Cadmus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/study-552-composed-families/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Issue `#552` defines three explicit, hypothesis-driven composed price families (`24` arms total) distinct from single-indicator catalogue screenings: (1) **`family-trend-breakout`** (`owner_seed_20_10_2atr`, `slow_55_20_2atr`), (2) **`family-trend-pullback`** (`mama_pullback` via `bcr196_ehlers_mama`, `frama_pullback` via `fractal_adaptive_moving_average_v2`), and (3) **`family-range-reversion`** (`adx20_channel20`, `adx25_channel55` via `legacy_ref_010` ADX). Each preset is paired with an explicit ablation control (daily EMA200 disabled or ADX cap lifted to `1000.0`).

## 2. Algorithm Specification

- **Family 1 — `family-trend-breakout` (`7` Study 552 arms):**
- Presets: `owner_seed_20_10_2atr` (`entry=20`, `exit=10`, `2×ATR14`) and `slow_55_20_2atr` (`entry=55`, `exit=20`, `2×ATR14`).
- Control: identical Donchian breakout with completed daily `Close > EMA200` filter disabled (`-control` vs `-daily` vs `-nostop`).
- **Family 2 — `family-trend-pullback` (`7` Study 552 arms):**
- Presets: `mama_pullback` (`bcr196_ehlers_mama`: `MAMA > FAMA` uptrend + close reclaim above `MAMA`) and `frama_pullback` (`fractal_adaptive_moving_average_v2`: 5-bar rising `FRAMA` + close reclaim above `FRAMA`).
- Known V1 bugs repaired in Category 03 (`eth-mama-pullback-v2`): V1 `:354–361` gated `leave[i]` on `uptrend` and strict-cross `frama` exits stranded positions.
- **Family 3 — `family-range-reversion` (`10` Study 552 arms):**
- Presets: `adx20_channel20` (`ADX <= 20`, 20-bar channel, `24`-bar expiry) and `adx25_channel55` (`ADX <= 25`, 55-bar channel, `36`-bar expiry).
- Control: `RANGE_REVERSION_CONTROL_ADX_MAX = 1000.0` (ADX admission disabled).
- Known V1 bugs repaired in Category 03 (`btc-range-reversion-v2`, `eth-range-reversion-v2`): V1 `:424–446` suppressed mean-reversion exits whenever `ADX` rose above cap during the bounce and failed to set `leave = True` on invalidation.

## 3. Mathematical Formulation

**1. Trend Breakout (`(N_{\text{in}}, N_{\text{out}}) \in \{(20, 10), (55, 20)\}$):**

```math
\text{Enter}_t = \mathbf{1}\bigl\{C_t > \max_{j=1}^{N_{\text{in}}} H_{t-j}\bigr\} \cdot \text{DailyOK}_t, \qquad \text{Exit}_t = \mathbf{1}\bigl\{C_t < \min_{j=1}^{N_{\text{out}}} L_{t-j}\bigr\} \tag{1}
```

**2. Adaptive Trend Pullback (`MAMA`/`FAMA` or 5-bar Rising `FRAMA`):**

```math
\text{Uptrend}^{\text{MAMA}}_t = \mathbf{1}\{M_t > F_t\}, \qquad \text{Uptrend}^{\text{FRAMA}}_t = \mathbf{1}\{\text{FRAMA}_t > \text{FRAMA}_{t-5}\} \tag{2}
```

```math
\text{Enter}_t = \text{Uptrend}_t \land \mathbf{1}\{C_{t-1} \le L^{\text{trend}}_{t-1} \land C_t > L^{\text{trend}}_t\} \cdot \text{DailyOK}_t \tag{3}
```

**3. Sideways Range Reversion (`(ADX_{\max}, N, E) \in \{(20, 20, 24), (25, 55, 36)\}$):**

```math
\text{Admit}_t = \mathbf{1}\{\text{ADX}_{14,t} \le \text{ADX}_{\max}\}, \qquad \text{Enter}_t = \text{Admit}_t \land \mathbf{1}\bigl\{C_{t-1} \le L_{N,t} + 0.15(H_{N,t} - L_{N,t}) \land C_t > \max(L_{N,t}, C_{t-1})\bigr\} \tag{4}
```

```math
\text{TargetExit}_t = \mathbf{1}\{C_t \ge \mu_{N,t}\}, \qquad \text{Stop} = P_{\text{fill}} - 2.0\,\text{ATR}_{14} \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\text{DailyOK}_t`$ | Causal completed daily filter $`C^{\text{1d}}_{\tau(t)} \gt \text{EMA}_{200}(C^{\text{1d}})_{\tau(t)}`$ (omitted on `-control` arms) |
| $`L^{\text{trend}}_t`$ | Adaptive trend line (`MAMA` or `FRAMA`) |
| $`L_{N,t}, H_{N,t}, \mu_{N,t}`$ | Prior $`N`$-bar close channel min, max, and arithmetic mean |

## 5. Governance & Research Firewall

- **Status:** Pre-registered #552 campaign library (slow_55_20_2atr-control was #1 frozen recipe; promoted into Tailored V2 strategies in Category 03; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. **In-Repo PDF:** Wood, Roberts & Zohren (2021) — *Slow Momentum with Fast Reversion*
3. **In-Repo PDF:** Sullivan, Timmermann & White (1999) — *Data-Snooping, Technical Trading Rule Performance, and the Bootstrap*
4. **In-Repo Bot Doc / Report:** V1 vs. V2 Tailored Exit Matrix (§D.4–D.6, §E.1–E.2)
5. **In-Repo Bot Doc / Report:** Recipe Study #644
6. **In-Repo Bot Doc / Report:** Strategy Search Campaign Report (`research/strategy-search-20261123/`)
7. **External Citation:** Ehlers, J. F. (2005). *Fractal Adaptive Moving Average (FRAMA)* (implemented in `fractal_adaptive_moving_average_v2`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026cadmus,
  author      = {{Black Candle Research}},
  title       = {Cadmus: Study #552 Composed Price Families (3 Priority Hypothesis Families · 24 Arms)},
  institution = {Black Candle Research},
  number      = {BCR-WP-050},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/study-552-composed-families/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-049 Calliope](./study-552-catalogue-templates.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-051 Mnemosyne →](./v1-legacy-shortlist-baselines.md)
