[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round17-c4-asymmetric-trim-reentry-hartilt-v1-carry-sweep.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round17-c4-asymmetric-trim-reentry-hartilt-v1-carry-sweep/)

# BCR-WP-188 · Pomona

**Round 17 Family C4 — AsymmetricTrimExitPolicy + ReentryStateMachineC2c + HarTiltM3Sizer × V1 Velocity + P2 Carry Sweep**

*Pomona — The Pruning Orchard-Keeper of Asymmetric Profit Trims and Staged Convexity*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-188` |
| **Designation** | **Pomona** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4h headline bar clock with 3-day rebalance cadence (cross-checked across 1h, 4h, 1d; G4 causality delta = 0.0) |
| **Universe** | 3-asset liquid crypto universe (BTC/USD, ETH/USD, SOL/USD) on strictly pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round17-c4-asymmetric-trim-reentry-hartilt-v1-carry-sweep.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round17-c4-asymmetric-trim-reentry-hartilt-v1-carry-sweep/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Symmetric take-profit caps destroy crypto right-tail convexity (as proved honestly by `Tweak_3D` in Stage C, which lost `-6.14 pp CER_5`), yet leaving parabolic blow-off tops completely untrimmed invites brutal post-climax givebacks. **Round 17 Family C4 (Pomona)** pairs Black Candle's Personal Bot **`HarTiltM3Sizer`** (asymmetric `1.5D + 0.5U` downside-tilted HAR-RV + `M3` consecutive-bar storm clustering) and **vol-climax gated `AsymmetricTrimExitPolicy`** (trimming `35%` of position ONLY when unrealized gain `>= +25%` AND rolling 30-day volatility z-score `>= +2.5 sigma`) with **`V1` velocity** and **`P2` idle-cash carry sweep**. `C4` produced **Round 17's `#1` pre-2025 ending wealth (`standardized notional`, `standardized notional` sweep)**, **`#2` `CER_5 = +31.68%`**, strongest Romano–Wolf `p_adj = 0.0075` / Holm `p = 0.0280`, and **`#2` quarantined 2025–2026 crash wealth (`standardized notional`)**!

> *Can combining downside-tilted `HarTiltM3` volatility sizing with volatility-climax-gated asymmetric profit trims improve `R16 P2`'s risk-adjusted wealth without clipping secular bull-market convexity?*

## 2. Algorithm Specification

- **`HarTiltM3Sizer` Asymmetric Downside Volatility (`compute_har_tilt_vol_series`):** Weights negative squared log-returns `1.5x` vs positive `0.5x` (`q_tilt = 1.5 r^2` if `r < 0` else `0.5 r^2`, unbiased under symmetry) across `1d/7d/28d` HAR windows (`0.35 / 0.40 / 0.25`), then inflates by `M3` consecutive-shock storm clustering (`sqrt(1 + 0.45 * tanh(z_m3 / 2))`) immune to isolated 1-bar wicks.
- **Vol-Climax Gated `AsymmetricTrimExitPolicy` (`Tweak_2C` Verified):** Locks `35%` of open exposure strictly when unrealized position gain `>= +25%` AND rolling 30-day vol z-score `vol_z >= +2.5 sigma` (firing selectively during blow-off euphorias without touching orderly trends), preserving right-tail skewness (`+1.267`) while outperforming `CTRL_R16_P2` by `+9.67 pp CER_5`.
- **Multi-Timeframe & Quarantine Proof:** On `4h` (`hl_spot_4bp`), `C4` turns `standardized notional` into **`standardized notional`** (`53.56x` turnover, `2.95%/yr` fee drag, `30.25%` MaxDD, `+17.84%` WF OOS), dominating `1h` (`standardized notional`, `+14.50% CER_5`, `92.06x` turnover) and improving MaxDD by `-20.91 pp` over `1d` (`51.16%` DD, `+25.24% CER_5`), while finishing positive at **`standardized notional`** (`21.13%` DD) in quarantined `2025–2026` crash stress.

## 3. Mathematical Formulation

### 3.1 `HarTiltM3` Downside-Tilted HAR-RV, Storm Clustering & Vol-Climax Asymmetric Trim

$$
q^{\text{tilt}}_t = \begin{cases} 1.5\,r_t^2, & r_t < 0 \\ 0.5\,r_t^2, & r_t \ge 0 \end{cases}, \qquad \sigma_{\text{HAR-tilt},t} = \sqrt{B_y\cdot\left(0.35\,\bar{q}_{1d,t} + 0.40\,\bar{q}_{7d,t} + 0.25\,\bar{q}_{28d,t}\right)} \tag{1}
$$

$$
\sigma^{\text{eff}}_{t} = \operatorname{clip}\!\left(\sigma_{\text{HAR-tilt},t}\sqrt{1 + 0.45\,\tanh\!\left(\frac{z^{\text{M3}}_{t}}{2}\right)},\; 0.15,\; 3.20\right), \qquad z^{\text{M3}}_t = \overline{z_{\text{shock},\tau}\cdot z_{\text{shock},\tau-1}} \tag{2}
$$

$$
w^{\text{post-trim}}_{i,t} = \begin{cases} 0.65\,w_{i,t}, & \frac{C_{i,t} - C^{\text{entry}}_{i}}{C^{\text{entry}}_{i}} \ge 0.25 \;\land\; z^{\text{vol}}_{i,t} \ge 2.5 \\ w_{i,t}, & \text{otherwise} \end{cases} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $q^{\text{tilt}}_t, \sigma^{\text{eff}}_t$ | Asymmetric downside-tilted (`1.5D + 0.5U`) squared log-return and `M3` storm-inflated effective annualized volatility |
| $z^{\text{M3}}_t$ | Trailing mean consecutive shock-product `z_shock[t] * z_shock[t-1]`, zero on isolated 1-bar wicks and positive during multi-bar volatility storms |
| $z^{\text{vol}}_{i,t}$ | Rolling 30-day z-score of effective volatility gating the `35%` `AsymmetricTrimExitPolicy` profit trim |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #1 R17 PRE-2025 WEALTH (242,262.96), #2 CER_5 (+31.68%) & STRONGEST BOOTSTRAP/RW p (0.0035 / 0.0075) (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0035, Romano–Wolf p_adj = 0.0075, Holm (M=8) p_Holm = 0.0280 (< 0.05). Pre-2025 4h242,262.96 (255,984.82 sweep), CER_5 = +31.68% (+9.67 pp vs CTRL_R16_P2 +22.01%), Sharpe = 1.7864, MaxDD = 30.25%, WF 2022–24 OOS CER_5 = +17.84%; quarantined retro 2025–202611,028.02 (21.13% DD, #2 R17 retro wealth).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Cesarone, F., Corradini, M., & Tardella, F. (2026).** *Semivariance and Semivolatility in Portfolio Selection: A Unified Framework.* arXiv / Working Paper
2. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
3. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance
4. **Daniel, K., & Moskowitz, T. J. (2014).** *Momentum Crashes.* J. Financ. Econ.
5. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
6. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII
7. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.* Int. J. Theor. Appl. Finance
8. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.* arXiv / Working Paper
9. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
10. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
11. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* J. Financial Econometrics, 7(2), 174–196.
12. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Rev. Econ. Stat., 97(3), 683–697.
13. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pomona,
  author      = {{Black Candle Research}},
  title       = {Pomona: Round 17 Family C4 — AsymmetricTrimExitPolicy + ReentryStateMachineC2c + HarTiltM3Sizer × V1 Velocity + P2 Carry Sweep},
  institution = {Black Candle Research},
  number      = {BCR-WP-188},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round17-c4-asymmetric-trim-reentry-hartilt-v1-carry-sweep/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-187 Thalia](./round17-c3-proven-oscillators-mama-svapo-sqzmom-frontier-v3.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-189 Hemera →](./round17-c5-multiclock-1d-4h-1h-fusion-btc-hazard.md)
