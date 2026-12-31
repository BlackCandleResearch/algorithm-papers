[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Gaia.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/rot-support-1h/)

# BCR-WP-047 · Gaia

**Rotation 48h Support Reclaim 1h (rot-support)**

*Gaia — The Forty-Eight-Hour Bedrock Reclaimer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-047` |
| **Designation** | **Gaia** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 1h (3600s), 64-bar suffix, MAX_BARS = 24 (24h) |
| **Universe** | BTC/USD Kraken spot (single-wallet rotation trial) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Gaia.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/rot-support-1h/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`rot-support` is a native 1-hour BTC/USD failed-breakdown / support-reclaim rule in `paper/`. It freezes the two-day (`48h`) high and low **strictly before both bars of the signal pair** (`bars[-50:-2]`) so neither the breakdown nor the reclaim can rewrite the support line, enters when the close reclaims support, and targets the upper quartile (`75%`) of the frozen 48h range.

## 2. Algorithm Specification

- **Frozen Module Provenance:** `paper/` (initial SHA-256 `32de18bbae760135d6e345a5c6eb4a95d83481311d44261646096b4d0b925a02`, `LOOKBACK = 64` consecutive UTC candles).
- **Entry Rule:** Compute frozen $`L_{48} = \min L`$ and $`H_{48} = \max H`$ over `bars[-50:-2]`. Trigger when $`C_{t-1} \lt L_{48} \le C_t`$, subject to shared volume, stop (`[0.75%, 6%]`), and room (`target - C_t >= max(1.25% C_t, C_t - stop)`) checks.
- **Ordinary Exit Rule:** Ordinary exit when $`C_t \ge L_{48} + 0.75(H_{48} - L_{48})`$ (upper quartile boundary of the frozen 48h range), or caller-enforced `MAX_BARS = 24` (`24h`).
- **Protective Stop:** $`P_{\text{stop}} = \min\bigl(\min(L_{t-1}, L_t) - 0.5\,\text{ATR}_{14},\; 0.9925\,C_t\bigr)`$; rejected if $`P_{\text{stop}} \lt 0.94\,C_t`$.
- **Shared Execution Boundaries:** Caller enforces fill timing, deduplication, `MAX_BARS`, and independent protective stop evaluation. Missing bars, gaps, duplicates, or zero-volume signal pairs fail closed.

## 3. Mathematical Formulation

Over the 48 completed `1h` bars strictly preceding the two-bar signal pair (`bars[-50:-2]`):

```math
L_{48} = \min_{j=2}^{49} L_{t-j}, \qquad H_{48} = \max_{j=2}^{49} H_{t-j}, \qquad T_{75\%} = L_{48} + 0.75\,(H_{48} - L_{48}) \tag{1}
```

**Support-Reclaim Trigger, Upper-Quartile Exit & Pair-Low Stop:**

```math
\text{Trigger}_t = \mathbf{1}\{C_{t-1} < L_{48} \le C_t\} \tag{2}
```

```math
P_{\text{stop}} = \min\!\bigl(\min(L_{t-1}, L_t) - 0.5\,\text{ATR}_{14,\text{prior}},\; 0.9925\,C_t\bigr) \tag{3}
```

```math
\text{Exit}_t = \mathbf{1}\{C_t \ge T_{75\%}\} \quad (\text{or } h_t \ge 24 \text{ bars}) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`L_{48}, H_{48}`$ | Two-day (`48h`) low and high frozen before both bars of the signal pair (`bars[-50:-2]`) |
| $`T_{75\%}`$ | Upper-quartile range target $`L_{48} + 0.75(H_{48} - L_{48})`$ |

## 5. Governance & Research Firewall

- **Status:** Frozen paper rotation trial candidate (BC_META_ROTATION=1, off by default; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Osler (2000) — *Support for Resistance: Technical Analysis and Intraday Exchange Rates*
2. **In-Repo PDF:** Evidence and Behaviour of Support and Resistance Levels in Financial Time Series (`S6`)
3. **In-Repo Bot Doc / Report:**
4. **In-Repo Bot Doc / Report:** Bot Rotation Trial Specification
5. **In-Repo Bot Doc / Report:** Rotation-Wide Native Study (`research/rotation-wide/native/`)
6. **External Citation:** Osler, C. L. (2000). Support for resistance: Technical analysis and intraday exchange rates. *FRBNY Economic Policy Review*, 6(2), 53–68.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026gaia,
  author      = {{Black Candle Research}},
  title       = {Gaia: Rotation 48h Support Reclaim 1h (rot-support)},
  institution = {Black Candle Research},
  number      = {BCR-WP-047},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/rot-support-1h/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-046 Boreas](./rot-squeeze-1h.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-048 Nereus →](./rot-vwap-15m.md)
