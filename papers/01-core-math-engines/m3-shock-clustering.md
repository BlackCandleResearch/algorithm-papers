[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Enceladus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m3-shock-clustering/)

# BCR-WP-010 · Enceladus

**Black Candle M3 — Székely–Rizzo U-Centered Shock Clustering (Z_M3)**

*Enceladus — The Seismic Shock-Cluster Detector*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-010` |
| **Designation** | **Enceladus** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | Trailing rolling window (42 bars / 7d in HarTiltM3Sizer; 30 bars in CausalRegimeModulator) |
| **Universe** | Any chronologically ordered timestamped return/shock sequence (n ≥ 5 or n ≥ 4) |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Enceladus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m3-shock-clustering/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Black Candle `M3` is an exact, distribution-free, permutation-standardized temporal clustering statistic $`Z_{M3}`$ built from the **Székely–Rizzo U-centered pairwise time-distance matrix** $`K`$. It answers a critical problem in Bitcoin trend following: *how to penalize multi-bar crash storms without penalizing isolated one-bar breakout launches*.

By **Theorem 1.2 (Exact Single-Spike Immunity)**, on any isolated single-bar jump $`g = c\mathbf{1} + \delta e_m`$, both the U-centered quadratic form $`Q = x^\top K x`$ and its exact permutation variance $`\operatorname{Var}_\pi(Q)`$ vanish identically, forcing $`Z_{M3} = 0.0`$. Furthermore, because the 1D pairwise distance $`D_{ij} = \vert t_i - t_j\vert`$ is separable in sorted time, Black Candle computes $`Q`$, $`\Vert K\Vert _F^2`$, and $`Z_{M3}`$ in **exact $`O(n)`$ time via prefix sums**—verified bit-for-bit against an explicit $`O(n^2)`$ dense matrix reference.

## 2. Algorithm Specification

### Inputs

- Sorted (or auto-sorted) finite timestamps $`(t_1, \dots, t_n)`$ with positive span.
- Corresponding finite shock responses $`(g_1, \dots, g_n)`$:
- In `HarTiltM3Sizer`: trade-clock normalized open-to-close shocks $`g_j = \vert \ln(C_j / O_j)\vert / \sqrt{k_j - 1}`$ when trade count $`k_j \ge 2`$ (fallback: $`\vert \ln(C_j/C_{j-1})\vert`$).
- In `CausalRegimeModulator`: downside-tilted trade-clock shocks $`(\vert \ln(C_j/O_j)\vert /\sqrt{k_j - 1})\cdot(1.5\,\mathbf{1}_{r_j\lt 0} + 0.5\,\mathbf{1}_{r_j\ge 0})`$ (fallback: $`\sqrt{r_{-,j}^2 + 0.25 r_j^2}`$).

### Step-by-Step Rules

1. Reject degenerate inputs ($`n \lt 5`$ in sizer / $`n \lt 4`$ in modulator, non-finite values, zero time span, or zero response norm) by returning `0.0`.
2. Affine-normalize timestamps $`t_i \leftarrow (t_i - t_1)/\text{scale}_t`$ and center/unit-normalize responses $`x = (g - \bar{g}\mathbf{1}) / \Vert g - \bar{g}\mathbf{1}\Vert _2`$ so $`\sum_i x_i = 0`$ and $`\sum_i x_i^2 = 1`$.
3. Evaluate the exact factored permutation 4th-moment term $`\text{spike\_gap} = (n^2 - 3n + 3) - n(n-1)\sum_i x_i^4`$. If $`\text{spike\_gap} \le 10^{-12}`$ (exact single-bar spike or near-degenerate), return `0.0`.
4. Compute row distance sums $`a_i = \sum_j \vert t_i - t_j\vert`$, grand sum $`A = \sum_i a_i`$, $`x^\top D x`$, $`Q = x^\top K x`$, and $`\Vert K\Vert _F^2`$ in a single $`O(n)`$ prefix-sum pass.
5. Return $`Z_{M3} = -Q / \sqrt{2 \Vert K\Vert _F^2 m_4}`$ (positive values indicate large shocks clustered closely in time; negative values indicate dispersed shocks).

### Invariants

- **Affine Time Invariance:** Identical under $`t_i \mapsto a t_i + b`$ for any $`a \gt 0, b \in \mathbb{R}`$.
- **Positive Affine Response Invariance:** Identical under $`g_i \mapsto \alpha g_i + \beta`$ for any $`\alpha \gt 0, \beta \in \mathbb{R}`$.
- **Exact Single-Spike Immunity:** $`Z_{M3} \equiv 0.0`$ for any $`g = c\mathbf{1} + \delta e_m`$.
- **$`O(n)`$ vs $`O(n^2)`$ Parity:** `compute_m3_shock_clustering_linear` matches `compute_m3_shock_clustering_dense_reference` to floating-point precision.

## 3. Mathematical Formulation

Let $`D_{ij} = \vert t_i - t_j\vert`$, row sums $`a_i = \sum_{j=1}^n D_{ij}`$, and $`A = \sum_{i=1}^n a_i`$. The **Székely–Rizzo U-centered distance matrix** $`K \in \mathbb{R}^{n \times n}`$ has zero diagonal ($`K_{ii} = 0`$) and off-diagonal entries ($`i \ne j`$):

```math
K_{ij} = D_{ij} - \frac{a_i + a_j}{n - 2} + \frac{A}{(n - 1)(n - 2)} \tag{1}
```

For centered unit-norm shocks $`x \in \mathbb{R}^n`$ ($`\mathbf{1}^\top x = 0`$, $`\Vert x\Vert _2 = 1`$), the U-centered quadratic form simplifies directly to:

```math
Q = x^\top K x = x^\top D x + \frac{2}{n - 2}\sum_{i=1}^n a_i x_i^2 - \frac{A}{(n - 1)(n - 2)} \tag{2}
```

With sorted normalized times $`t_1 \le \dots \le t_n`$, the $`O(n)`$ prefix-sum identities are:

```math
a_i = (2i - n - 2) t_i - 2\sum_{j < i} t_j + \sum_{j=1}^n t_j \quad (\text{0-indexed } i) \tag{3}
```

```math
x^\top D x = 2 \sum_{i=1}^n x_i \left(t_i \sum_{j < i} x_j - \sum_{j < i} t_j x_j\right) \tag{4}
```

```math
\|K\|_F^2 = 2n \sum_{i=1}^n (t_i - \bar{t})^2 - \frac{2}{n - 2}\sum_{i=1}^n a_i^2 + \frac{A^2}{(n - 1)(n - 2)} \tag{5}
```

Under uniform random permutations $`\pi \in S_n`$, $`\mathbb{E}_\pi[Q] = 0`$ and the exact variance is:

```math
\operatorname{Var}_\pi(Q) = 2 \|K\|_F^2 \, m_4, \qquad m_4 = \frac{(n^2 - 3n + 3) - n(n - 1)\sum_{i=1}^n x_i^4}{n(n - 1)(n - 2)(n - 3)} \tag{6}
```

```math
Z_{M3} = -\frac{x^\top K x}{\sqrt{2 \|K\|_F^2 \, m_4}} \tag{7}
```

*(Proof of Theorem 1.2: For a single spike $`g = c\mathbf{1} + \delta e_m`$, $`x_m = \sqrt{(n-1)/n}`$ and $`x_{j \ne m} = -1/\sqrt{n(n-1)}`$, whence $`\sum x_i^4 = \frac{(n-1)^3 + 1}{n^2(n-1)} = \frac{n^2 - 3n + 3}{n(n-1)}`$, so the numerator of $`m_4`$ vanishes identically.)*

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`K_{ij}`$ | U-centered pairwise time-distance kernel ($`K_{ii}=0`$) |
| $`x_i`$ | Centered unit-norm shock vector ($`\sum x_i=0, \sum x_i^2=1`$) |
| $`a_i, A`$ | Row sums and grand sum of $ |
| $`b = \sum x_i^4`$ | Fourth-power concentration of shocks |
| $`m_4`$ | Exact permutation 4th-moment factor |
| $`Z_{M3}`$ | Negated standardized clustering statistic ($`\gt 0`$ = clustered) |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Core Coordinate (embedded in HarTiltM3Sizer & CausalRegimeModulator; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Dakos, V., et al. (2012). *Methods for Detecting Early Warnings of Critical Transitions in Time Series*
2. Frick, K., Munk, A., & Sieling, H. (2014). *Multiscale Change Point Inference*
3. Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015). *Hawkes Processes in Finance*
4. Székely, G. J., & Rizzo, M. L. (2014). *Partial Distance Correlation with Methods for Dissimilarities*. Annals of Statistics, 42(6), 2382–2412. DOI: `10.1214/14-AOS1255`.
5. Székely, G. J., Rizzo, M. L., & Bakirov, N. K. (2007). *Measuring and Testing Dependence by Correlation of Distances*. Annals of Statistics, 35(6), 2769–2794. DOI: `10.1214/009053607000000505`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026enceladus,
  author      = {{Black Candle Research}},
  title       = {Enceladus: Black Candle M3 — Székely–Rizzo U-Centered Shock Clustering (Z_M3)},
  institution = {Black Candle Research},
  number      = {BCR-WP-010},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m3-shock-clustering/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-009 Hephaestus](./m125-staged-convexity-buyer.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-011 Hermes →](./microstructure-router-and-hawkes.md)
