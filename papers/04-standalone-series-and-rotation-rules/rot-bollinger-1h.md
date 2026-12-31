[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Iris.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/rot-bollinger-1h/)

# BCR-WP-043 · Iris

**Rotation Bollinger 1h (rot-bollinger)**

*Iris — The Bowed-Band Reversion Messenger*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-043` |
| **Designation** | **Iris** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 1h (3600s), 64-bar suffix, MAX_BARS = 24 (24h) |
| **Universe** | BTC/USD Kraken spot (single-wallet rotation trial) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Iris.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/rot-bollinger-1h/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`rot-bollinger` is a native 1-hour BTC/USD range mean-reversion rule frozen in `paper/` (SHA-256 `32de18bb...`) for the isolated 31-strategy paper rotation trial. It buys a confirmed close reclaim back inside a **pre-pair-frozen** 20-bar `±2σ` Bollinger lower envelope, targets the rolling 20-bar mean, and enforces shared rotation room/stop bounds (`stop ∈ [0.75%, 6.0%]`, gross room `>= max(1.25%, stop_dist)`).

## 2. Algorithm Specification

- **Frozen Module Provenance:** `paper/` (initial SHA-256 `32de18bbae760135d6e345a5c6eb4a95d83481311d44261646096b4d0b925a02`, `LOOKBACK = 64` consecutive UTC candles).
- **Entry Rule:** Freeze the 20-bar mean $`\mu`$ and population standard deviation $`\sigma`$ over `bars[-22:-2]` (strictly before both bars of the signal pair). Trigger when $`\sigma \gt 0`$, $`C_{t-1} \lt \mu - 2\sigma`$, and $`C_t \ge \mu - 2\sigma`$, with positive volume on both pair bars, positive `ATR14`, stop within `[0.75%, 6.0%]`, and room $`\mu_{\text{prior},20} - C_t \ge \max(0.0125 C_t, C_t - P_{\text{stop}})`$.
- **Ordinary Exit Rule:** Ordinary exit when $`C_t \ge \mu_{\text{prior},20}`$ (rolling mean of the 20 closes immediately preceding bar $`t`$), or caller-enforced `MAX_BARS = 24` (`24h`). Ordinary exit takes precedence over entry even when flat.
- **Protective Stop:** $`P_{\text{stop}} = \min\bigl(\min(L_{t-1}, L_t) - 0.5\,\text{ATR}_{14},\; 0.9925\,C_t\bigr)`$; rejected if $`P_{\text{stop}} \lt 0.94\,C_t`$.
- **Shared Execution Boundaries:** Caller enforces fill timing, deduplication, `MAX_BARS`, and independent protective stop evaluation. Missing bars, gaps, duplicates, or zero-volume signal pairs fail closed.

## 3. Mathematical Formulation

Using the 64-bar completed `1h` suffix ending at bar $`t`$:

**Frozen Pre-Pair Bollinger Lower Band (`bars[-22:-2]`):**

```math
\mu_{\text{ref}} = \frac{1}{20}\sum_{j=2}^{21} C_{t-j}, \qquad \sigma_{\text{ref}} = \sqrt{\frac{1}{20}\sum_{j=2}^{21} (C_{t-j} - \mu_{\text{ref}})^2}, \qquad L^{\text{BB}} = \mu_{\text{ref}} - 2\sigma_{\text{ref}} \tag{1}
```

**Signal, Rolling Mean Target & Risk/Room Screen:**

```math
\text{Trigger}_t = \mathbf{1}\bigl\{\sigma_{\text{ref}} > 0 \;\land\; C_{t-1} < L^{\text{BB}} \le C_t\bigr\}, \qquad T_t = \frac{1}{20}\sum_{j=1}^{20} C_{t-j} \tag{2}
```

```math
P_{\text{stop}} = \min\!\bigl(\min(L_{t-1}, L_t) - 0.5\,\text{ATR}_{14,\text{prior}},\; 0.9925\,C_t\bigr) \tag{3}
```

```math
\text{Enter}_t = \text{Trigger}_t \land \neg\text{Exit}_t \land (0.94\,C_t \le P_{\text{stop}} < C_t) \land \bigl(T_t - C_t \ge \max(0.0125\,C_t,\; C_t - P_{\text{stop}})\bigr) \tag{4}
```

```math
\text{Exit}_t = \mathbf{1}\{C_t \ge T_t\} \quad (\text{or } h_t \ge 24 \text{ bars}) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\mu_{\text{ref}}, \sigma_{\text{ref}}`$ | Mean and population SD of the 20 closes strictly prior to the signal pair (`bars[-22:-2]`) |
| $`T_t`$ | Rolling 20-bar prior mean close target (`bars[-21:-1]`) |
| $`\text{ATR}_{14,\text{prior}}`$ | Simple mean of the 14 prior true ranges (excluding bar $`t`$) |

## 5. Governance & Research Firewall

- **Status:** Frozen paper rotation trial candidate (BC_META_ROTATION=1, off by default; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?* (Bollinger band tests on BTC)
2. **In-Repo PDF:** Wood, Roberts & Zohren (2021) — *Slow Momentum with Fast Reversion*
3. **In-Repo Bot Doc / Report:**
4. **In-Repo Bot Doc / Report:** Bot Rotation Trial Specification
5. **In-Repo Bot Doc / Report:** Rotation-Wide Native Study (`research/rotation-wide/native/`)
6. **External Citation:** Bollinger, J. (2001). *Bollinger on Bollinger Bands*. McGraw-Hill.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026iris,
  author      = {{Black Candle Research}},
  title       = {Iris: Rotation Bollinger 1h (rot-bollinger)},
  institution = {Black Candle Research},
  number      = {BCR-WP-043},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/rot-bollinger-1h/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-042 Cerberus](./kronos-downside-gate.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-044 Zephyrus →](./rot-keltner-1h.md)
