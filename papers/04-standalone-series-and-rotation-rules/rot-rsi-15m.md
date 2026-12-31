[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hebe.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/rot-rsi-15m/)

# BCR-WP-045 · Hebe

**Rotation Wilder RSI 15m (rot-rsi)**

*Hebe — The Oversold-Recovery Cupbearer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-045` |
| **Designation** | **Hebe** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 15m (900s), 64-bar suffix, MAX_BARS = 32 (8h) |
| **Universe** | BTC/USD Kraken spot (single-wallet rotation trial) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hebe.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/rot-rsi-15m/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`rot-rsi` is a native 15-minute BTC/USD range mean-reversion rule in `paper/`. It triggers on a Wilder `RSI(14)` bullish recovery crossing from `<= 30` to `> 30` (seeded cleanly over the 64-bar suffix), exits when `RSI(14) >= 55` or close reaches the prior 48-bar (`12h`) mean, and anchors its stop `0.5×ATR14` below the 6-bar rolling low.

## 2. Algorithm Specification

- **Frozen Module Provenance:** `paper/` (initial SHA-256 `32de18bbae760135d6e345a5c6eb4a95d83481311d44261646096b4d0b925a02`, `LOOKBACK = 64` consecutive UTC candles).
- **Entry Rule:** Wilder `RSI(14)` crosses from $`\text{RSI}_{t-1} \le 30`$ to $`\text{RSI}_t \gt 30`$, with positive volume on both pair bars, positive `ATR14`, stop within `[0.75%, 6.0%]`, and gross room to the prior 48-bar mean $`\mu_{48} - C_t \ge \max(0.0125 C_t, C_t - P_{\text{stop}})`$.
- **Ordinary Exit Rule:** Ordinary exit when $`\text{RSI}_t \ge 55`$ OR $`C_t \ge \mu_{48}`$ (prior 48-close mean), or caller-enforced `MAX_BARS = 32` (`8h`).
- **Protective Stop:** $`P_{\text{stop}} = \min\bigl(\min_{j=0}^{5} L_{t-j} - 0.5\,\text{ATR}_{14},\; 0.9925\,C_t\bigr)`$; rejected if $`P_{\text{stop}} \lt 0.94\,C_t`$.
- **Shared Execution Boundaries:** Caller enforces fill timing, deduplication, `MAX_BARS`, and independent protective stop evaluation. Missing bars, gaps, duplicates, or zero-volume signal pairs fail closed.

## 3. Mathematical Formulation

From the 63 bar-to-bar close changes $`\Delta_k = C_k - C_{k-1}`$ in the 64-bar `15m` suffix, initialize mean gain/loss over the first 14 changes and iterate Wilder's smoothing ($`w = 1/14`$):

```math
\bar{G}_k = \frac{13\bar{G}_{k-1} + \max(\Delta_k, 0)}{14}, \qquad \bar{L}_k = \frac{13\bar{L}_{k-1} + \max(-\Delta_k, 0)}{14} \tag{1}
```

```math
\text{RSI}_k = \begin{cases} 100 \cdot \dfrac{\bar{G}_k}{\bar{G}_k + \bar{L}_k} & \text{if } \bar{G}_k + \bar{L}_k > 0 \\ 50 & \text{otherwise} \end{cases} \tag{2}
```

**Entry, Ordinary Exit & 6-Bar Swing Stop:**

```math
\text{Trigger}_t = \mathbf{1}\{\text{RSI}_{t-1} \le 30 < \text{RSI}_t\}, \qquad T_t = \frac{1}{48}\sum_{j=1}^{48} C_{t-j} \tag{3}
```

```math
P_{\text{stop}} = \min\!\left(\min_{j=0}^{5} L_{t-j} - 0.5\,\text{ATR}_{14,\text{prior}},\; 0.9925\,C_t\right) \tag{4}
```

```math
\text{Exit}_t = \mathbf{1}\{\text{RSI}_t \ge 55 \;\lor\; C_t \ge T_t\} \quad (\text{or } h_t \ge 32 \text{ bars}) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\bar{G}_k, \bar{L}_k`$ | Wilder 14-period smoothed average gain and loss |
| $`\text{RSI}_t`$ | Wilder Relative Strength Index in `[0, 100]` (`50` if both gain and loss vanish) |
| $`T_t`$ | Prior 48-bar (`12h`) close mean used for both room screening and price exit |

## 5. Governance & Research Firewall

- **Status:** Frozen paper rotation trial candidate (BC_META_ROTATION=1, off by default; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?* (RSI tests on BTC)
2. **In-Repo PDF:** Intraday Return Curves of Bitcoin (`b09`)
3. **In-Repo Bot Doc / Report:**
4. **In-Repo Bot Doc / Report:** Bot Rotation Trial Specification
5. **In-Repo Bot Doc / Report:** Rotation-Wide Native Study (`research/rotation-wide/native/`)
6. **External Citation:** Wilder, J. W. (1978). *New Concepts in Technical Trading Systems*. Trend Research (original RSI(14) definition).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hebe,
  author      = {{Black Candle Research}},
  title       = {Hebe: Rotation Wilder RSI 15m (rot-rsi)},
  institution = {Black Candle Research},
  number      = {BCR-WP-045},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/rot-rsi-15m/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-044 Zephyrus](./rot-keltner-1h.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-046 Boreas →](./rot-squeeze-1h.md)
