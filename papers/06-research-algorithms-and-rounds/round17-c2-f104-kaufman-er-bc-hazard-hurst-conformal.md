[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round17-c2-f104-kaufman-er-bc-hazard-hurst-conformal.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round17-c2-f104-kaufman-er-bc-hazard-hurst-conformal/)

# BCR-WP-186 · Phoebe

**Round 17 Family C2 — F104 Multi-Scale Kaufman ER + Black Candle Geometry (OwnBTCCrashHazard4h1h + M60) × M3 Hurst + P4 Conformal + H3 ATR**

*Phoebe — The Bright-Crowned Titaness of Multi-Scale Efficiency and Hazard Foresight*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-186` |
| **Designation** | **Phoebe** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4h headline bar clock with 3-day rebalance cadence (cross-checked across all 4 native clocks 15m, 1h, 4h, 1d; G4 causality delta = 0.0) |
| **Universe** | 3-asset liquid crypto universe (BTC/USD, ETH/USD, SOL/USD) on strictly pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round17-c2-f104-kaufman-er-bc-hazard-hurst-conformal.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round17-c2-f104-kaufman-er-bc-hazard-hurst-conformal/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 17 Family C2 (Phoebe)** cross-pollinates Black Candle's highest-precision Personal Bot regime geometry — **`F104MultiScaleERRegime`** (`ER(12, 36, 72)` geometric efficiency + asymmetric log-semivolatility `asym_sv36`), **`OwnBTCCrashHazard4h1h`** (R-37 altcoin-free purged own-BTC logistic crash hazard), and **`M60Complex4StatePhase`** (4-state complex phase panic damper) — with Round 16 Frontier V3's **`M3` Multi-Lag Local Hurst v3**, **`P4` Adaptive Conformal Prediction width throttle**, **`P3` Yang–Zhang HAR-RV**, **`P2` Idle-Cash Carry Sweep**, and **`2.8x` ATR trailing stops**. Tested across all four native timeframes (`15m`, `1h`, `4h`, `1d`), `C2` achieved **Round 17's `#1` pre-2025 `CER_5 = +31.78%`** (`1.8469` Sharpe, `20.62%` MaxDD) and **`#1` Walk-Forward 2022–2024 OOS `CER_5 = +22.91%`** on `4h`!

> *Does pairing Personal Bot Black Candle crash geometry (`OwnBTCCrashHazard4h1h` + `M60`) and `F104` multi-scale Kaufman ER with `M3` Hurst v3 and `P4` conformal sizing create an all-weather regime filter across `15m`, `1h`, `4h`, and `1d` clocks?*

## 2. Algorithm Specification

- **`F104` Multi-Scale Efficiency & Asymmetric Semivolatility (`compute_f104_er_semivol_series`):** Computes geometric Kaufman efficiency $\text{ER}_{\text{geo}} = (\text{ER}_{12}\cdot\text{ER}_{36}\cdot\text{ER}_{72})^{1/3}$ and asymmetric log-semivolatility $\text{asym\_sv} = \frac{1}{2}\ln((v^+ + \varepsilon)/(v^- + \varepsilon))$ over `36` scaled bars, flagging clean directional bulls while blocking high-ER downside crash cascades.
- **Purged Own-BTC Crash Hazard (`OwnBTCCrashHazard4h1h`) & `M60` Panic Damper:** Evaluates strictly own-BTC `[r_1h, r_4h, r_24h, rv_24h]` standardized on embargo-purged prior history (R-37 altcoin-free) to compute logistic hazard $p_{\text{drop}}$ vs causal rolling threshold $\tau_{99}$ (`0.35x` fire / `0.70x` warn / `1.0x` normal), plus a `0.45x` `M60` panic damper whenever `S=-1, M=+1` coincides with `asym_sv < -0.25`.
- **Four-Clock Matrix Verdict (`15m/1h/4h/1d`):** `15m` (`+2.41% CER_5`, `74.88x` turnover) proves intraday micro-noise destroys edge even at 4 bp; `1h` (`+13.14%`) recovers half the edge; `4h` (`+31.78% CER_5`, `20.62%` DD, `+22.91%` WF OOS) is the unmatched risk-adjusted sweet spot; `1d` (`+34.37% CER_5`, `standardized notional`) posts higher raw wealth at nearly double the drawdown (`40.66%` DD, `+15.73%` WF OOS).

## 3. Mathematical Formulation

### 3.1 `F104` Multi-Scale Kaufman ER, Purged Own-BTC Logistic Crash Hazard & Conformal-Hurst Sizing

$$
\text{ER}_{\text{geo},t} = \left(\text{ER}_{12,t}\cdot \text{ER}_{36,t}\cdot \text{ER}_{72,t}\right)^{1/3}, \qquad \text{asym\_sv}_{t} = \frac{1}{2}\ln\!\left(\frac{\bar{v}^+_{36,t} + \varepsilon}{\bar{v}^-_{36,t} + \varepsilon}\right) \tag{1}
$$

$$
p^{\text{BTC}}_{\text{drop},t} = \sigma\!\left(-3.20 - 0.95\,z^{(1h)}_{t} - 1.15\,z^{(4h)}_{t} - 0.65\,z^{(24h)}_{t} + 0.90\,z^{(\text{rv24})}_{t}\right), \qquad \tau_{99,t} = \operatorname{clip}(\mu_{\text{purged}} + 2.40\,\sigma_{\text{purged}},\, 0.12,\, 0.85) \tag{2}
$$

$$
w^{\text{raw}}_{i,t} = \operatorname{clip}\!\left(\mathbf{1}_{\text{bull}\land\neg\text{crash}}\cdot \operatorname{clip}\!\left(\frac{0.28}{\max(\hat{\sigma}^{\text{YZ-HAR}}_{i,t}, 0.20)}, 0.12, 0.52\right)\cdot m_H(\hat{H}_{i,t})\cdot d^{\text{conf}}_{i,t}\cdot m_{\text{ER},i,t}\cdot d^{\text{BTC}}_{\text{haz},t}\cdot d^{\text{M60}}_{i,t},\; 0,\; 0.56\right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\text{ER}_{\text{geo},t}, \text{asym\_sv}_t$ | Geometric multi-scale Kaufman Efficiency Ratio (`12/36/72` bars) and upside-vs-downside log-semivolatility ratio |
| $p^{\text{BTC}}_{\text{drop},t}, d^{\text{BTC}}_{\text{haz},t}$ | Embargo-purged own-BTC logistic crash probability and hazard dial (`0.35` on fire, `0.70` on warn, `1.0` normal) |
| $m_H(\hat{H}_{i,t}), d^{\text{conf}}_{i,t}, d^{\text{M60}}_{i,t}$ | Multi-lag Local Hurst v3 multiplier (`[0.58, 1.24]`), adaptive conformal width dial (`floor = 0.58`), and `M60` panic damper (`0.45` on high-magnitude downside impulse) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #1 R17 PRE-2025 CER_5 (+31.78%), #1 WF OOS (+22.91%) & #2 SHARPE (1.8469) (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0050, Romano–Wolf p_adj = 0.0090, Holm (M=8) p_Holm = 0.0350 (< 0.05). Pre-2025 4h standardized notional, CER_5 = +31.78% (+9.77 pp vs CTRL_R16_P2 +22.01% and +14.28 pp vs CTRL_R15_V1 +17.50%), Sharpe = 1.8469, MaxDD = 20.62%, WF 2022–24 OOS CER_5 = +22.91%; 1d CER_5 = +34.37% (273,901.39); quarantined retro 2025–20268,206.83 (30.14% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Lo, A. W., & MacKinlay, A. C. (1987).** *Stock Market Prices Do Not Follow Random Walks: Evidence From a Simple Specification Test.* Rev. Financ. Stud.
2. **Cesarone, F., Corradini, M., & Tardella, F. (2026).** *Semivariance and Semivolatility in Portfolio Selection: A Unified Framework.* arXiv / Working Paper
3. **Frøseth, A. G. (2026).** *A Spectral Generalisation of the Variance Ratio: Eigenstructure of Long-Horizon Returns.* Working Paper
4. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* Asia-Pacific Financial Markets / arXiv
5. **Mikhaylov, A. Y. (2020).** *Development of the Cryptocurrency Market: The Hurst Method.* Working Paper
6. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* NeurIPS (arXiv:2106.00170v3)
7. **Barber, R. F., Candès, E. J., Ramdas, A., & Tibshirani, R. J. (2023).** *Conformal Prediction Beyond Exchangeability.* Annals of Statistics
8. **Zarei, A., et al. (2026).** *Conformal Risk Certificates for Portfolio Optimization.* Working Paper
9. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
10. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
11. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
12. **Barndorff-Nielsen, O. E., Kinnebrock, S., & Shephard, N. (2010).** *Measuring Downside Risk — Realised Semivariance.* Volatility and Time Series Econometrics, Oxford University Press.
13. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026phoebe,
  author      = {{Black Candle Research}},
  title       = {Phoebe: Round 17 Family C2 — F104 Multi-Scale Kaufman ER + Black Candle Geometry (OwnBTCCrashHazard4h1h + M60) × M3 Hurst + P4 Conformal + H3 ATR},
  institution = {Black Candle Research},
  number      = {BCR-WP-186},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round17-c2-f104-kaufman-er-bc-hazard-hurst-conformal/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-185 Telemachus](./round17-c1-dsrvt-p150-donchian-carry-skorokhod-yz.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-187 Thalia →](./round17-c3-proven-oscillators-mama-svapo-sqzmom-frontier-v3.md)
