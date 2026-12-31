[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Proteus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/causal-regime-modulator/)

# BCR-WP-005 · Proteus

**CausalRegimeModulator — Law V Continuous Risk & Execution Modulator**

*Proteus — The Shape-Shifting Stress Modulator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-005` |
| **Designation** | **Proteus** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | Streaming bar-by-bar on any completed UTC bar clock (4h or 1d; warmup 10 bars) |
| **Universe** | Single-asset BTC/crypto spot or BTC anchor driving multi-asset rotation (bellman_wedge_multi_asset) |
| **Formal Equations** | 8 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Proteus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/causal-regime-modulator/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`CausalRegimeModulator` operationalizes **Law V** of Black Candle's strategy architecture: *never impose discrete 0/1 regime veto cliffs on trend entries (which historically forfeited violent post-crash bull launches such as Oct 2020 and Jan 2023); instead modulate risk, rebalancing deadbands, stop widths, and passive execution lifetimes continuously via bounded positive multipliers*.

It fuses three dimensionless, strictly causal, scale-invariant coordinates into an exponentially smoothed stress logit $`\tilde{\eta}_t`$ and stress probability $`p_{\text{stress}}(t) \in (0, 1)`$:

1. Fast-to-slow EWMA log-volatility ratio $`x_{\text{vol}}(t)`$,
2. Downside semivolatility asymmetry $`x_{\text{down}}(t) \in [-1, +1]`$ coupled via an **upside-launch immunity interaction** $`x_{\text{vol}}(t)(1 + x_{\text{down}}(t))`$ (which vanishes when volatility is upside-driven, $`x_{\text{down}} \to -1`$), and
3. Black Candle `M3` shock clustering $`Z_{M3}(t)`$ (which vanishes identically on isolated one-bar breakout spikes).

## 2. Algorithm Specification

### Inputs

- Completed bar stream `(bar_close_ts, open_px, high_px, low_px, close_px, trade_count)` with strictly increasing `bar_close_ts`.

### Step-by-Step Rules

1. Update EWMA total variance $`v_{\text{fast}}`$ (half-life `5` bars), slow variance $`v_{\text{slow}}`$ (half-life `60` bars), and fast downside semivariance $`v_{\text{down}}`$ (half-life `5` bars) on contiguous log returns $`r_t = \ln(C_t / C_{t-1})`$.
2. Append downside-weighted trade-clock shock `shock_val` to the rolling 30-bar `M3` buffer; compute $`Z_{M3}(t)`$ once $`\ge 8`$ samples exist.
3. During warmup (`bars_seen < 10`), emit neutral multipliers `(1.0, 1.0, 1.0, 1.0)` with baseline prior $`p_0 = \sigma(\beta_0)`$.
4. Combine coordinates into `raw_eta` clipped to `[-12, +12]`, smooth with $`\alpha_\eta = 0.35`$, and map $`p_{\text{stress}}(t) = (1 + e^{-\tilde{\eta}_t})^{-1}`$.
5. Emit four strictly bounded multipliers:
6. `size_mult` $`\in [0.45, 1.00]`$ (never `0.0` — Law V hard invariant!)
7. `deadband_mult` $`\in [1.00, 2.50]`$ (widens Bellman no-trade bands in stress)
8. `stop_width_mult` $`\in [1.00, 1.30]`$ (widens initial stop buffers slightly to avoid crash-wick stop hunts)
9. `passive_ttl_mult` $`\in [0.25, 1.00]`$ (shortens passive maker TTL under stress)

### Invariants

- `__post_init__` rejects `min_size_mult <= 0` (`ValueError`: Law V forbids 0/1 veto cliffs).
- Strict monotonic timestamp enforcement (`bar_close_ts <= _prev_ts` raises `ValueError`).
- Full restart durability via `to_checkpoint_dict` / `from_checkpoint_dict`.

## 3. Mathematical Formulation

**EWMA Variance & Downside Semivariance Dynamics:**

```math
\lambda_f = 1 - 2^{-1/5}, \qquad \lambda_s = 1 - 2^{-1/60}, \qquad r_{-,t} = \min(r_t, 0) \tag{1}
```

```math
v_{\text{fast},t} = (1 - \lambda_f) v_{\text{fast},t-1} + \lambda_f r_t^2, \qquad v_{\text{slow},t} = (1 - \lambda_s) v_{\text{slow},t-1} + \lambda_s r_t^2 \tag{2}
```

```math
v_{\text{down},t} = (1 - \lambda_f) v_{\text{down},t-1} + \lambda_f r_{-,t}^2 \tag{3}
```

**Three Dimensionless Stress Coordinates:**

```math
x_{\text{vol}}(t) = \frac{1}{2}\ln\!\left(\frac{v_{\text{fast},t} + \varepsilon}{v_{\text{slow},t} + \varepsilon}\right), \qquad P_{\text{down}}(t) = \operatorname{clip}\!\left(\frac{v_{\text{down},t} + 0.5\varepsilon}{v_{\text{fast},t} + \varepsilon},\; 0,\; 1\right) \tag{4}
```

```math
x_{\text{down}}(t) = 2\bigl(P_{\text{down}}(t) - 0.5\bigr) \in [-1, +1] \tag{5}
```

**Smoothed Stress Logit & Bounded Law V Multipliers:**

```math
\eta_t = \operatorname{clip}\!\left(\beta_0 + \beta_1 x_{\text{vol}}(t)\bigl(1 + x_{\text{down}}(t)\bigr) + \beta_2 x_{\text{down}}(t) + \beta_3 \operatorname{clip}\!\left(\frac{Z_{M3}(t)}{3},\; -1,\; 2\right),\; -12,\; 12\right) \tag{6}
```

```math
\tilde{\eta}_t = 0.65\,\tilde{\eta}_{t-1} + 0.35\,\eta_t, \qquad p_{\text{stress}}(t) = \frac{1}{1 + e^{-\tilde{\eta}_t}} \tag{7}
```

```math
\begin{aligned}
m_{\text{size}}(t) &= 1 - 0.55\,p_{\text{stress}}(t)^{1.25} \in [0.45, 1.00] \\ 
m_{\text{band}}(t) &= 1 + 1.50\,p_{\text{stress}}(t) \in [1.00, 2.50] \\ 
m_{\text{stop}}(t) &= 1 + 0.30\,p_{\text{stress}}(t) \in [1.00, 1.30] \\ 
m_{\text{ttl}}(t)  &= 1 - 0.75\,p_{\text{stress}}(t) \in [0.25, 1.00]
\end{aligned} \tag{8}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`x_{\text{vol}}(t)`$ | Log-ratio of fast (5-bar) to slow (60-bar) EWMA vol |
| $`x_{\text{down}}(t)`$ | Centered downside variance share in $`[-1, +1]`$ |
| $`Z_{M3}(t)`$ | Trailing 30-bar Black Candle M3 clustering statistic |
| $`p_{\text{stress}}(t)`$ | Smoothed causal stress probability in $`(0, 1)`$ |
| $`m_{\text{size}}, m_{\text{band}}, m_{\text{stop}}, m_{\text{ttl}}`$ | Continuous Law V sizing, deadband, stop, and TTL multipliers |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Core Engine (all directional & multi-asset Phase 2 presets; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Gama, J., Žliobaitė, I., Bifet, A., Pechenizkiy, M., & Bouchachia, A. (2014). *A Survey on Concept Drift Adaptation*
2. Dakos, V., et al. (2012). *Methods for Detecting Early Warnings of Critical Transitions in Time Series*
3. Moreira, A., & Muir, T. (2017). *Volatility-Managed Portfolios*
4. RiskMetrics Group (1996). *RiskMetrics — Technical Document* (4th ed., EWMA variance estimation).
5. Patton, A. J., & Sheppard, K. (2015). *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility*. Review of Economics and Statistics, 97(3), 683–697. DOI: `10.1162/REST_a_00503`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026proteus,
  author      = {{Black Candle Research}},
  title       = {Proteus: CausalRegimeModulator — Law V Continuous Risk \& Execution Modulator},
  institution = {Black Candle Research},
  number      = {BCR-WP-005},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/causal-regime-modulator/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-004 Phoenix](./c2c-reentry-state-machine.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-006 Daedalus →](./execution-643-policies.md)
