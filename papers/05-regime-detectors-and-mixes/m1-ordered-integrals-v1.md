[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Clotho.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m1-ordered-integrals-v1/)

# BCR-WP-066 · Clotho

**Black Candle M1 O(n) Antisymmetric Ordered Integrals**

*Clotho — The Spinner of Ordered Path Integrals*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-066` |
| **Designation** | **Clotho** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1h streaming (window = 24 bars) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Clotho.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m1-ordered-integrals-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`M1OrderedIntegrals` computes four causal **level-2 path-signature / Lévy-area order statistics** $`(T, L, D, S)`$ in exact $`O(n)`$ time via prefix-sum evaluation of the antisymmetric bilinear functional $`B(a, b) = \sum_{i \lt j} (a_i b_j - b_i a_j)`$. By comparing the temporal ordering of normalized trade-count activity $`m`$, squared intrabar log-return energy $`e`$, and volume $`v`$, it detects whether trading activity leads price energy ($`T`$), residual volume–energy circulation ($`L`$), jump/liquidity-vacuum Bhattacharyya dislocation ($`D`$), and downside liquidation cascade sequencing ($`S`$).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `open`, `close`, `volume`, `trades`, `contiguous_prev`). Uses intrabar log return $`r_i = \ln(C_i / O_i)`$ (`Black Candle 63-Control-math-20261215/notes/derivation.md:18`) and adjusted trade count $`k_i = \max(\text{trades}_i - 1, 0)`$.

### 2.2 State Variables & Config Defaults (`M1OrderedIntegralsConfig`)

- `_rets`, `_vols_rel`, `_trades_adj` (`deque(maxlen=24)`).
- **Defaults**: `window = 24`, `cascade_s_threshold = 0.12`, `dislocation_d_threshold = 0.18`.
- Gap (`contiguous_prev = False`) clears all three windows.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH` (Vacuum Cascade)**: $`S \gt 0.12 \land \sum r_i \lt 0 \land D \gt 0.18`$ $`\Rightarrow`$ `p = (0.04, 0.28, 0.08, 0.60)`, `score = -1.0`.
- **`BEAR` (Downside Cascade)**: $`S \gt 0.12 \land \sum r_i \lt 0`$ $`\Rightarrow`$ `p = (0.08, 0.58, 0.20, 0.14)`, `score = -0.65`.
- **`BULL` (Activity-Led Upside)**: $`T \gt 0.05 \land S \lt 0 \land \sum r_i \gt 0`$ $`\Rightarrow`$ `p = (0.64, 0.08, 0.26, 0.02)`.
- **`RANGE`**: Otherwise $`\Rightarrow`$ `p = (0.26, 0.22, 0.48, 0.04)`.
- **Protective-exit priority**: Non-blocking cascade/dislocation detector inside `C3_PHASE_GEOMETRY`.

## 3. Mathematical Formulation

Over the contiguous $`n = 24`$ bar window, define probability-simplex weights ($`m_i, e_i, v_i \ge 0`$, each summing to 1, defaulting to $`1/n`$ if denominator $`\le \epsilon`$):

```math
m_i = \frac{\max(\text{trades}_i - 1, 0)}{\sum_j \max(\text{trades}_j - 1, 0)}, \qquad e_i = \frac{r_i^2}{\sum_j r_j^2}, \qquad v_i = \frac{V_i}{\sum_j V_j}, \qquad r_i = \ln\!\left(\frac{C_i}{O_i}\right). \tag{1}
```

Exact $`O(n)`$ antisymmetric bilinear functional (provably equal to the $`O(n^2)`$ double sum):

```math
B(a, b) = \sum_{0 \le i < j < n} (a_i b_j - b_i a_j) = \sum_{j=0}^{n-1} \left(\Big(\sum_{i < j} a_i\Big) b_j - \Big(\sum_{i < j} b_i\Big) a_j\right) \in [-1, 1]. \tag{2}
```

The four `M1` ordered-integral statistics are:

```math
T = B(m, e), \qquad L = B(e - m, v - m), \qquad D = \left(1 - \sum_{i=0}^{n-1}\sqrt{e_i m_i}\right) - \left(1 - \sqrt{\frac{2}{\pi}}\right), \qquad S = -B\!\big(m,\, \operatorname{sign}(r)\odot e\big). \tag{3}
```

Here standardized notional - \sqrt{2/\pi} \approx 0.2021$ is the exact Gaussian-diffusion Bhattacharyya baseline, so $`D \gt 0`$ measures excess jump/liquidity-vacuum dislocation. Confidence is $`\text{clip}(3.5\vert S\vert + \max(0, D), 0.15, 1.0)`$.

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`B(a, b)`$ | `compute_antisymmetric_bilinear_linear` | $`O(n)`$ Lévy-area / ordered-integral bilinear form |
| $`T`$ | `t_lead` | Activity-leads-energy order statistic $`B(m, e)`$ |
| $`L`$ | `l_circ` | Closed-polygon residual circulation $`B(e-m, v-m)`$ |
| $`D`$ | `d_disloc` | Excess Bhattacharyya jump/vacuum dislocation over Gaussian baseline |
| $`S`$ | `s_down_seq` | Downside energy sequencing cascade statistic |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Morbelli, Karbach & Derksen (2026) — *Signature-Based Optimal Execution for Statistical Arbitrage with Path-Dependent Signals* (`arXiv:2606.31387`)
2. Bouchaud et al. (2004) — *Fluctuations and Response in Financial Markets* (`Quantitative Finance`, DOI: `10.1080/14697680400000022`)
3. Lyons, T., Caruana, M., & Lévy, T. (2007). *Differential Equations Driven by Rough Paths*. Springer (iterated path signatures & signed Lévy area).
4. Bhattacharyya, A. (1943). "On a measure of divergence between two statistical populations defined by their probability distributions." *Bulletin of the Calcutta Mathematical Society*, 35, 99–109.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026clotho,
  author      = {{Black Candle Research}},
  title       = {Clotho: Black Candle M1 O(n) Antisymmetric Ordered Integrals},
  institution = {Black Candle Research},
  number      = {BCR-WP-066},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m1-ordered-integrals-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-065 Sphinx](./lo-mackinlay-vr-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-067 Typhon →](./m106-retained-shock-bocpd-v1.md)
