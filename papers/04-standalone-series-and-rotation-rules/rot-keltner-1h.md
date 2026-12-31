[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Zephyrus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/rot-keltner-1h/)

# BCR-WP-044 · Zephyrus

**Rotation Keltner Reversal 1h (rot-keltner)**

*Zephyrus — The Gentle Channel-Rebound Breeze*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-044` |
| **Designation** | **Zephyrus** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 1h (3600s), 64-bar suffix, MAX_BARS = 24 (24h) |
| **Universe** | BTC/USD Kraken spot (single-wallet rotation trial) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Zephyrus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/rot-keltner-1h/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`rot-keltner` is a native 1-hour BTC/USD single-bar rejection-wick mean-reversion rule in `paper/`. It requires the signal bar to open at or above the prior lower Keltner channel (`EMA20 - 2×ATR14`), probe intrabar strictly below it, and reverse bullishly to close above its open (`L_t < lower <= O_t < C_t`), targeting the prior `EMA20`.

## 2. Algorithm Specification

- **Frozen Module Provenance:** `paper/` (initial SHA-256 `32de18bbae760135d6e345a5c6eb4a95d83481311d44261646096b4d0b925a02`, `LOOKBACK = 64` consecutive UTC candles).
- **Entry Rule:** Compute prior 20-period EMA (seeded at first 20 closes of the 64-bar window, $`\alpha = 2/21`$) and prior 14-bar simple ATR. Trigger when $`L_t \lt \text{EMA}_{20,\text{prior}} - 2\,\text{ATR}_{14} \le O_t \lt C_t`$, subject to shared volume, stop (`[0.75%, 6%]`), and room (`EMA20 - C_t >= max(1.25% C_t, C_t - stop)`) checks.
- **Ordinary Exit Rule:** Ordinary exit when $`C_t \ge \text{EMA}_{20,\text{prior}}`$, or caller-enforced `MAX_BARS = 24` (`24h`).
- **Protective Stop:** $`P_{\text{stop}} = \min(L_t - 0.5\,\text{ATR}_{14},\; 0.9925\,C_t)`$ (signal bar low minus half ATR); rejected if $`P_{\text{stop}} \lt 0.94\,C_t`$.
- **Shared Execution Boundaries:** Caller enforces fill timing, deduplication, `MAX_BARS`, and independent protective stop evaluation. Missing bars, gaps, duplicates, or zero-volume signal pairs fail closed.

## 3. Mathematical Formulation

Using the prior 63 completed `1h` bars (`bars[:-1]`), let $`E_{20,t-1} = \text{EMA}_{20}(C)_{t-1}`$ (seeded with SMA of first 20 bars, $`\alpha = 2/21`$) and $`K^{\text{low}}_t = E_{20,t-1} - 2\,\text{ATR}_{14,\text{prior}}`$:

**Intrabar Lower-Channel Rejection Trigger:**

```math
\text{Trigger}_t = \mathbf{1}\bigl\{L_t < K^{\text{low}}_t \le O_t < C_t\bigr\} \tag{1}
```

**Signal-Low Stop & EMA Target Exit:**

```math
P_{\text{stop}} = \min\!\bigl(L_t - 0.5\,\text{ATR}_{14,\text{prior}},\; 0.9925\,C_t\bigr) \tag{2}
```

```math
\text{Exit}_t = \mathbf{1}\{C_t \ge E_{20,t-1}\} \quad (\text{or } h_t \ge 24 \text{ bars}) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`E_{20,t-1}`$ | 20-period EMA on prior closes (`bars[:-1]`, seeded at 20-bar SMA) |
| $`K^{\text{low}}_t`$ | Lower Keltner envelope $`E_{20,t-1} - 2\,\text{ATR}_{14,\text{prior}}`$ |
| $`O_t, L_t, C_t`$ | Signal bar open, low, and close requiring intrabar dip below $`K^{\text{low}}_t`$ with bullish close |

## 5. Governance & Research Firewall

- **Status:** Frozen paper rotation trial candidate (BC_META_ROTATION=1, off by default; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Lo, Mamaysky & Wang (2000) — *Foundations of Technical Analysis*
2. **In-Repo PDF:** Intraday Return Curves of Bitcoin (`b09`)
3. **In-Repo Bot Doc / Report:**
4. **In-Repo Bot Doc / Report:** Bot Rotation Trial Specification
5. **In-Repo Bot Doc / Report:** Rotation-Wide Native Study (`research/rotation-wide/native/`)
6. **External Citation:** Keltner, C. W. (1960). *How to Make Money in Commodities*. Keltner Statistical Service; Raschke, L. B. (1995) ATR-based EMA Keltner channel.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026zephyrus,
  author      = {{Black Candle Research}},
  title       = {Zephyrus: Rotation Keltner Reversal 1h (rot-keltner)},
  institution = {Black Candle Research},
  number      = {BCR-WP-044},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/rot-keltner-1h/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-043 Iris](./rot-bollinger-1h.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-045 Hebe →](./rot-rsi-15m.md)
