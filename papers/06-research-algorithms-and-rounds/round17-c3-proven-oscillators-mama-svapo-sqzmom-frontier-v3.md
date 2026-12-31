[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round17-c3-proven-oscillators-mama-svapo-sqzmom-frontier-v3.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round17-c3-proven-oscillators-mama-svapo-sqzmom-frontier-v3/)

# BCR-WP-187 · Thalia

**Round 17 Family C3 — Proven Adaptive Oscillators (Ehlers MAMA/FAMA + SVAPO + SqueezeMom + 8-MA Ribbon) × Frontier V3 Math**

*Thalia — The Harmonic Muse of Four-Oscillator Consensus and Eight-Ribbon Cadence*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-187` |
| **Designation** | **Thalia** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4h headline bar clock with 3-day rebalance cadence (cross-checked across 1h, 4h, 1d; G4 causality delta = 0.0) |
| **Universe** | 3-asset liquid crypto universe (BTC/USD, ETH/USD, SOL/USD) on strictly pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round17-c3-proven-oscillators-mama-svapo-sqzmom-frontier-v3.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round17-c3-proven-oscillators-mama-svapo-sqzmom-frontier-v3/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Stage A of Phase 17 benchmarked all 12 proven Personal Bot strategies standalone across `15m`, `1h`, `4h`, and `1d`, revealing sharp single-indicator fragility on high-fee or fast clocks (e.g., `bc_lb150_svapo` collapsed to `-129.45% CER_5` at `2,541x` turnover on `15m`, while `bc_lb015_eight_ma` led at `+36.25%` on `4h` `hl_spot_4bp` yet fell to `-54.96%` at `80 bp`). **Round 17 Family C3 (Thalia)** unites four complementary adaptive signal processors — **Ehlers MESA Adaptive Moving Average (`MAMA/FAMA`, 30%)**, **Black Candle `8-MA` multi-horizon ribbon (35%)**, **Heikin-Ashi `SVAPO` (20%)**, and **LazyBear `SqueezeMom` (15%)** — inside Round 16's Frontier V3 risk/carry wrapper (`M3` Hurst v3, `P3` Yang–Zhang HAR-RV, `M1` Skorokhod, `3.0x` ATR stops, `P2` Carry Sweep).

> *Can a four-oscillator adaptive signal consensus (`MAMA/FAMA + 8-MA + SVAPO + SqueezeMom`) wrapped in Frontier V3 risk and carry math eliminate individual oscillator whipsaw and outperform `CTRL_R16_P2`?*

## 2. Algorithm Specification

- **Four-Oscillator Weighted Consensus (`run_family_c3`):** Combines `0.30 * sign(MAMA - FAMA) + 0.35 * ribbon_8MA + 0.20 * tanh(SVAPO) + 0.15 * tanh(SqueezeMom)` into a bounded vote in `[-1, +1]`; enters strictly when `vote > 0.12` and scales weight by `clip(0.80 + 0.45 * vote, 0.60, 1.20)`.
- **Frontier V3 Risk & Turnover Shield:** Multiplies oscillator-voted weights by `M3` multi-lag Hurst (`_hurst_multiplier_vec`), divides by `P3` Yang–Zhang HAR-RV (`target_vol = 0.28`), filters through `M1` cubic Skorokhod bands on a 3-day rebalance schedule, protects via `3.0x` ATR stops, and sweeps idle cash into `P2` Charon carry.
- **Timeframe & Fee-Sensitivity Lesson:** `C3` posts `66.12x` annual turnover on `4h` (`+22.48% CER_5`, `standardized notional`, `41.19%` DD, positive retro `standardized notional`), beats `1h` (`+3.56%`, `104.37x` turnover) by `+18.92 pp`, and exposes the steepest `1.5bp -> 80bp` fee cliff (`-79.37 pp`, `-55.01%` at `80 bp`), confirming oscillators require low-fee venues (`<= 15 bp`) and slow clocks (`4h/1d`).

## 3. Mathematical Formulation

### 3.1 Four-Oscillator Adaptive Signal Consensus & Frontier V3 Allocation

$$
V_{i,t} = 0.30\,\operatorname{sgn}(\text{MAMA}_{i,t} - \text{FAMA}_{i,t}) + 0.35\,R^{(8\text{-MA})}_{i,t} + 0.20\,\tanh(\text{SVAPO}_{i,t}) + 0.15\,\tanh(\text{SqzMom}_{i,t}) \tag{1}
$$

$$
R^{(8\text{-MA})}_{i,t} = \frac{0.55}{8}\sum_{m=1}^{8}\operatorname{sgn}(C_{i,t} - \text{EMA}_{s_m,t}) + \frac{0.45}{7}\sum_{m=1}^{7}\operatorname{sgn}(\text{EMA}_{s_m,t} - \text{EMA}_{s_{m+1},t}) \tag{2}
$$

$$
w^{\text{raw}}_{i,t} = \operatorname{clip}\!\left(\mathbf{1}_{V_{i,t} > 0.12}\cdot \operatorname{clip}\!\left(\frac{0.28}{\max(\hat{\sigma}^{\text{YZ-HAR}}_{i,t}, 0.20)}, 0.12, 0.52\right)\cdot \operatorname{clip}(0.80 + 0.45 V_{i,t}, 0.60, 1.20)\cdot m_H(\hat{H}_{i,t}),\; 0,\; 0.56\right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\text{MAMA}_{i,t}, \text{FAMA}_{i,t}$ | Strictly causal Ehlers Hilbert-transform MESA Adaptive Moving Average (`fast = 0.50`, `slow = 0.05`) |
| $R^{(8\text{-MA})}_{i,t}$ | Black Candle 8-EMA ribbon consensus across geometric span multipliers `(1, 2, 3, 5, 8, 12, 18, 26)` |
| $\text{SVAPO}_{i,t}, \text{SqzMom}_{i,t}$ | Heikin-Ashi short-term price-momentum oscillator and LazyBear Bollinger-inside-Keltner Squeeze Momentum |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — BEATS R15 V1 & R16 P2 ON CER_5 WITH 4-OSCILLATOR CONSENSUS (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0080, Romano–Wolf p_adj = 0.0115, Holm (M=8) p_Holm = 0.0350 (< 0.05). Pre-2025 4h standardized notional, CER_5 = +22.48% (+0.47 pp vs CTRL_R16_P2 +22.01%), Sharpe = 1.5041, MaxDD = 41.19%, WF 2022–24 OOS CER_5 = +12.35%; quarantined retro 2025–2026 standardized notional (26.89% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Jurnalul de Afaceri (2020).** *Technical Analysis of the Stock Exchange: The Best-Known Indicators and Oscillators.* Jurnalul de Afaceri
2. **Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012).** *Time Series Momentum.* J. Financ. Econ.
3. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* Asia-Pacific Financial Markets / arXiv
4. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
5. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
6. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII
7. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.* Int. J. Theor. Appl. Finance
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
10. **Ehlers, J. F. (2001).** *Rocket Science for Traders: Digital Signal Processing Applications.* Wiley.
11. **Vervoort, S. (2007).** *Short-Term Volume and Price Oscillator (SVAPO).* Technical Analysis of Stocks & Commodities.
12. **Carter, J. F. (2005).** *Mastering the Trade (TTM Squeeze).* McGraw-Hill.
13. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026thalia,
  author      = {{Black Candle Research}},
  title       = {Thalia: Round 17 Family C3 — Proven Adaptive Oscillators (Ehlers MAMA/FAMA + SVAPO + SqueezeMom + 8-MA Ribbon) × Frontier V3 Math},
  institution = {Black Candle Research},
  number      = {BCR-WP-187},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round17-c3-proven-oscillators-mama-svapo-sqzmom-frontier-v3/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-186 Phoebe](./round17-c2-f104-kaufman-er-bc-hazard-hurst-conformal.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-188 Pomona →](./round17-c4-asymmetric-trim-reentry-hartilt-v1-carry-sweep.md)
