[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Nereus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/rot-vwap-15m/)

# BCR-WP-048 · Nereus

**Rotation Rolling VWAP 15m (rot-vwap)**

*Nereus — The Volume-Weighted Equilibrium Elder*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-048` |
| **Designation** | **Nereus** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 15m (900s), 64-bar suffix, MAX_BARS = 32 (8h) |
| **Universe** | BTC/USD Kraken spot (single-wallet rotation trial) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Nereus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/rot-vwap-15m/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`rot-vwap` is a native 15-minute BTC/USD volume-weighted mean-reversion rule in `paper/`. It identifies capitulation extensions where the prior close finishes more than `1.5×ATR14` below the rolling 48-bar (`12h`) typical-price VWAP and enters on an immediate confirmation close above the previous bar's high, targeting mean reversion back to VWAP.

## 2. Algorithm Specification

- **Frozen Module Provenance:** `paper/` (initial SHA-256 `32de18bbae760135d6e345a5c6eb4a95d83481311d44261646096b4d0b925a02`, `LOOKBACK = 64` consecutive UTC candles).
- **Entry Rule:** Compute prior 48-bar typical-price VWAP (`bars[-49:-1]`). If total window volume is zero, return `no_vwap_volume` (no entry/exit). Otherwise trigger when $`C_{t-1} \lt \text{VWAP}_{48} - 1.5\,\text{ATR}_{14}`$ AND $`C_t \gt H_{t-1}`$, subject to shared volume, stop (`[0.75%, 6%]`), and room (`VWAP_48 - C_t >= max(1.25% C_t, C_t - stop)`) checks.
- **Ordinary Exit Rule:** Ordinary exit when $`C_t \ge \text{VWAP}_{48}`$, or caller-enforced `MAX_BARS = 32` (`8h`).
- **Protective Stop:** $`P_{\text{stop}} = \min\bigl(\min(L_{t-1}, L_t) - 0.5\,\text{ATR}_{14},\; 0.9925\,C_t\bigr)`$; rejected if $`P_{\text{stop}} \lt 0.94\,C_t`$.
- **Shared Execution Boundaries:** Caller enforces fill timing, deduplication, `MAX_BARS`, and independent protective stop evaluation. Missing bars, gaps, duplicates, or zero-volume signal pairs fail closed.

## 3. Mathematical Formulation

Over the prior $`N = 48`$ completed `15m` bars (`12h`, excluding bar $`t`$), let typical price $`P^{\text{typ}}_j = (H_j + L_j + C_j)/3`$:

```math
\text{VWAP}_{48,t} = \frac{\sum_{j=1}^{48} P^{\text{typ}}_{t-j}\, V_{t-j}}{\sum_{j=1}^{48} V_{t-j}} \qquad \left(\text{undefined / hold if } \sum_{j=1}^{48} V_{t-j} = 0\right) \tag{1}
```

**Entry, Ordinary Exit & Pair-Low Stop:**

```math
\text{Trigger}_t = \mathbf{1}\bigl\{C_{t-1} < \text{VWAP}_{48,t} - 1.5\,\text{ATR}_{14,\text{prior}} \;\land\; C_t > H_{t-1}\bigr\} \tag{2}
```

```math
P_{\text{stop}} = \min\!\bigl(\min(L_{t-1}, L_t) - 0.5\,\text{ATR}_{14,\text{prior}},\; 0.9925\,C_t\bigr) \tag{3}
```

```math
\text{Exit}_t = \mathbf{1}\{C_t \ge \text{VWAP}_{48,t}\} \quad (\text{or } h_t \ge 32 \text{ bars}) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`P^{\text{typ}}_j`$ | Bar typical price $`(H_j + L_j + C_j)/3`$ |
| $`\text{VWAP}_{48,t}`$ | 48-bar (`12h`) rolling volume-weighted average typical price strictly prior to bar $`t`$ |
| $`H_{t-1}`$ | Previous bar's high (confirmation breakout level) |

## 5. Governance & Research Firewall

- **Status:** Frozen paper rotation trial candidate (BC_META_ROTATION=1, off by default; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Genet (2025) — *Deep Learning for VWAP Execution in Crypto Markets*
2. **In-Repo PDF:** Pareek et al. (2026) — *Machine Learning-Assisted Validation of Experimental VWAP Trading*
3. **In-Repo Bot Doc / Report:**
4. **In-Repo Bot Doc / Report:** Bot Rotation Trial Specification
5. **In-Repo Bot Doc / Report:** Rotation-Wide Native Study (`research/rotation-wide/native/`)
6. **External Citation:** Berkowitz, S. A., Logue, D. E., & Noser, E. A. (1988). The total cost of transactions on the NYSE. *Journal of Finance*, 43(1), 97–112 (VWAP benchmark origin).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026nereus,
  author      = {{Black Candle Research}},
  title       = {Nereus: Rotation Rolling VWAP 15m (rot-vwap)},
  institution = {Black Candle Research},
  number      = {BCR-WP-048},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/rot-vwap-15m/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-047 Gaia](./rot-support-1h.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-049 Calliope →](./study-552-catalogue-templates.md)
