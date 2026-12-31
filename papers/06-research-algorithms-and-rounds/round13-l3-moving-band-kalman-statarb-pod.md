[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Patroclus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l3-moving-band-kalman-statarb-pod/)

# BCR-WP-163 · Patroclus

**Round 13 Family L3 — Convex-Concave Moving-Band Statistical Arbitrage & Causal Kalman Dynamic Hedge-Ratio Pairs**

*Patroclus — The Paired Companion of Kalman Moving-Band Equilibrium*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-163` |
| **Designation** | **Patroclus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily causal 1-step-ahead Kalman innovation scoring (z_t prior to posterior update) + convex-concave moving-band controller across wf_2019_2024 7-schedule mean |
| **Universe** | 8 dynamic cointegrated pairs constructed strictly from point-in-time eligible 12-coin pre-2025 universe on Hyperliquid Perp 1.5/4.5 bp friction (holdout_rows_parsed == 0) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Patroclus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l3-moving-band-kalman-statarb-pod/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Directional trend followers suffer during prolonged sideways chop, motivating zero-beta relative-value pairs pods. **Round 13 Family L3 (Patroclus)** implements a strictly causal online Kalman filter tracking dynamic log-price cointegration hedge ratios $`\theta_t = [\alpha_t, \beta_t]^\top`$ paired with a Boyd-inspired convex-concave moving-band controller (no-trade deadband, concave entry ramp, and cointegration-break stop) billed honestly for BOTH legs' Hyperliquid Perp fees, L2 markout, and funding.

> *At Hyperliquid's `1.5/4.5 bp` Perp fee tier, can causal Kalman dynamic-beta moving-band pairs generate net positive orthogonal alpha after honest two-leg friction and cointegration-break stops?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `z_entry = 1.65`, `z_exit = 0.35`, `z_stop = 3.80`.
- **Strict 1-Step-Ahead Causality:** Computes prediction $`\hat{y}_{t\vert t-1} = H_t \hat{\theta}_{t\vert t-1}`$, innovation $`e_t = y_t - \hat{y}_{t\vert t-1}`$, and standardized spread $`z_t = e_t / \sqrt{S_t}`$ strictly BEFORE applying the Kalman gain update $`K_t`$.
- **Moving-Band Control & Dollar Neutrality:** Holds zero trade inside deadband $`\vert z_t\vert \lt 0.35`$, ramps concavely across $`[1.65, 3.80]`$, flattens immediately on cointegration breaks $`\vert z_t\vert \gt 3.80`$ (`28` stops), and enforces `max_abs_net_weight == 0.0`.
- **Unpruned Matrix Coverage (`85` cells):** `83 VERIFIED` (`78` pre-2025 + `5` retro) + `2 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Causal Online Kalman Dynamic Hedge Ratio & Moving-Band Target Position

```math
y_t = \ln P_{Y,t}, \quad H_t = [1, \ln P_{X,t}], \quad e_t = y_t - H_t \hat{\theta}_{t \mid t-1}, \quad S_t = H_t P_{t \mid t-1} H_t^\top + R, \quad z_t = \frac{e_t}{\sqrt{S_t}} \tag{1}
```

```math
q^{\text{target}}(z_t) = \begin{cases} 0 & \text{if } \lvert z_t \rvert < z_{\text{exit}} \;\lor\; \lvert z_t \rvert > z_{\text{stop}} \\ -\operatorname{sgn}(z_t) \cdot \sqrt{\frac{\lvert z_t \rvert - z_{\text{entry}}}{z_{\text{stop}} - z_{\text{entry}}}} & \text{if } z_{\text{entry}} \le \lvert z_t \rvert \le z_{\text{stop}} \end{cases} \tag{2}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\hat{\theta}_{t \mid t-1} = [\hat{\alpha}_t, \hat{\beta}_t]^\top`$ | Strictly causal prior Kalman state estimate of intercept and dynamic hedge ratio |
| $`z_t, S_t`$ | Standardized 1-step-ahead innovation z-score and innovation variance |
| $`z_{\text{exit}}, z_{\text{entry}}, z_{\text{stop}}`$ | Frozen moving-band deadband (`0.35`), entry (`1.65`), and cointegration-break stop (`3.80`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9878, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9925); Objective-2 NOT_QUALIFIED (1/5). Honest Falsification Result: Verified exact dollar-neutrality (max_abs_net_weight = 0.0) and orthogonality to directional Trend Core (corr_vs_core = 0.0233) across 8 pairs (28 cointegration stops), but honest two-leg Hyperliquid Perp execution + funding attrition (46.93x gross turnover) produced standalone standardized notional (17.55% DD) and standardized notional LOO drag inside L6.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Johansson, K., Schmelzer, T., & Boyd, S.** *Finding Moving-Band Statistical Arbitrages via Convex-Concave Optimization.*
2. **Johansson, K., Schmelzer, T., & Boyd, S.** *A Markowitz Approach to Managing a Dynamic Basket of Moving-Band Statistical Arbitrages.*
3. **Avellaneda, M., & Lee, J.-H. (2010).** *Statistical Arbitrage in the U.S. Equities Market.* (DOI: `10.1080/14697680903124632`)
4. **Tadi, M., & Kortchemski, I. (2021).** *Evaluation of Dynamic Cointegration-Based Pairs Trading Strategy in the Cryptocurrency Market.* (DOI: `10.1108/sef-12-2020-0497`)
5. **Tadi, M., & Witzany, J. (2023).** *Copula-Based Trading of Cointegrated Cryptocurrency Pairs.* (DOI: `10.48550/arXiv.2305.06961`)
6. **Bergault, P., Drissi, F., & Guéant, O. (2022).** *Multi-Asset Optimal Execution and Statistical Arbitrage Strategies under Ornstein–Uhlenbeck Dynamics.* (DOI: `10.1137/21m1407756`)
7. **Lipton, A., & López de Prado, M. (2020).** *A Closed-Form Solution for Optimal Mean-Reverting Trading Strategies.*
8. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
9. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
12. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026patroclus,
  author      = {{Black Candle Research}},
  title       = {Patroclus: Round 13 Family L3 — Convex-Concave Moving-Band Statistical Arbitrage \& Causal Kalman Dynamic Hedge-Ratio Pairs},
  institution = {Black Candle Research},
  number      = {BCR-WP-163},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l3-moving-band-kalman-statarb-pod/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-162 Pactolus](./round13-l2-charon-81node-bellman-funding-carry.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-164 Priam →](./round13-l4-vrp-term-inversion-memm-tail-dial.md)
