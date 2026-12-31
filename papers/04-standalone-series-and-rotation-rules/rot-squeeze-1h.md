[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Boreas.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/rot-squeeze-1h/)

# BCR-WP-046 · Boreas

**Rotation Volatility-Squeeze Breakout 1h (rot-squeeze)**

*Boreas — The Compressed-Coil Breakout Gale*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-046` |
| **Designation** | **Boreas** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 1h (3600s), 64-bar suffix, MAX_BARS = 48 (48h) |
| **Universe** | BTC/USD Kraken spot (single-wallet rotation trial) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Boreas.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/rot-squeeze-1h/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`rot-squeeze` is the sole trend-breakout member of the six native intraday rotation rules in `paper/`. It detects 3 consecutive compressed `1h` bars where the entire `20`-bar `±2σ` Bollinger envelope fits strictly inside the `20`-bar `EMA ± 1.5×ATR14` Keltner channel, then buys a buffered breakout above the prior 20-bar high (`+0.25×ATR14`) confirmed by above-average volume (`V_t > SMA20(V)`). It rides trend continuation until close breaks below `EMA20` or `48` bars elapse.

## 2. Algorithm Specification

- **Frozen Module Provenance:** `paper/` (initial SHA-256 `32de18bbae760135d6e345a5c6eb4a95d83481311d44261646096b4d0b925a02`, `LOOKBACK = 64` consecutive UTC candles).
- **Entry Rule:** Require 3 preceding bars (`t-1`, `t-2`, `t-3`) strictly compressed (`|mid_BB - EMA20| + 2σ_BB < 1.5×ATR14`), then $`C_t \gt \max_{j=1}^{20} H_{t-j} + 0.25\,\text{ATR}_{14}`$ AND $`V_t \gt \frac{1}{20}\sum_{j=1}^{20} V_{t-j}`$. Room screen uses volatility scale $`T_t = C_t + 3\,\text{ATR}_{14}`$ (screening only, not a take-profit cap).
- **Ordinary Exit Rule:** Ordinary exit when $`C_t \lt \text{EMA}_{20,\text{prior}}`$, or caller-enforced `MAX_BARS = 48` (`48h`).
- **Protective Stop:** $`P_{\text{stop}} = \min(C_t - 2.0\,\text{ATR}_{14},\; 0.9925\,C_t)`$; rejected if $`P_{\text{stop}} \lt 0.94\,C_t`$.
- **Shared Execution Boundaries:** Caller enforces fill timing, deduplication, `MAX_BARS`, and independent protective stop evaluation. Missing bars, gaps, duplicates, or zero-volume signal pairs fail closed.

## 3. Mathematical Formulation

At bar $`k`$, define strict Bollinger-inside-Keltner envelope compression:

```math
\text{Compressed}(k) = \mathbf{1}\!\left\{\bigl|\mu_{20,k} - \text{EMA}_{20,k}\bigr| + 2\sigma_{20,k} < 1.5\,\text{ATR}_{14,k}\right\} \tag{1}
```

**3-Bar Squeeze Release Breakout Entry:**

```math
\text{Trigger}_t = \mathbf{1}\!\left\{\bigwedge_{i=1}^{3}\text{Compressed}(t-i) \;\land\; C_t > \max_{j=1}^{20} H_{t-j} + 0.25\,\text{ATR}_{14,\text{prior}} \;\land\; V_t > \frac{1}{20}\sum_{j=1}^{20} V_{t-j}\right\} \tag{2}
```

**EMA Trend-Break Exit & 2-ATR Stop:**

```math
P_{\text{stop}} = \min\!\bigl(C_t - 2.0\,\text{ATR}_{14,\text{prior}},\; 0.9925\,C_t\bigr), \qquad \text{Exit}_t = \mathbf{1}\{C_t < \text{EMA}_{20,t-1}\} \quad (\text{or } h_t \ge 48) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\text{Compressed}(k)`$ | Exact inclusion of Bollinger `[μ-2σ, μ+2σ]` strictly inside Keltner `[EMA20-1.5 ATR, EMA20+1.5 ATR]` |
| $`\text{ATR}_{14,\text{prior}}`$ | 14-bar simple average true range prior to bar $`t`$ |
| $`T_t = C_t + 3\,\text{ATR}`$ | Volatility scale used purely for the `>= 1.25%` room screen (never caps upside profits) |

## 5. Governance & Research Firewall

- **Status:** Frozen paper rotation trial candidate (BC_META_ROTATION=1, off by default; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hurst, Ooi & Pedersen (2017) — *A Century of Evidence on Trend-Following Investing*
2. **In-Repo PDF:** Bitcoin Intraday Time Series Momentum (`b07`)
3. **In-Repo Bot Doc / Report:**
4. **In-Repo Bot Doc / Report:** Bot Rotation Trial Specification
5. **In-Repo Bot Doc / Report:** Rotation-Wide Native Study (`research/rotation-wide/native/`)
6. **External Citation:** Carter, J. F. (2012). *Mastering the Trade* (2nd ed.). McGraw-Hill (Bollinger-inside-Keltner volatility compression breakout).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026boreas,
  author      = {{Black Candle Research}},
  title       = {Boreas: Rotation Volatility-Squeeze Breakout 1h (rot-squeeze)},
  institution = {Black Candle Research},
  number      = {BCR-WP-046},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/rot-squeeze-1h/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-045 Hebe](./rot-rsi-15m.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-047 Gaia →](./rot-support-1h.md)
