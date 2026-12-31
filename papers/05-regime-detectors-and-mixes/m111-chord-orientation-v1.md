[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Urania.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m111-chord-orientation-v1/)

# BCR-WP-068 · Urania

**Black Candle M111 Closed-Chord Abdi–Ranaldo Path Orientation**

*Urania — The Geometric Chord-Orientation Compass*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-068` |
| **Designation** | **Urania** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (window = 24 bars) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Urania.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m111-chord-orientation-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`M111ChordOrientation` computes the normalized **closed-chord Abdi–Ranaldo orientation cosine** $`J_{\text{norm}} \in [-1, +1]`$ between increments of the log high–low midrange $`m_i`$ and the centered log close-to-midrange offset $`q_i`$ minus the endpoint chord. Positive orientation ($`J_{\text{norm}} \gt 0.22`$ with rising midrange) captures strong accumulation (closes persistently near bar highs as midrange advances), whereas negative orientation ($`J_{\text{norm}} \lt -0.25`$) identifies hollow-wick distribution and triggers early profit-trimming in `MIX-03`.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`M111ChordConfig`)

- `_mid_logs` (`deque(maxlen=25)`), `_q_offsets` (`deque(maxlen=25)`).
- **Defaults**: `window = 24`, `bull_j_threshold = 0.22`, `distribution_j_threshold = -0.25`.
- Gap (`contiguous_prev = False`) clears both buffers.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`BULL` (`accumulation_orientation`)**: $`J_{\text{norm}} \gt 0.22 \land (m_n - m_0 \gt 0)`$ $`\Rightarrow`$ `p = (0.64, 0.08, 0.26, 0.02)`.
- **`BEAR` / `RANGE` (`distribution_hollow_wicks`)**: $`J_{\text{norm}} \lt -0.25`$ $`\Rightarrow`$ `BEAR` (`p = (0.10, 0.56, 0.24, 0.10)`) if midrange fell, else `RANGE` (`p = (0.18, 0.30, 0.46, 0.06)`).
- **Neutral `RANGE`**: `p = (0.28, 0.20, 0.49, 0.03)`.
- **Protective-exit priority**: In `MIX-03`, `distribution_hollow_wicks = TRUE` tightens `profit_lock_trail_atr_mult` to `1.75x` ATR and recommends a `35%` partial trim.

## 3. Mathematical Formulation

Using dimensionless ratios (100% invariant under 1000x price-unit scaling):

```math
m_i = \frac{1}{2}\big(\ln h_i + \ln l_i\big), \qquad q_i = \frac{1}{2}\ln\!\left(\frac{C_i}{H_i}\cdot\frac{C_i}{L_i}\right) = \ln C_i - \frac{1}{2}(\ln H_i + \ln L_i). \tag{1}
```

Over $`n = 24`$ increments ($`i = 0, \dots, n-1`$), define midrange step vector $`d`$ and endpoint-chord-subtracted close-offset sum vector $`h`$:

```math
d_i = m_{i+1} - m_i, \qquad h_i = (q_i + q_{i+1}) - (q_0 + q_n), \qquad J_{\text{norm}} = \text{clip}\!\left(\frac{h^\top d}{\|h\|_2\,\|d\|_2},\; -1,\; +1\right). \tag{2}
```

Confidence is $`\text{clip}(\vert J_{\text{norm}}\vert , 0.15, 1.0)`$ and `signal_score = J_norm`.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`m_i, q_i`$ | `m_i`, `q_i` | Log midrange and Abdi–Ranaldo close-to-midrange offset |
| $`d_i, h_i`$ | `d_vec[i]`, `h_vec[i]` | Midrange increment and chord-centered close-offset pair |
| $`J_{\text{norm}}`$ | `j_norm` | Closed-chord orientation cosine in $`[-1, +1]`$ |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Ardia, Guidotti & Kroencke (2024) — *Efficient Estimation of Bid–Ask Spreads from Open, High, Low, and Close Prices (EDGE)* (`JFE`, DOI: `10.1016/j.jfineco.2024.103916`)
2. Barbon & Ranaldo (2024) — *On the Quality of Cryptocurrency Markets: Centralized vs. Decentralized Exchanges*
3. Abdi, F., & Ranaldo, A. (2017). "A simple estimation of bid-ask spreads from daily close, high, and low prices." *Review of Financial Studies*, 30(12), 4437–4480. DOI: `10.1093/rfs/hhx084`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026urania,
  author      = {{Black Candle Research}},
  title       = {Urania: Black Candle M111 Closed-Chord Abdi–Ranaldo Path Orientation},
  institution = {Black Candle Research},
  number      = {BCR-WP-068},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m111-chord-orientation-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-067 Typhon](./m106-retained-shock-bocpd-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-069 Lachesis →](./m18-hsmm-spell-hazard-v1.md)
