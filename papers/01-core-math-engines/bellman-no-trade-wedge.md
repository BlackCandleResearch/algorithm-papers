[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Terminus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bellman-no-trade-wedge/)

# BCR-WP-003 · Terminus

**BellmanWedgeAllocator — HJB Cube-Root No-Trade Band & Multi-Asset Rotation**

*Terminus — The Boundary Stone of the No-Trade Wedge*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-003` |
| **Designation** | **Terminus** |
| **Series** | [01 · Core Mathematical Engines](./README.md) |
| **Decision Clock** | 4h multi-asset panel (bellman_wedge_multi_asset) and 1d fractional target deadband (daily_target_asymmetric_guard, fixed-allocation_v2, net-pnl_v2, Meta-Bot Gate 5) |
| **Universe** | 6 Kraken liquid majors (BTC/USD, ETH/USD, XRP/USD, LINK/USD, ADA/USD, SOL/USD) or single-asset spot |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Terminus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bellman-no-trade-wedge/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`BellmanWedgeAllocator` (Phase 1.5A Algorithm 3) eliminates transaction-cost churn under proportional fees (`25–80 bps`) using the exact **Shreve–Soner / Davis–Norman cubic-root Hamilton–Jacobi–Bellman (HJB) no-trade region**. Instead of trading on every tiny mark-to-market drift or signal fluctuation, each asset weight $`w_i`$ stays untouched while inside $`[w_i^{\text{unc},*} - \delta_i,\; w_i^{\text{unc},*} + \delta_i]`$ and **reflects onto the nearest boundary** only when outside the band.

In multi-asset mode, `BellmanWedgeAllocator` computes strictly causal ridge-regularized correlation matrices ($`\Sigma_{\text{reg}}`$ via pure-Python Cholesky / Jacobi eigensolver), scores each listed asset by efficiency-weighted momentum + EMA distance, applies **crowding-adjusted risk parity** scaled to `target_portfolio_vol = 0.22`, and reflects drifted weights through the dynamic Bellman wedge scaled by `CausalRegimeModulator`'s `deadband_mult`.

## 2. Algorithm Specification

### Inputs

- `panel: AlignedCrossAssetPanel` (aligned multi-asset OHLCV with explicit `listed[a][t]` and `bar_present[a][t]` masks; zero survivorship bias).
- Pre-trade `drifted_weights`, exact log switching cost `kappa_rt`, optional `regime_size_mult` and `wedge_override_mult` (`deadband_mult`).

### Step-by-Step Rules

1. **Per-Asset Causal Features:** For each listed asset, compute 20-day log momentum $`m_{a,t}`$, 50-day causal EMA, 15-day Kaufman ER $`\text{ER}_{a,t}`$, and 20-day asymmetric tilted annualized volatility $`\sigma_{a,t}`$ (`1.5D + 0.5U`, floor `0.10`).
2. **Ridge-Regularized Correlation & Crowding-Adjusted Scores:** Over eligible assets ($`\ge 2`$ with complete trailing 30-day returns), form $`R_{\text{reg}} = (1 - \lambda_c) R + \lambda_c I`$ ($`\lambda_c = 0.15`$). Score each asset $`s_a = \text{ER}_a (0.60 z_{\text{mom},a} + 0.40 z_{\text{ema},a})`$. For positive scores, form crowding penalty $`c_a = (R_{\text{reg}} \pi)_a`$ where $`\pi_a \propto s_a / \sigma_a`$, and raw weights $`w_a^{\text{raw}} = s_a / (\sigma_a \max(\lambda_c, c_a))`$.
3. **Portfolio Volatility Scaling & Caps:** Scale $`w^{\text{raw}}`$ to exact quadratic portfolio vol $`\sqrt{w^\top \Sigma_{\text{reg}} w} = \sigma_{\text{port}}^*`$ (`0.22`), cap single weights at `0.45`, and cap total weight at `1.00`. Negative scores produce negative unconstrained targets $`w_a^{\text{unc},*} = 0.35\, s_a / \max(0.25, \sigma_a)`$ so bearish reversals cleanly exit through the lower wedge boundary.
4. **Bellman Wedge Half-Width & Boundary Reflection:** Estimate trailing signal innovation diffusion $`\nu_{a,t}`$ from $`\Delta w_{a,t}^*`$, compute cube-root half-width $`\delta_{a,t}`$, multiply by `deadband_mult`, and project drifted weights onto $`[\operatorname{clip}(w_a^{\text{unc},*} - \delta_a, 0, w_{\max}),\; \operatorname{clip}(w_a^{\text{unc},*} + \delta_a, 0, w_{\max})]`$ with minimum trade filter `0.0025` and total weight renormalization.

### Invariants

- Exact log switching costs: $`\kappa_{\text{buy}} = -\ln(1 - f_b) + \ln(1 + \iota_b)`$, $`\kappa_{\text{sell}} = -\ln(1 - f_s) - \ln(1 - \iota_s)`$, $`\kappa_{\text{rt}} = \kappa_{\text{buy}} + \kappa_{\text{sell}}`$.
- Missing bars (`bar_present[a][t] == False`) freeze drifted weights; unlisted assets force `0.0`.
- Pure stdlib linear algebra (Cholesky SPD + cyclic Jacobi eigenvalues for spatiotemporal effective sample size `compute_spatiotemporal_panel_neff`).

## 3. Mathematical Formulation

**Exact Log Switching Costs:**

```math
\kappa_{\text{buy}} = -\ln(1 - f_b) + \ln(1 + \iota_b), \qquad \kappa_{\text{sell}} = -\ln(1 - f_s) - \ln(1 - \iota_s), \qquad \kappa_{\text{rt}} = \kappa_{\text{buy}} + \kappa_{\text{sell}} \tag{1}
```

**Closed-Form HJB Cube-Root No-Trade Half-Width (`compute_bellman_wedge_halfwidth`):**

```math
\Xi_i^2 = \nu_i^2 + \bigl(w_i^*(1 - w_i^*)\sigma_i\bigr)^2 \tag{2}
```

```math
\delta_i(\kappa_{\text{rt}}, \sigma_i) = \min\!\left(\delta_{\max},\; \left(\frac{3\,\kappa_{\text{rt}}\,\Xi_i^2}{4\,\gamma\,\sigma_i^2}\right)^{1/3}\right) \tag{3}
```

**Boundary Reflection Policy (`reflect_weights_into_bellman_wedge`):**

```math
\ell_i = \operatorname{clip}\!\left(w_i^{\text{unc},*} - \delta_i,\; 0,\; w_{\max}\right), \qquad u_i = \operatorname{clip}\!\left(w_i^{\text{unc},*} + \delta_i,\; 0,\; w_{\max}\right) \tag{4}
```

```math
w_i^{\text{new}} = \operatorname{clip}\!\left(w_i^{\text{drift}},\; \ell_i,\; u_i\right), \qquad w^{\text{final}} = w^{\text{new}} \cdot \min\!\left(1,\; \frac{W_{\max}}{\sum_j w_j^{\text{new}}}\right) \tag{5}
```

**Multi-Asset Crowding-Adjusted Risk Parity:**

```math
R_{\text{reg}} = (1 - \lambda_c) R + \lambda_c I, \qquad \pi_i = \frac{\max(0, s_i)/\sigma_i}{\sum_j \max(0, s_j)/\sigma_j}, \qquad c_i = \sum_j (R_{\text{reg}})_{ij}\pi_j \tag{6}
```

```math
w_i^{\text{raw}} = \frac{\max(0, s_i)}{\sigma_i \max(\lambda_c, c_i)}, \qquad w_i^* = \min\!\left(w_{\max},\; w_i^{\text{raw}} \cdot \frac{\sigma_{\text{port}}^*}{\sqrt{(w^{\text{raw}})^\top \Sigma_{\text{reg}} w^{\text{raw}}}}\right) \tag{7}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\kappa_{\text{rt}}`$ | Exact round-trip log transaction cost |
| $`\sigma_i, \nu_i`$ | Annualized asset vol and signal innovation diffusion |
| $`\gamma`$ | Risk aversion parameter (`2.0`) |
| $`\delta_i`$ | Bellman cube-root no-trade half-width |
| $`R_{\text{reg}}, \Sigma_{\text{reg}}`$ | Ridge-shrunk correlation and covariance matrices |

## 5. Governance & Research Firewall

- **Status:** Active Phase 2 Core Engine & Meta-Bot Gate 5 Deadband (LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Gârleanu, N., & Pedersen, L. H. (2013). *Dynamic Trading with Predictable Returns and Transaction Costs*. Journal of Finance
2. Garlappi, L., Uppal, R., & Wang, T. (2007). *Portfolio Selection with Parameter and Model Uncertainty*
3. Esfahani, P. M., & Kuhn, D. (2018). *Data-Driven Distributionally Robust Optimization Using the Wasserstein Metric*
4. Shreve, S. E., & Soner, H. M. (1994). *Optimal Investment and Consumption with Transaction Costs*. Annals of Applied Probability, 4(3), 609–692. DOI: `10.1214/aoap/1177004966`.
5. Davis, M. H. A., & Norman, A. R. (1990). *Portfolio Selection with Transaction Costs*. Mathematics of Operations Research, 15(4), 676–713. DOI: `10.1287/moor.15.4.676`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026terminus,
  author      = {{Black Candle Research}},
  title       = {Terminus: BellmanWedgeAllocator — HJB Cube-Root No-Trade Band \& Multi-Asset Rotation},
  institution = {Black Candle Research},
  number      = {BCR-WP-003},
  series      = {Quantitative Algorithm White Paper Series (01 · Core Mathematical Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bellman-no-trade-wedge/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-002 Charon](./bellman-carry-controller.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-004 Phoenix →](./c2c-reentry-state-machine.md)
