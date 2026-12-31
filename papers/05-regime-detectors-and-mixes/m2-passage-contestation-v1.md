[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Ares.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m2-passage-contestation-v1/)

# BCR-WP-070 · Ares

**Black Candle M2 Lebesgue Passage Contestation Geometry**

*Ares — The Contested-Ground Path Scorer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-070` |
| **Designation** | **Ares** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (variant = "core42" default, also "core63" & "late63") |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Ares.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m2-passage-contestation-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`M2PassageContestation` measures how much of a window's net log-price displacement was achieved **cleanly** versus repeatedly **contested (revisited)** in Lebesgue price measure. At every interior step $`k`$, it computes the exact overlap between the prefix high $`M_k`$ and suffix low $`m_k`$ clipped to the displacement interval $`[0, \vert d_{\text{net}}\vert ]`$ in $`O(m)`$ time. Subtracting the weighted mean contested overlap from net displacement yields the uncontested passage score $`S_w`$, cleanly separating fee-clearing directional passage from exhausted chop.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`M2PassageConfig`)

- `_closes_rel` (`deque(maxlen = m_steps + 1)`).
- **Defaults**: `variant = "core42"` (`m_steps = 42`; `"core63"` and `"late63"` use `m_steps = 63`, with `"late63"` weighting step $`k`$ linearly by $`w_k = k`$), `round_trip_cost_log = 0.0050` (50 bps).
- Gap (`contiguous_prev = False`) clears `_closes_rel`.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`BULL` (`clean_bull_passage`)**: $`S_w \ge 3 c_{\text{rt}}`$ (`+150 bps`) $`\Rightarrow`$ `p = (0.68, 0.07, 0.23, 0.02)`.
- **`BEAR`**: $`S_w \le -3 c_{\text{rt}}`$ (`-150 bps`) $`\Rightarrow`$ `p = (0.07, 0.64, 0.21, 0.08)`.
- **`RANGE`**: Otherwise $`\Rightarrow`$ `p = (0.22, 0.19, 0.56, 0.03)`; flags `contested_exhausted_chop` if $`\vert S_w\vert \le c_{\text{rt}}`$ or $`\text{clean\_frac} \lt 0.30`$.
- **Protective-exit priority**: Non-blocking path-quality detector in `C2_EFFICIENCY`.

## 3. Mathematical Formulation

Anchor the $`m + 1`$ contiguous log-closes to window start $`c_0`$:

```math
x_i = \ln\!\left(\frac{c_i}{c_0}\right) \quad (i = 0,\dots,m), \qquad d_{\text{net}} = x_m, \qquad D = |d_{\text{net}}|, \qquad s = \operatorname{sign}(d_{\text{net}}), \qquad u_i = s\,x_i. \tag{1}
```

Compute $`O(m)`$ prefix maxima and suffix minima:

```math
M_k = \max_{0 \le i \le k} u_i, \qquad m_k = \min_{k \le i \le m} u_i \qquad (k = 1,\dots,m-1). \tag{2}
```

Interior contested overlap at step $`k`$ and uncontested passage score $`S_w`$:

```math
A_k = \max\!\Big(0,\; \min(D, M_k) - \max(0, m_k)\Big), \qquad w_k = \begin{cases}k & \text{if } \text{late63},\\ 1 & \text{if } \text{core42 / core63},\end{cases} \tag{3}
```

```math
\bar{A}_w = \frac{\sum_{k=1}^{m-1} w_k A_k}{\sum_{k=1}^{m-1} w_k}, \qquad U = \max(0, D - \bar{A}_w), \qquad S_w = s \cdot U, \qquad f_{\text{clean}} = \frac{U}{D}. \tag{4}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`u_i`$ | `u_path[i]` | Sign-aligned log-price trajectory anchored at $`u_0 = 0`$ |
| $`M_k, m_k`$ | `pref_high[k]`, `suff_low[k]` | Prefix high and suffix low in aligned coordinates |
| $`A_k, \bar{A}_w`$ | `a_k`, `contested_mean` | Step-$`k`$ Lebesgue overlap and weighted mean contestation |
| $`S_w, f_{\text{clean}}`$ | `s_w`, `clean_frac` | Signed uncontested passage and clean-passage fraction |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Vallois (1983) — *The Skorokhod Problem on $`\mathbb{R}`$: A Local-Time Approach*
2. Anagnostakis & Mazzonetto (2025) — *On the Number of Crossings and Bouncings of a Diffusion at a Sticky Threshold*
3. Revuz, D., & Yor, M. (1999). *Continuous Martingales and Brownian Motion* (3rd ed.). Springer (occupation density & local-time passage theory).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026ares,
  author      = {{Black Candle Research}},
  title       = {Ares: Black Candle M2 Lebesgue Passage Contestation Geometry},
  institution = {Black Candle Research},
  number      = {BCR-WP-070},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m2-passage-contestation-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-069 Lachesis](./m18-hsmm-spell-hazard-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-071 Castor →](./m6-cross-market-lead-lag-v1.md)
