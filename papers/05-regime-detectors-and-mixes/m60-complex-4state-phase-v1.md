[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Selene.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m60-complex-4state-phase-v1/)

# BCR-WP-072 · Selene

**Black Candle M60 Complex 4-State Market Phase & Inverse-Square Climax**

*Selene — The Four-Phase Complex Cycle Tracker*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-072` |
| **Designation** | **Selene** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (median_window = 180, vr_window = 48, vr_q = 6) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Selene.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m60-complex-4state-phase-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`M60Complex4StatePhase` encodes each bar's return sign $`S_t \in \{-1,+1\}`$ and volatility-regime magnitude $`M_t \in \{-1,+1\}`$ (whether $`\vert r_t\vert`$ exceeds its strictly prior 180-bar median) onto the **fourth roots of unity** $`z_t \in \{+1, +i, -1, -i\}`$. This complex encoding yields three exact pathwise algebraic identities: the real and imaginary parts of the Hermitian increment $`z_t \bar{z}_{t-1}`$ separate persistence from directional-to-magnitude rotation (quiet-to-impulse launch vs. climax reversal), while the complex variance ratio satisfies $`\text{VR}_{\text{size}}(q) \equiv 2\text{VR}_4(q) - \text{VR}_2(q)`$. On `LARGE_DOWN_PANIC` bars ($`z_t = +1`$), it outputs an **inverse-square climax sizing multiplier** for `MIX-03`.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `open`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`M60PhaseConfig`)

- `_abs_rets` (`deque(maxlen=180)`), `_s_hist`, `_m_hist`, `_z_real_hist`, `_z_imag_hist` (`maxlen = 48 + 6 + 2 = 56`).
- **Defaults**: `median_window = 180`, `min_median_warmup = 20`, `vr_window = 48`, `vr_q = 6`.
- Exact zero returns tie-break via candle body `c_rel >= o_rel` using `m121c_quantize_int`. Gap clears phase history buffers.

### 2.3 Four Complex Phase States & Protective-Exit Priority

| $`z_t`$ | $`(S_t, M_t)`$ | Phase Label | Regime Mapping |
| --- | --- | --- | --- |
| $`-i`$ | $`(+1, +1)`$ | `LARGE_UP_IMPULSE` | `BULL` (`p = (0.68, 0.07, 0.22, 0.03)`) |
| $`-1`$ | $`(+1, -1)`$ | `SMALL_UP_GRIND` | `BULL` if $`\text{VR}_2 \gt 1.05`$ else `RANGE` |
| $`+i`$ | $`(-1, -1)`$ | `SMALL_DOWN_DRIFT` | `RANGE` if $`\text{VR}_2 \le 1.05`$ else `BEAR` |
| $`+1`$ | $`(-1, +1)`$ | `LARGE_DOWN_PANIC` | `CRASH` if $\text{VR}_{\text{size}} > 1.15 \lor |

- **Protective-exit priority**: Non-blocking geometric sensor; feeds `m60_phase` and `m60_climax_size_mult` into `RegimePosterior` and `MIX-03`.

## 3. Mathematical Formulation

With prior median magnitude $`m_{\vert r\vert ,t} = \text{median}(\vert r_{t-180:t-1}\vert )`$:

```math
S_t = \text{sign}(r_t) \in \{-1, +1\}, \qquad M_t = \begin{cases}+1 & |r_t| > m_{|r|,t},\\ -1 & |r_t| \le m_{|r|,t},\end{cases} \qquad z_t = \frac{M_t - S_t}{2} - i\,\frac{S_t + M_t}{2} \in \{1, i, -1, -i\}. \tag{1}
```

Exact pathwise **Hermitian lead-lag identities**:

```math
\operatorname{Re}(z_t \bar{z}_{t-1}) = \frac{1}{2}(S_t S_{t-1} + M_t M_{t-1}), \qquad \operatorname{Im}(z_t \bar{z}_{t-1}) = \frac{1}{2}(M_t S_{t-1} - S_t M_{t-1}). \tag{2}
```

Positive $`\operatorname{Im}(z_t \bar{z}_{t-1}) \gt 0`$ on `LARGE_UP_IMPULSE` confirms a quiet-to-impulse launch (`SMALL_UP_GRIND` $`\to`$ `LARGE_UP_IMPULSE`), while negative $`\operatorname{Im} \lt 0`$ warns of climax reversal.

Exact **Variance-Ratio identity** over $`W = 48`$ overlapping $`q = 6`$ blocks:

```math
\text{VR}_4(q) = \frac{1}{qW}\sum_{k} \left|\sum_{j=0}^{q-1} z_{k-j}\right|^2, \qquad \text{VR}_2(q) = \frac{1}{qW}\sum_{k} \left(\sum_{j=0}^{q-1} S_{k-j}\right)^2, \qquad \text{VR}_{\text{size}}(q) = 2\,\text{VR}_4(q) - \text{VR}_2(q) \equiv \frac{1}{qW}\sum_k\left(\sum_{j=0}^{q-1} M_{k-j}\right)^2. \tag{3}
```

Inverse-square climax pullback sizing multiplier (active when $`z_t = +1`$):

```math
m_{\text{climax},t} = \min\!\left(1.0,\; \left(\frac{m_{|r|,t}}{\max(|r_t|, \epsilon)}\right)^2\right). \tag{4}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`S_t, M_t`$ | `s_t`, `m_t` | Binary return sign and magnitude-above-median state |
| $`z_t`$ | `z_t` | Unit complex 4-state phase in $`\{1, i, -1, -i\}`$ |
| $`\operatorname{Re}, \operatorname{Im}(z_t \bar{z}_{t-1})`$ | `herm_re`, `herm_im` | Hermitian persistence and phase-rotation lead-lag |
| $`\text{VR}_4, \text{VR}_2, \text{VR}_{\text{size}}`$ | `vr_4`, `vr_2`, `vr_size` | 4-state, sign-only, and size-clustering variance ratios |
| $`m_{\text{climax},t}`$ | `climax_size_mult` | Inverse-square pullback damping factor |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Frøseth (2026) — *A Spectral Generalisation of the Variance Ratio*
2. Cont, R. (2001). "Empirical properties of asset returns: Stylized facts and statistical issues." *Quantitative Finance*, 1(2), 223–236 (volatility clustering vs. sign autocorrelation). DOI: `10.1080/713665670`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026selene,
  author      = {{Black Candle Research}},
  title       = {Selene: Black Candle M60 Complex 4-State Market Phase \& Inverse-Square Climax},
  institution = {Black Candle Research},
  number      = {BCR-WP-072},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m60-complex-4state-phase-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-071 Castor](./m6-cross-market-lead-lag-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-073 Automedon →](./mix-01-archetype-routing.md)
