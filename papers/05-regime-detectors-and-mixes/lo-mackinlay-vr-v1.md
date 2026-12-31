[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Sphinx.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/lo-mackinlay-vr-v1/)

# BCR-WP-065 · Sphinx

**Online Lo–MacKinlay Variance Ratio**

*Sphinx — The Variance-Ratio Random-Walk Riddler*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-065` |
| **Designation** | **Sphinx** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h default (window = 72 = 12d, q_horizon = 6 = 24h) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Sphinx.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/lo-mackinlay-vr-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`LoMacKinlayVRRegime` implements the exact unbiased overlapping multi-horizon **Lo & MacKinlay (1988) Variance Ratio** $`\text{VR}(W, q)`$ as a causal streaming detector. Under a random walk, $`\text{VR} = 1`$. Positive return serial correlation (persistent trending) pushes $`\text{VR} \gt 1 + \delta_{\text{VR}}`$ (`1.12`), while negative autocorrelation (mean-reverting range) pulls $`\text{VR} \lt 1 - \delta_{\text{VR}}`$ (`0.88`).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`LoMacKinlayVRConfig`)

- `_r1_buf`: `dequefloat` of strictly contiguous 1-bar log returns.
- **Defaults**: `window = 72`, `q_horizon = 6`, `delta_vr = 0.12`.
- Gap (`contiguous_prev = False`) clears `_r1_buf` so $`q`$-bar overlapping sums never bridge missing bars.

### 2.3 Regime Outputs & Protective-Exit Priority

- **Persistent Trend ($`\text{VR} \gt 1.12`$)**: `BULL` if cumulative drift $`\sum r_k \ge 0`$ (`p = (0.66, 0.09, 0.22, 0.03)`), else `BEAR` (`p = (0.09, 0.63, 0.21, 0.07)`).
- **Mean-Reverting Range ($`\text{VR} \lt 0.88`$)**: `RANGE` (`p = (0.18, 0.16, 0.64, 0.02)`), flag `mean_reverting_range = TRUE`.
- **Random-Walk Noise ($`\vert \text{VR} - 1\vert \le 0.12`$)**: `RANGE` (`p = (0.26, 0.22, 0.49, 0.03)`), flag `random_walk_noise = TRUE`; downstream `OrthogonalRegimeEnsemble` widens `deadband_mult` by `1.25x` to suppress fee-bleeding churn.
- **Protective-exit priority**: Non-blocking; feeds `vr_persistence` to `RegimePosterior` and `RegimeArchetypeRouter` (`RANGE_REVERSION` gate).

## 3. Mathematical Formulation

Given $`W = 72`$ contiguous 1-bar log returns $`r_1, \dots, r_W`$ and aggregation horizon $`q = 6`$, the Lo & MacKinlay (1988, eq. 12a–12b) unbiased estimators are:

```math
\hat{\mu} = \frac{1}{W} \sum_{k=1}^{W} r_k, \qquad \hat{\sigma}_a^2 = \frac{1}{W - 1} \sum_{k=1}^{W} (r_k - \hat{\mu})^2, \tag{1}
```

```math
R_k^{(q)} = \sum_{j=0}^{q-1} r_{k-j} \quad (k = q,\dots,W), \qquad m = q(W - q + 1)\!\left(1 - \frac{q}{W}\right), \tag{2}
```

```math
\hat{\sigma}_c^2 = \frac{1}{m} \sum_{k=q}^{W} \big(R_k^{(q)} - q\hat{\mu}\big)^2, \qquad \text{VR}(W, q) = \frac{\hat{\sigma}_c^2}{\hat{\sigma}_a^2}. \tag{3}
```

Homoscedastic asymptotic variance and $`z`$-statistic:

```math
\theta(W, q) = \frac{2(2q - 1)(q - 1)}{3 q W}, \qquad Z_{\text{VR}} = \frac{\text{VR}(W, q) - 1}{\sqrt{\theta(W, q)}}, \qquad \text{conf}_t = \text{clip}\!\left(\frac{|\text{VR} - 1|}{3\delta_{\text{VR}}},\; 0.15,\; 1.0\right). \tag{4}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`W, q`$ | `cfg.window`, `cfg.q_horizon` | Rolling return window (`72`) and multi-bar horizon (`6`) |
| $`\hat{\sigma}_a^2, \hat{\sigma}_c^2`$ | `sigma_a2`, `sigma_c2` | 1-bar and unbiased overlapping $`q`$-bar variance estimators |
| $`m`$ | `m_factor` | Finite-sample bias correction factor |
| $`\text{VR}(W,q), Z_{\text{VR}}`$ | `vr`, `vr_z` | Variance ratio and asymptotic random-walk test statistic |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. (`Review of Financial Studies`, DOI: `10.1093/rfs/1.1.41`)
2. Frøseth (2026) — *A Spectral Generalisation of the Variance Ratio: Eigenstructure of Long-Horizon Returns* (`arXiv:2607.03858`)
3. Chang, Lizardi & Shah (2022) — *Optimizing Returns Using the Hurst Exponent and Q-Learning on Momentum and Mean Reversion* (`arXiv:2205.11122`)
4. Lo, A. W., & MacKinlay, A. C. (1988). "Stock market prices do not follow random walks: Evidence from a simple specification test." *The Review of Financial Studies*, 1(1), 41–66. DOI: `10.1093/rfs/1.1.41`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026sphinx,
  author      = {{Black Candle Research}},
  title       = {Sphinx: Online Lo–MacKinlay Variance Ratio},
  institution = {Black Candle Research},
  number      = {BCR-WP-065},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/lo-mackinlay-vr-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-064 Dike](./law1-normative-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-066 Clotho →](./m1-ordered-integrals-v1.md)
