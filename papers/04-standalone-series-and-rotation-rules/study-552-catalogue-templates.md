[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Calliope.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/study-552-catalogue-templates/)

# BCR-WP-049 · Calliope

**Study #552 Catalogue Signal Templates & One-Sided Exit Guard (9 Templates · 402 Arms over 198 Pinned Indicators)**

*Calliope — The Nine-Template Canonical Compiler*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-049` |
| **Designation** | **Calliope** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 4h primary (402 cat-* arms = 201 baseline + 198 daily-filtered + 3 hourly/control) across 198 pinned indicator calculations |
| **Universe** | BTC/USD (and multi-asset screening panels, pre-2025 discovery < 2025-01-01Z) |
| **Formal Equations** | 1 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Calliope.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/study-552-catalogue-templates/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

The `#552` Catalogue Templates module (`strategies/`) maps all **198 pinned causal technical calculations** (`145` BCR source ports + `9` private research v2 entries + `44` legacy studies) into **402 long-or-cash `cat-*` strategy arms** using exactly **9 generic, pre-declared signal templates** (avoiding per-indicator parameter overfitting). Companion module (`REVISION = 1.3.0`) governs the 8 one-sided calculations whose positive-only series cannot naturally cross below zero, separating validated Class-1 oscillators (`lb016`, `lb103`, `legacy_ref_044`) from quarantined Class-2 1-bar burst churners (`lb092`, `lb119`, `lb145`, `lb146`, `lb173`).

## 2. Algorithm Specification

- **9 Frozen Catalogue Templates (`strategies/`, 402 `cat-*` arms):**
- **`line_pair_cross` (`142` arms):** `Cross(X, Y)` — fast line crosses above/below slow line.
- **`price_cross_line` (`98` arms):** `Cross(C, X)` — close crosses above/below price-scale overlay.
- **`line_own_ma_cross` (`50` arms):** `Cross(X, MA_20(X))` — panel series crosses its own 20-bar trailing SMA.
- **`threshold_mid_cross` (`50` arms):** `Cross(X, θ)` — panel series crosses declared static midpoint threshold $`\theta`$ (or `0`).
- **`histogram_zero_cross` (`34` arms):** `Cross(histogram, 0)` — histogram crosses zero.
- **`marker_confirmation` (`12` arms):** Bullish confirmation marker on confirming bar close; bearish marker or `20`-bar expiry exit.
- **`squeeze_release` (`8` arms):** Confirmed `squeeze_on -> squeeze_off` with positive momentum; exit on non-positive momentum or renewed squeeze.
- **`state_transition` (`4` arms):** Transition into bullish state tone; exit on bearish state tone.
- **`control_filter` (`4` arms):** Descriptive context applied purely as a causal filter over the simple breakout control.
- **One-Sided Catalogue Exit Guard (, `v1.3.0`, `16` arms):**
- **Class 1 (Validated — `6` arms):** `bcr016_bulls_bears_power`, `bcr103_valuechart`, `legacy_ref_044` -> adopt `v1.3.0` held invalidation + `2.0×ATR14_4h` stop.
- **Class 2 (Quarantined — `10` arms, blocked by `is_banned_onesided_catalogue_arm`):** `bcr092_relative_volume`, `bcr119_weis_wave_volume`, `bcr145_elder_market_thermometer`, `bcr146_waddah_attar_explosion`, `bcr173_volume_accumulation_percentage` -> `v1.3.0` 1-bar `<= 0` exits hyper-churned (`283–713` trades, `standardized notional` to `standardized notional`/entry).

## 3. Mathematical Formulation

Every template evaluates strictly at completed bar close $`t`$ requiring finite, post-warmup validity on both $`t-1`$ and $`t`$ (`_valid_at(calc, id, t-1)` and `_valid_at(calc, id, t)`):

**Generic Strict Crossover Operator:**

```math
\operatorname{Cross}^{\uparrow}_t(a, b) = \mathbf{1}\{a_{t-1} \le b_{t-1} \land a_t > b_t\}, \qquad \operatorname{Cross}^{\downarrow}_t(a, b) = \mathbf{1}\{a_{t-1} \ge b_{t-1} \land a_t < b_t\} \tag{1}
```

**Template Instantiations:**

- `price_cross_line`: $`(a, b) = (C, X)`$
- `line_pair_cross`: $`(a, b) = (X_{\text{fast}}, X_{\text{slow}})`$
- `line_own_ma_cross`: $`(a, b) = \bigl(X, \text{SMA}_{20}(X)\bigr)`$
- `threshold_mid_cross`: $`(a, b) = (X, \theta)`$
- `histogram_zero_cross`: $`(a, b) = (H, 0)`$
- `squeeze_release`: $`\text{Enter}_t = \mathbf{1}\{\text{sqz}_{t-1} = \text{on} \land \text{sqz}_t = \text{off} \land m_t \gt 0\}`$, $`\text{Exit}_t = \mathbf{1}\{m_t \le 0 \lor \text{sqz}_t = \text{on}\}`$
- `daily_filtered` variant multiplies entry by causal $`\mathbf{1}\{C^{\text{1d}}_{\tau(t)} \gt \text{EMA}_{200}(C^{\text{1d}})_{\tau(t)}\}`$ (exits are **never** blocked by the daily filter).

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\operatorname{Cross}^{\uparrow}_t, \operatorname{Cross}^{\downarrow}_t`$ | Strict causal bar-close upward and downward crossover operators |
| $`X, H, \theta`$ | Canonical indicator output series, histogram series, and declared static midpoint level |
| $`\text{sqz}_t, m_t`$ | Volatility squeeze state (`on`/`off`) and momentum histogram |

## 5. Governance & Research Firewall

- **Status:** Frozen pre-registered #552 screening engine (0 / 5,032 blanket exits cleared Holm p < 0.05; Class-2 1-bar churn arms quarantined; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Sullivan, Timmermann & White (1999) — *Data-Snooping, Technical Trading Rule Performance, and the Bootstrap*
2. **In-Repo PDF:** Lo, Mamaysky & Wang (2000) — *Foundations of Technical Analysis*
3. **In-Repo PDF:** A Reality Check on Trading Rule Performance in the Cryptocurrency Market (`b05`)
4. **In-Repo PDF:** Fang et al. (2022) — *Cryptocurrency Trading: A Comprehensive Survey*
5. **In-Repo Bot Doc / Report:** V1 vs. V2 Tailored Exit Matrix (§E.3–E.4)
6. **In-Repo Bot Doc / Report:** Recipe Study #644
7. **In-Repo Bot Doc / Report:** Strategy Search Campaign Report (`research/strategy-search-20261123/`)
8. **External Citation:** Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics*, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026calliope,
  author      = {{Black Candle Research}},
  title       = {Calliope: Study #552 Catalogue Signal Templates \& One-Sided Exit Guard (9 Templates · 402 Arms over 198 Pinned Indicators)},
  institution = {Black Candle Research},
  number      = {BCR-WP-049},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/study-552-catalogue-templates/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-048 Nereus](./rot-vwap-15m.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-050 Cadmus →](./study-552-composed-families.md)
