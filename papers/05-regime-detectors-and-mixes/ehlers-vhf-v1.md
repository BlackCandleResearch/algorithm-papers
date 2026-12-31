[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Pegasus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/ehlers-vhf-v1/)

# BCR-WP-053 · Pegasus

**Ehlers Vertical Horizontal Filter + Volatility Switch CDF**

*Pegasus — The Vertical-Horizontal Flight Classifier*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-053` |
| **Designation** | **Pegasus** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (vhf_window = 28, vol_cdf_window = 60) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Pegasus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/ehlers-vhf-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`EhlersVHFRegime` combines the **Vertical Horizontal Filter (VHF)** — comparing the rolling close-to-close envelope span against cumulative 1-bar path length — with a causal **empirical CDF volatility switch** over normalized true range $`\text{TR}_t / C_t`$. High VHF with positive net displacement identifies trending advances (`BULL`), high VHF with negative displacement and $`\gt 95\text{th}`$-percentile true range escalates to `CRASH`, and low VHF flags congested ranges (`RANGE`).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `high`, `low`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`EhlersVHFConfig`)

- `_closes_rel` (`deque(maxlen=29)`), `_tr_pct_hist` (`deque(maxlen=60)`).
- **Defaults**: `vhf_window = 28`, `vol_cdf_window = 60`, `trend_threshold = 0.36`, `range_threshold = 0.28`.
- Gap (`contiguous_prev = False`) clears `_closes_rel` and uses intrabar $`h_t - l_t`$ for true range.

### 2.3 Regime Outputs & Protective-Exit Priority

- **Trending ($`\text{VHF}_t \ge 0.36`$)**:
- Net move $`\ge 0 \Rightarrow`$ `BULL` (`p = (0.66, 0.08, 0.24, 0.02)`).
- Net move $`\lt 0`$ and $`\text{CDF}_{\text{TR},t} \gt 0.95 \Rightarrow`$ `CRASH` (`p = (0.05, 0.42, 0.13, 0.40)`).
- Net move $`\lt 0`$ otherwise $`\Rightarrow`$ `BEAR` (`p = (0.08, 0.64, 0.22, 0.06)`).
- **Congested Range ($`\text{VHF}_t \le 0.28`$)**: `RANGE` (`p = (0.19, 0.17, 0.62, 0.02)`).
- **Transition Zone ($`0.28 \lt \text{VHF}_t \lt 0.36`$)**: `RANGE` (`p = (0.30, 0.22, 0.45, 0.03)`).
- **Protective-exit priority**: Non-blocking sensor vote inside `C2_EFFICIENCY`.

## 3. Mathematical Formulation

Over $`N = 28`$ bars ($`N+1`$ contiguous closes $`c_{t-N}, \dots, c_t`$):

```math
\text{VHF}_t = \text{clip}\!\left(\frac{\max_{j=0,\dots,N-1} c_{t-j} - \min_{j=0,\dots,N-1} c_{t-j}}{\sum_{j=0}^{N-1} |c_{t-j} - c_{t-j-1}|},\; 0,\; 1\right). \tag{1}
```

Normalized true range and causal 60-bar volatility switch CDF:

```math
\text{tr\%}_t = \frac{\max(h_t - l_t, |h_t - c_{t-1}|, |l_t - c_{t-1}|)}{c_t}, \qquad F_{\text{vol},t} = \frac{1}{|W_t|} \sum_{v \in W_t} \mathbf{1}(v \le \text{tr\%}_t), \tag{2}
```

with confidence $`\text{clip}(\vert \text{VHF}_t - 0.32\vert /0.25, 0.15, 1.0)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\text{VHF}_t`$ | `vhf` | Vertical Horizontal Filter efficiency ratio in $`[0, 1]`$ |
| $`\text{tr\%}_t`$ | `tr_pct` | Close-normalized True Range |
| $`F_{\text{vol},t}`$ | `vol_cdf` | Causal empirical CDF rank of $`\text{tr\%}_t`$ over last 60 bars |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Lo, Mamaysky & Wang (2000) — *Foundations of Technical Analysis*
2. Bruder, Dao, Richard & Roncalli (2011) — *Trend Filtering Methods for Momentum Strategies*
3. White, A. (1991). "The Vertical Horizontal Filter." *Futures Magazine* (Aug 1991).
4. Ehlers, J. F. (2001). *Rocket Science for Traders: Digital Signal Processing Applications*. Wiley.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pegasus,
  author      = {{Black Candle Research}},
  title       = {Pegasus: Ehlers Vertical Horizontal Filter + Volatility Switch CDF},
  institution = {Black Candle Research},
  number      = {BCR-WP-053},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/ehlers-vhf-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-052 Argus](./00-orthogonal-regime-ensemble.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-054 Aether →](./ema200-context-v1.md)
