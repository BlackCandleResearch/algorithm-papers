[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hephaestus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m125-staged-convexity-buyer/)

# BCR-WP-009 · Hephaestus

**StagedConvexityBuyer + Black Candle M125 Adversarial Certificate & F2 Reclaim**

*Hephaestus — The Two-Stage Forger of Entries*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-009` |
| **Designation** | **Hephaestus** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | 4h completed UTC candles (14,400 s), optional 1d trend alignment |
| **Universe** | Single-asset spot (BTC/USD, ETH/USD, Kraken majors); 100% scale-invariant |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hephaestus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m125-staged-convexity-buyer/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`StagedConvexityBuyer` (Phase 1.5A Algorithm 2) solves the core dilemma of Bitcoin breakout filtering (**Law II / Theorem 2.1**): binary entry vetoes risk skipping one of the top-3 bull-cycle episodes that drive multi-year convexity, whereas blind full-size entries absorb full whipsaw cost on noisy breakouts.

Instead of vetoing breakouts, `StagedConvexityBuyer` splits uncertified breakouts into **two tranches**:

1. **Core Convexity Tranche ($`\alpha_1 = 65\%`$):** Enters unconditionally on every valid breakout (`P150` or `F1-04`), preserving 100% participation in tail bull runs.
2. **Black Candle `M125` One-Bar Adversarial Certificate (`g_min`):** Computes an anchored multi-scale linear trend score over horizons $`k \in \{12, 36, 72\}`$ normalized by a strictly disjoint pre-window RMS volatility $`s_{\text{pre}}(t)`$, together with its exact **worst-case single-candle perturbation lower bound** $`g_{\min}(t)`$ across the OHLC envelope $`[L_i, H_i]`$.
3. **Immediate Full Conviction (`100%`) vs. `F2` Shallow Reclaim Add ($`\alpha_2 = 35\%`$):** If `ER36`, `ER72`, `A_36`, and `g_min` clear cost-adjusted hurdles at $`t_0`$, the buyer enters `100%` in one consolidated order. Otherwise it enters `65%` and monitors bars $`t \in [t_0+1, t_0+6]`$ for a certified **`F2` Fast Shallow Reclaim** (or delayed strong `M125` expansion).
4. **Fee-Aware Consolidation (`fee_aware_max_staged_bps`):** Above `25 bps` effective entry fee, staging automatically collapses to `single_tranche` to prevent double-ticket friction.

## 2. Algorithm Specification

### Inputs

- `bars: CausalOHLCVT` (`4h` completed candles; minimum `2 * L_m + 2 = 146` bars for `M125`, `180` for `P150`).
- Optional `bars_1d: CausalOHLCVT`, `round_trip_log_cost`, `effective_fee_bps`.

### Step-by-Step Rules

1. **Effective Mode Resolution:** If `fee_aware_max_staged_bps` is set and `effective_fee_bps > fee_aware_max_staged_bps`, collapse `staged_m125` → `single_tranche`.
2. **Ordinary Exit Precedence:** If `in_position` and `ordinary_exit[t]`, immediately emit `EXIT_ALL`.
3. **Disjoint Pre-Window `M125` Weights:** For bar $`t`$, compute $`s_{\text{pre}}(t) = \text{RMS}(r[t - 2L_M : t - L_M])`$ strictly disjoint from $`[t - L_M, t]`$ so $`\beta`$ cannot be manipulated by any bar inside the scored window; construct exact zero-sum weights $`\sum \beta_i = 0`$ across horizons `(12, 36, 72)`.
4. **Immediate Full Certification (`quality_certified_at`):** Certify `ENTER_FULL (1.0)` at $`t_0`$ iff $`\text{ER}_{36} \ge 0.25`$, $`\text{ER}_{72} \ge 0.18`$, $`A_{36} \ge 0.10`$, and $`g_{\min}(t_0) \ge 0.75 + 0.5\,\kappa_{\text{rt}} / (\sqrt{36}\,s_{\text{pre}})`$. Otherwise emit `ENTER_CORE (0.65)` and arm pending Tranche-2 with frozen $`(R_0, a_0)`$.
5. **Tranche-2 Confirmation (`evaluate_f2_reclaim` on $`1 \le k = t - t_0 \le 6`$):**
6. **Fail episode:** if $`C_t \lt R_0 - 0.50 a_0`$ or $`k \gt 6`$.
7. **Path A (Shallow Retest):** $`L_t \le R_0 + 0.25 a_0`$ and $`C_t \ge R_0`$, with $`F_2 \ge 0.05`$ and $`g_{\min}(t) \ge 0.15`$.
8. **Path B (Delayed Expansion):** $`g_{\min}(t) \ge 0.75`$, $`\text{ER}_{36} \ge 0.25`$, $`A_{36} \ge 0.10`$, and $`C_t \ge R_0 + 0.50 a_0`$.

### Invariants

- **Exact Price-Scale Invariance:** $`\sum_{i=0}^{L_M} \beta_i = 0`$ (enforced to last bit via `beta[-1] -= fsum(beta)`), so shifting log prices by any constant $`p_i \mapsto p_i + c`$ leaves $`g`$ and $`g_{\min}`$ invariant.
- **Disjoint Scale Invariance:** $`s_{\text{pre}}(t)`$ uses only $`[t - 2L_M, t - L_M - 1]`$, guaranteeing zero self-influence from the scored window $`[t - L_M, t]`$.

## 3. Mathematical Formulation

**Anchored Multi-Scale Linear Trend Functional:** For window length $`L_M = 72`$ and horizon set $`\mathcal{H} = \{12, 36, 72\}`$ ($`\vert \mathcal{H}\vert = 3`$), let $`p_j = \ln C_j`$ and pre-window RMS return $`s_{\text{pre}}(t) = \sqrt{\frac{1}{L_M}\sum_{j=t-2L_M}^{t-L_M-1} r_j^2}`$. With $`\gamma_k = \frac{1}{\vert \mathcal{H}\vert \sqrt{k}\,s_{\text{pre}}(t)}`$:

```math
g(t) = \sum_{i=0}^{L_M} \beta_i \, p_{t - L_M + i} = \sum_{k \in \mathcal{H}} \gamma_k \left(p_t - \frac{1}{k}\sum_{j=1}^{k} p_{t-j}\right), \qquad \sum_{i=0}^{L_M} \beta_i = 0 \tag{1}
```

**Black Candle `M125` Exact One-Bar Adversarial Certificate (Theorem 2.2):** Let $`l_i = \ln(L_i / C_i) \le 0`$ and $`h_i = \ln(H_i / C_i) \ge 0`$ denote the intrabar log-wick deviations at window offset $`i \in \{0, \dots, L_M\}`$. Under any adversarial single-bar perturbation $`\tilde{p}_i \in [\ln L_i, \ln H_i]`$:

```math
g_{\min}(t) = g(t) + \min_{0 \le i \le L_M} \min\!\left(\beta_i l_i,\; \beta_i h_i\right), \qquad g_{\max}(t) = g(t) + \max_{0 \le i \le L_M} \max\!\left(\beta_i l_i,\; \beta_i h_i\right) \tag{2}
```

**Cost-Adjusted Immediate Certification Hurdle:**

```math
g_{\min}(t_0) \ge 0.75 + 0.5 \cdot \frac{\kappa_{\text{rt}}}{\sqrt{36}\,s_{\text{pre}}(t_0)} \tag{3}
```

**`F2` Fast Shallow Reclaim Score ($`k = t - t_0 \in \{1, \dots, 6\}`$):**

```math
F_2(t) = e^{-k / 3}\left(\frac{C_t - R_0}{a_0} - \frac{\max\!\left(0,\; R_0 - \min_{t_0 < j \le t} L_j\right)}{a_0}\right) \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`p_j, l_i, h_i`$ | Log close and intrabar log low/high deviations |
| $`s_{\text{pre}}(t)`$ | Disjoint pre-window return RMS |
| $`\beta_i`$ | Zero-sum multi-scale anchored linear weights |
| $`g(t), g_{\min}(t)`$ | Nominal score and exact 1-bar worst-case lower bound |
| $`R_0, a_0`$ | Entry-bar reference resistance and lagged Wilder `ATR14` |
| $`F_2(t)`$ | Exponentially time-decayed reclaim-minus-penetration score |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Core Engine & Optional Meta-Bot meta_f2 Confirmation (LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Wood, K., Roberts, S., & Zohren, S. (2021). *Slow Momentum with Fast Reversion*
2. Daniel, K., & Moskowitz, T. J. (2016). *Momentum Crashes*
3. Garlappi, L., Uppal, R., & Wang, T. (2007). *Portfolio Selection with Parameter and Model Uncertainty: A Multi-Prior Approach*
4. Kaufman, P. J. (1995). *Smarter Trading*. McGraw-Hill.
5. Ben-Tal, A., El Ghaoui, L., & Nemirovski, A. (2009). *Robust Optimization*. Princeton University Press.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hephaestus,
  author      = {{Black Candle Research}},
  title       = {Hephaestus: StagedConvexityBuyer + Black Candle M125 Adversarial Certificate \& F2 Reclaim},
  institution = {Black Candle Research},
  number      = {BCR-WP-009},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m125-staged-convexity-buyer/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-008 Themis](./har-tilt-m3-sizer.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-010 Enceladus →](./m3-shock-clustering.md)
