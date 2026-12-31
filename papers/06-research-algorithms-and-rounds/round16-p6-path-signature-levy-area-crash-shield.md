[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round16-p6-path-signature-levy-area-crash-shield.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round16-p6-path-signature-levy-area-crash-shield/)

# BCR-WP-182 · Carmenta

**Round 16 Family P6 — Order-2 Path-Signature Lévy Area + L1 Contagion + M4 VRP Crash Shield**

*Carmenta — The Rough-Path Weaver of Lévy-Area Crash Omens*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-182` |
| **Designation** | **Carmenta** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 4h completed OHLCV + 1m intrabar adaptive ATR stop fills + causal daily bear-perp shield overlay (G4 delta = 0.0) |
| **Universe** | 2-coin liquid core (BTC/USD, ETH/USD) + selective causal BTC bear-perp crash shield (<= 22% short) on sealed pre-2025 vaults (2019–2024); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round16-p6-path-signature-levy-area-crash-shield.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round16-p6-path-signature-levy-area-crash-shield/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

First-order return filters struggle to tell a sharp bull-market dip apart from the onset of a systemic bear cascade. **Round 16 Family P6 (Carmenta)** lifts the joint `(log-return, change-in-local-vol)` trajectory into 2D rough-path space (`compute_path_signature_crash_shield`, `sig_window = 36` 4h bars) and computes its **Order-2 Iterated-Integral Lévy Area** $A_{1,2} = \frac{1}{2m}(S^{1,2} - S^{2,1})$, combined with an `L1` causal BTC–ETH correlation contagion proxy and Round 15's `M4` Vol-Skew VRP dial to form a continuous `shield_dial` $\in [0.35, 1.0]$ plus a surgical bear-perp crash shield (`<= 22%` short) strictly when `CRASH_SHIELD`, `sig_ret < -0.90`, and persistent BTC Hurst $H_t \ge 0.48$ align.

> *Does conditioning spot risk scaling and a selective bear-perp crash hedge on the Order-2 Path-Signature Lévy Area of `(return, d(vol))` plus `L1` contagion and `M4` VRP beat `CTRL_R15_V1` on wealth, `CER_5`, Sharpe, and drawdown?*

## 2. Algorithm Specification

- **Order-1 & Order-2 Path Signature (`compute_path_signature_crash_shield`):** Standardizes 4h BTC log-return increments $u_1$ and rolling 6-bar realized-vol increments $u_2$ over `sig_window = 36` bars, computing Order-1 net displacements `sig_ret`, `sig_dvol` and scale-invariant Order-2 Lévy Area $A_{1,2} = \frac{1}{2m}\sum_i (U^1_{i-1} u_{2,i} - U^2_{i-1} u_{1,i})$.
- **Composite `L1` Contagion + `M4` VRP Shield Dial:** Blends signature crash stress (weighted across `-sig_ret > 0.65`, `sig_dvol > 0.45`, `|A_{1,2}| > 0.75`, and `L1` BTC-ETH correlation `> 0.82`) with `M4` `compute_vol_skew_dial_v2` (`0.65 * sig_dial + 0.35 * vrp_d` clipped to `[0.35, 1.0]`), scaling spot exposure via `(0.45 + 0.55 * shield_dial)`.
- **Surgical Bear-Perp Crash Shield:** Only opens a causal BTC short $w_{\text{short}} = \min(0.22, 0.18(1 - \text{shield\_dial}) \cdot 2.5)$ (charged exact perp fees) when `regime == "CRASH_SHIELD"` (`shield_dial < 0.65`), `sig_ret < -0.90`, and BTC `H_t >= 0.48` — firing on just `4` extreme pre-2025 weeks (`0` false chop triggers) while lifting 7-sched wealth to `standardized notional` (`+18.34% CER_5`).

## 3. Mathematical Formulation

### 3.1 Order-2 Path-Signature Lévy Area & Composite Crash Shield Dial

$$
A_{1,2}(t) = \frac{1}{2m} \sum_{i=1}^{m} \left( U^1_{i-1} u_{2,i} - U^2_{i-1} u_{1,i} \right), \qquad U^k_{i-1} = \sum_{j < i} u_{k,j}, \qquad u_k = \frac{\Delta X^k}{\max(\operatorname{std}(\Delta X^k), 10^{-4})} \tag{1}
$$

$$
\text{stress}_t = 0.22(-S^1 - 0.65)_+ + 0.18(S^2 - 0.45)_+ + 0.16\,\mathbf{1}_{S^1 < -0.3}(|A_{1,2}| - 0.75)_+ + 0.35\,\mathbf{1}_{S^1 < -0.5}(\rho_{\text{BTC,ETH}} - 0.82)_+ \tag{2}
$$

$$
d_{\text{shield}}(t) = \operatorname{clip}\!\left(0.65\operatorname{clip}(1 - \text{stress}_t, 0.35, 1.0) + 0.35\,d_{\text{VRP}}(t),\; 0.35,\; 1.0\right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $A_{1,2}(t), S^1, S^2$ | Scale-invariant Order-2 Lévy Area and Order-1 standardized return/vol-change signature components (`m = 36` 4h bars) |
| $\rho_{\text{BTC,ETH}}, d_{\text{VRP}}(t)$ | Causal `L1` BTC–ETH rolling correlation contagion proxy and `M4` Vol-Skew VRP precursor dial |
| $d_{\text{shield}}(t) \in [0.35, 1.0]$ | Continuous shield dial classifying `NORMAL (>=0.85)`, `CAUTION`, and `CRASH_SHIELD (<0.65)` |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #2 R16 WEALTH & BEATS R15 V1 ON CER_5, SHARPE & MAXDD (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0085, Romano–Wolf p_adj = 0.0110, Holm (M=8) p_Holm = 0.0595. Pre-2025 standardized notional, CER_5 = +18.34% (+0.81 pp vs CTRL_R15_V1, p_vs_V1 = 0.0935), Sharpe = 1.3480, MaxDD_1m = 28.33% (-1.52 pp vs R15 V1), triggering the causal bear-perp crash shield on 4 high-stress pre-2025 weeks, plus quarantined 2025–2026 standardized notional (20.76% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Morbelli, G., Karbach, S., & Derksen, M. (2026).** *Signature-Based Optimal Execution for Statistical Arbitrage with Path-Dependent Trading Signals.* (DOI: `10.48550/arxiv.2606.31387`)
2. **Diebold, F. X., & Yılmaz, K. (2012).** *Better to Give than to Receive: Predictive Directional Measurement of Volatility Spillovers.* (DOI: `10.1016/j.ijforecast.2011.02.006`)
3. **Diebold, F. X., & Yılmaz, K. (2011).** *On the Network Topology of Variance Decompositions: Measuring the Connectedness of Financial Firms.* (DOI: `10.21799/frbp.wp.2011.45`)
4. **Bollerslev, T., Tauchen, G., & Zhou, H. (2009).** *Variance Risk Premiums.*
5. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
6. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
10. **Lyons, T. J. (1998).** *Differential Equations Driven by Rough Signals.* Revista Matemática Iberoamericana, 14(2), 215–310.
11. **Chevyrev, I., & Kormilitzin, A. (2016).** *A Primer on the Signature Method in Machine Learning.* arXiv:1603.03788.
12. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026carmenta,
  author      = {{Black Candle Research}},
  title       = {Carmenta: Round 16 Family P6 — Order-2 Path-Signature Lévy Area + L1 Contagion + M4 VRP Crash Shield},
  institution = {Black Candle Research},
  number      = {BCR-WP-182},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round16-p6-path-signature-levy-area-crash-shield/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-181 Vertumnus](./round16-p5-asymmetric-charon-v3-kalman-statarb.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-183 Saturn →](./round16-p7-apex-titan-v3-grand-synthesis-loo-cube.md)
