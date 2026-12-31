[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round16-p7-apex-titan-v3-grand-synthesis-loo-cube.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round16-p7-apex-titan-v3-grand-synthesis-loo-cube/)

# BCR-WP-183 · Saturn

**Round 16 Family P7 — APEX-TITAN V3 Grand Synthesis (P1+P2+P3+P4+P6) + 5-Variant LOO Ablation + 5×5 Perturbation Cube**

*Saturn — The Elder Sovereign of the Five-Pillar Golden Synthesis*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-183` |
| **Designation** | **Saturn** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 4h completed OHLCV + 1m intrabar adaptive ATR stops + daily lagged idle-cash carry sweep (G4 delta = 0.0) |
| **Universe** | 2-coin liquid spot core (BTC/USD, ETH/USD) + 3-coin per-asset idle-cash carry sweep (BTC/USD, ETH/USD, SOL/USD) + selective BTC bear-perp crash shield (<= 22%) across sealed pre-2025 vaults (2019–2024); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round16-p7-apex-titan-v3-grand-synthesis-loo-cube.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round16-p7-apex-titan-v3-grand-synthesis-loo-cube/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 16 Family P7 (`APEX-TITAN V3`, Saturn)** fuses all five directional Frontier V3 modules — `P1` Multi-Lag Local Hurst v3, `P2` Lagged Idle-Cash Charon Carry Sweep (`60.85%` mean sweep weight, `+34.74%` cumulative carry overlay), `P3` Yang–Zhang OHLC + HAR-RV vol targeting + shock damper, `P4` Adaptive Conformal Prediction sizing, and `P6` Order-2 Path-Signature Lévy Area Crash Shield — inside a single strictly causal engine (`ApexTitanV3Config`). To prevent untested kitchen-sink overfitting, `P7` is subjected to a **5-variant controlled Leave-One-Out (LOO) ablation matrix** (pre-2025 + quarantined retro) and a **25-cell `5×5` Parameter Perturbation Cube** (`target_vol` $\in [0.20, 0.32]$ $\times$ `conformal_floor` $\in [0.40, 0.70]$).

> *Does synthesizing `P1+P2+P3+P4+P6` inside `APEX-TITAN V3` dominate Round 15's `V7 TITAN-HYDRA` on `CER_5`, Sharpe, drawdown, `DSR_T1`, and `-61%` crash defense while staying strictly positive across all 25 cells of a `5×5` parameter perturbation cube?*

## 2. Algorithm Specification

- **Unified Multiplicative V3 Architecture (`_run_frontier_v3_engine`):** Targets spot weight $w_{i,t}^{\text{raw}} = \min(0.58, \operatorname{clip}(0.26 / \max(\hat{\sigma}_{\text{HAR-YZ}}, 0.20), 0.12, 0.56) \cdot m_{\text{SPRT}} \cdot m_{\text{trend}} \cdot m_H \cdot m_{\text{shock}} \cdot d_{\text{conf}} \cdot (0.45 + 0.55\,d_{\text{shield}}))$, filters churn via `M1` cubic Skorokhod (`63` blocks at `4bp`), attaches `H3 v2` ATR stops, and sweeps `t-1` idle cash (`60.85%` mean weight) into positive-APR `BTC/ETH/SOL` Charon carry.
- **Honest 5-Variant Controlled LOO Ablation (`hl_spot_4bp` Mon):** Removing `P2` Carry Sweep drops `CER_5` **`-4.97 pp`** (`+10.83% -> +5.86%`), removing `P3` YZ+HAR-RV drops **`-1.27 pp`** (`+9.55%`), and removing `P4` Conformal drops **`-0.33 pp`** (`+10.50%`, retro DD jumps `+3.99 pp` to `16.42%`). Conversely, on Mon-only pre-2025 `P1` (`+0.71 pp` if dropped) and `P6` (`+0.06 pp` if dropped) slightly trimmed Mon `CER_5` while still lowering quarantined 2025–2026 retro MaxDD (`14.24% / 12.65% -> 12.43%`).
- **25-Cell `5×5` Parameter Perturbation Cube (`Mon hl_spot_4bp`):** Smooth, non-spiky plateau with **`25/25` strictly positive cells** (`min CER_5 = +8.07%` at `TV=0.32/CF=0.40`, `median = +10.83%` at default `TV=0.26/CF=0.55`, `max = +12.75%` at `TV=0.20/CF=0.70`, `17.69%–27.34%` MaxDD; `0.0%` of Mon-only single-schedule cells beat 7-sched `CTRL_R15_V1` `+17.50%`).

## 3. Mathematical Formulation

### 3.1 `APEX-TITAN V3` Multiplicative Weight Law & Lagged Carry Synthesis

$$
w_{i,t}^{\text{raw}} = \min\!\left(0.58,\; \operatorname{clip}\!\left(\frac{\sigma^*}{\max(\hat{\sigma}_{\text{HAR-YZ},i}, 0.20)}, 0.12, 0.56\right) m_{\text{SPRT}} \cdot m_{\text{trend},i} \cdot m_H(\hat{H}_{i,t}) \cdot m_{\text{shock},i} \cdot d_{\text{conf},i} \cdot (0.45 + 0.55\,d_{\text{shield}})\right) \tag{1}
$$

$$
r_t^{\text{P7}} = r_t^{\text{spot-4h/1m}}(\mathbf{w}^{\text{Skorokhod}}, \text{ATR}_{H3}) + r_t^{\text{P2-sweep}}(E_{t-1}^{\text{spot}}) + r_t^{\text{P6-shield}} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\sigma^* = 0.26, d_{\min} = 0.55$ | Default `APEX-TITAN V3` volatility target and conformal floor (center of the `25`-cell `5×5` perturbation cube) |
| $r_t^{\text{P2-sweep}}(E_{t-1}^{\text{spot}})$ | Lagged idle-cash Charon carry overlay (`60.85%` mean sweep weight, `+34.74%` cumulative pre-2025 carry return) |
| $r_t^{\text{P6-shield}}$ | Surgical Order-2 Path-Signature bear-perp crash shield (`4` pre-2025 trigger weeks, exact perp fees deducted) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #2 R16 CER_5 (+20.47%), HIGHEST DSR_T1 (0.9934) & #1 QUARANTINED 2025–2026 CRASH CHAMPION (12,616.52) (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0095, Romano–Wolf p_adj = 0.0110, Holm (M=8) p_Holm = 0.0595, DSR_T1 = 0.9934 (T1b = 0.9970, T2 = 0.8468). Pre-202577,268.93 (82,627.91 sweep), CER_5 = +20.47% (+2.57 pp vs CTRL_R15_V1 +17.50%, +5.89 pp vs CTRL_R15_V7 +14.58%), Sharpe = 1.4392, MaxDD_1m = 22.78% (-7.07 pp DD vs R15 V1), 25/25 positive 5×5 cube cells (+8.07% to +12.75%), 3/5 positive pre-2025 LOO lifts (P2 +4.97 pp, P3 +1.27 pp, P4 +0.33 pp) & 5/5 lowest retro DD, and #1 quarantined 2025–2026 crash return (12,616.52, +7.55% CER_5, 0.8693 Sharpe, 12.43% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
2. **He, S., Manela, A., Ross, O., & von Wachter, V. (2024).** *Fundamentals of Perpetual Futures.*
3. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
4. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* NeurIPS / arXiv:2106.00170v3
5. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* Ann. Stat. (DOI: `10.1214/23-AOS2276`)
6. **Morbelli, G., Karbach, S., & Derksen, M. (2026).** *Signature-Based Optimal Execution for Statistical Arbitrage with Path-Dependent Trading Signals.* (DOI: `10.48550/arxiv.2606.31387`)
7. **Diebold, F. X., & Yılmaz, K. (2012).** *Better to Give than to Receive: Predictive Directional Measurement of Volatility Spillovers.* (DOI: `10.1016/j.ijforecast.2011.02.006`)
8. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
9. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
10. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
11. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
12. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
13. **Yang, D., & Zhang, Q. (2000).** *Drift-Independent Volatility Estimation Based on High, Low, Open, and Close Prices.* Journal of Business, 73(3), 477–492.
14. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* Journal of Financial Econometrics, 7(2), 174–196.
15. **Lyons, T. J. (1998).** *Differential Equations Driven by Rough Signals.* Revista Matemática Iberoamericana, 14(2), 215–310.
16. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026saturn,
  author      = {{Black Candle Research}},
  title       = {Saturn: Round 16 Family P7 — APEX-TITAN V3 Grand Synthesis (P1+P2+P3+P4+P6) + 5-Variant LOO Ablation + 5×5 Perturbation Cube},
  institution = {Black Candle Research},
  number      = {BCR-WP-183},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round16-p7-apex-titan-v3-grand-synthesis-loo-cube/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-182 Carmenta](./round16-p6-path-signature-levy-area-crash-shield.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-184 Juno →](./round16-p8-hydra-meta-v3-3pod-rvine100k-wic-stdlib.md)
