[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round17-c1-dsrvt-p150-donchian-carry-skorokhod-yz.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round17-c1-dsrvt-p150-donchian-carry-skorokhod-yz/)

# BCR-WP-185 · Telemachus

**Round 17 Family C1 — DS-RVT / P150 Donchian Breakout × P2 Idle-Cash Carry Sweep + M1 Skorokhod + P3 Yang–Zhang HAR-RV**

*Telemachus — The Proven-Lineage Voyager Uniting Donchian Breakouts with Carry Reserves*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-185` |
| **Designation** | **Telemachus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4h headline bar clock with 3-day deterministic rebalance cadence (cross-checked across 1h, 4h, 1d; G4 causality delta = 0.0) |
| **Universe** | 3-asset liquid crypto universe (BTC/USD, ETH/USD, SOL/USD) on strictly pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round17-c1-dsrvt-p150-donchian-carry-skorokhod-yz.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round17-c1-dsrvt-p150-donchian-carry-skorokhod-yz/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Black Candle's legacy Personal Bot flagship `p150_har_tilt_asymmetric` / Donchian breakout (`Atlas`) excelled at capturing persistent secular spot trends but bled in flat consolidations and paid heavy turnover drag on faster clocks. **Round 17 Family C1 (Telemachus)** fuses the proven 22-day / 10-day asymmetric Donchian breakout state machine (`c_t > HH_22` or `V1 trend > 0.22` entry; `c_t < LL_10` and `V1 trend < 0` exit) with **Round 16 `P3` Yang–Zhang OHLC + HAR-RV (`1d/7d/21d`) volatility targeting** (plus fast vol-shock damping), **`M1` cubic Skorokhod band reflection**, **`3.2x` ATR trailing stops**, and **Round 16 `P2` lagged idle-cash Charon carry sweep** across `1h`, `4h`, and `1d` clocks.

> *Does supercharging proven Donchian / `P150` breakouts with `P2` idle-cash carry sweep, `P3` Yang–Zhang HAR-RV vol targeting, and `M1` Skorokhod band reflection beat Round 16's champion `CTRL_R16_P2` (`+22.01% CER_5`) across native `1h`, `4h`, and `1d` clocks?*

## 2. Algorithm Specification

- **Dual Donchian + `V1` Continuity Entry/Exit (`run_family_c1`):** Enters long when bar close breaches prior `22`-day rolling high (`lb_hi = 22 * bpd`) OR `V1` multi-horizon trend score exceeds `+0.22`; exits to cash strictly when close falls below prior `10`-day rolling low (`lb_lo = 10 * bpd`) AND `V1` trend turns negative (`< 0.0`), preventing premature whipsaw exits.
- **`P3` Yang–Zhang HAR-RV Sizing + `M1` Skorokhod + `P2` Carry:** Targets `sigma* = 0.28` annualized vol via `compute_yz_har_rv_series` (`12%` bar RS + `30%` 1d + `38%` 7d + `20%` 21d) with vol-shock damper `clip(1 - 0.25 * max(0, rv_1d/rv_21d - 1.45), 0.65, 1.0)`, cubic Skorokhod reflection (`compute_skorokhod_halfwidth_series`), `3.2x` ATR stop (`atr_stop_mult = 3.2`), and lagged idle-cash Charon carry sweep.
- **Multi-Timeframe Finding (`1h` vs `4h` vs `1d`) & Audit Seal:** On `hl_spot_4bp`, `4h` (`+27.21% CER_5`, `47.87x` turnover, `2.63%/yr` fee drag) decisively beats `1h` (`+11.73%`, `102.43x` turnover, `5.63%/yr` fee drag) and `1d` (`+21.43%`, `47.67%` MaxDD, WF OOS `-13.11%`). Certified by `r17_reviewer` (`0` errata, `G4 max_delta == 0.0`, `8/8` pytest, `100%` bit-identical determinism).

## 3. Mathematical Formulation

### 3.1 Donchian Breakout State Machine, Yang–Zhang HAR-RV Vol Target & Cubic Skorokhod Corridor

$$
s_{i,t} = \begin{cases} 1, & C_{i,t} > \max_{1 \le k \le 22 d} H_{i,t-k} \;\lor\; \text{trend}^{\text{V1}}_{i,t} > 0.22 \\ 0, & C_{i,t} < \min_{1 \le k \le 10 d} L_{i,t-k} \;\land\; \text{trend}^{\text{V1}}_{i,t} < 0 \\ s_{i,t-1}, & \text{otherwise} \end{cases} \tag{1}
$$

$$
\hat{\sigma}^{\text{YZ-HAR}}_{i,t} = \operatorname{clip}\!\left(0.12\min(\sigma_{\text{bar}}, 2.5) + 0.30\sigma_{1d} + 0.38\sigma_{7d} + 0.20\sigma_{21d},\; 0.15,\; 2.50\right) \tag{2}
$$

$$
w^{\text{raw}}_{i,t} = \operatorname{clip}\!\left(s_{i,t}\cdot \operatorname{clip}\!\left(\frac{0.28}{\max(\hat{\sigma}^{\text{YZ-HAR}}_{i,t}, 0.20)}, 0.12, 0.52\right)\cdot \operatorname{clip}\!\left(1 - 0.25\max\!\left(0, \frac{\sigma_{1d}}{\max(\sigma_{21d},0.15)} - 1.45\right), 0.65, 1.0\right),\; 0,\; 0.56\right) \tag{3}
$$

$$
\Delta^{\text{M1}}_{i,t} = \operatorname{clip}\!\left(\frac{0.52\,(c_{\text{fee}}\,(\hat{\sigma}^{\text{YZ-HAR}}_{i,t})^2)^{1/3}}{1 + 0.45\,|v_{i,t}|},\; 0.012,\; 0.18\right) \tag{4}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $s_{i,t} \in \{0, 1\}$ | Strictly causal asymmetric Donchian `22d` entry / `10d` exit trend state machine reinforced by `V1` trend continuity |
| $\hat{\sigma}^{\text{YZ-HAR}}_{i,t}$ | Multi-horizon Yang–Zhang OHLC + HAR-RV (`1d/7d/21d` + bar Rogers–Satchell) annualized volatility forecast |
| $\Delta^{\text{M1}}_{i,t}$ | Velocity-damped `M1` cubic Skorokhod reflection half-width evaluated on the 3-day rebalance grid (`force_exit_zero = True`) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #2 R17 WEALTH & BEATS ALL R15/R16 CONTROLS ON CER_5 (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0065, Romano–Wolf p_adj = 0.0090, Holm (M=8) p_Holm = 0.0350 (SIGNIFICANT < 0.05). Pre-2025 4h standardized notional, CER_5 = +27.21% (+5.20 pp vs CTRL_R16_P2 +22.01%), Sharpe = 1.6516, MaxDD = 34.05%, WF 2022–24 OOS CER_5 = +4.74%; quarantined retro 2025–2026 standardized notional (40.24% DD).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012).** *Time Series Momentum.* J. Financ. Econ.
2. **Huang, Y., et al.** *Bitcoin Intraday Time Series Momentum.* Black Candle Reading Copy
3. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
4. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance
5. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
6. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII
7. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.* arXiv / Working Paper
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
10. **Donchian, R. D. (1960).** *High Finance in Copper.* Financial Analysts Journal, 16(6), 133–142.
11. **Yang, D., & Zhang, Q. (2000).** *Drift-Independent Volatility Estimation Based on High, Low, Open, and Close Prices.* Journal of Business, 73(3), 477–492.
12. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* J. Financial Econometrics, 7(2), 174–196.
13. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026telemachus,
  author      = {{Black Candle Research}},
  title       = {Telemachus: Round 17 Family C1 — DS-RVT / P150 Donchian Breakout × P2 Idle-Cash Carry Sweep + M1 Skorokhod + P3 Yang–Zhang HAR-RV},
  institution = {Black Candle Research},
  number      = {BCR-WP-185},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round17-c1-dsrvt-p150-donchian-carry-skorokhod-yz/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-184 Juno](./round16-p8-hydra-meta-v3-3pod-rvine100k-wic-stdlib.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-186 Phoebe →](./round17-c2-f104-kaufman-er-bc-hazard-hurst-conformal.md)
