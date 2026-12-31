[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round15-v1-y6-v2-cubic-skorokhod-h3-adaptive-atr.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round15-v1-y6-v2-cubic-skorokhod-h3-adaptive-atr/)

# BCR-WP-169 · Pelops

**Round 15 Family V1 — R8-Y6 v2 + M1 Signal-Velocity-Scaled Cubic Skorokhod Corridor + H3 Adaptive ATR Stops**

*Pelops — The Ivory-Shouldered Charioteer of Velocity-Scaled Corridors*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-169` |
| **Designation** | **Pelops** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 4h completed OHLCV + 1m intrabar adaptive ATR stop fills (G4 causality delta = 0.0) |
| **Universe** | 2-coin liquid core (BTC/USD, ETH/USD) on pre-2025 sealed Kraken vaults (2019-01-01 to 2024-12-31, HOLDOUT_CUTOFF_TS = 1735689600); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round15-v1-y6-v2-cubic-skorokhod-h3-adaptive-atr.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round15-v1-y6-v2-cubic-skorokhod-h3-adaptive-atr/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 8's live out-of-sample winner `R8-Y6-0043` (`Leucothea`) relied on a static `5%` L1 deadband and fixed trend rules under high retail taker fees. **Round 15 Family V1 (Pelops)** upgrades `R8-Y6` to a genuine Custom Math V2 architecture by replacing the static deadband with the **M1 Signal-Velocity-Scaled Cubic Skorokhod No-Trade Corridor** (`compute_skorokhod_halfwidth_v2`, `apply_skorokhod_reflection_v2`), driving entries from **H2 v2 unclipped multi-horizon asymmetric trend** (`18/60/180`-bar `4h`), and attaching **H3 v2 Hurst- and crisis-adaptive ATR stops** (`[1.6, 3.4] * ATR14`) alongside `ChopDampedVolSPRTGuard` across Hyperliquid Spot (`4 bp`) and all four canonical fee tiers.

> *Does replacing static 5% rebalancing bands with a fee-, variance-, and signal-velocity-scaled cubic Skorokhod reflection corridor plus regime-adaptive ATR stops deliver higher net pre-2025 `CER_5` and Sharpe than both `CTRL_R8_Y6_V1` and `CTRL_VOL_TARGET_BTC` while preserving crash resilience?*

## 2. Algorithm Specification

- **Core V2 Upgrade (`M1` Cubic Skorokhod):** Computes per-asset no-trade half-width $\delta_{i,t} \in [0.025, 0.22]$ from fee rate $c_{\text{fee}}$, realized annualized variance $\sigma_{i,t}^2$, and 24-hour causal signal velocity $|v_{i,t}|$ (`gamma = 4.0`, `kappa = 0.85`, `s_min = 0.05`). Small drifts inside $|w^* - w| \le \delta$ are suppressed (`86` trades blocked at `hl_spot_4bp`, `113` at `kraken_80bp`), while protective exits to zero bypass reflection (`force_exit_zero = True`).
- **Unclipped Entry & Protective Stops (`H2 v2` + `H3 v2`):** Allocates $w_{i,t}^{\text{raw}} = \min(0.55, \operatorname{clip}(0.26 / \max(\sigma_i, 0.20), 0.12, 0.55) \cdot m_{\text{SPRT}} \cdot \min(1.15, 0.85 + 0.35 \cdot \text{trend}_i))$ whenever `trend_score > 0.05`, protected by 1-minute intrabar stops at $P_{\text{fill}} - k_{\text{ATR}} \cdot \text{ATR}_{14}$ where $k_{\text{ATR}} \in [1.6, 3.4]$ widens in persistent trends ($H_t > 0.56$) and tightens under elevated crisis probability or high volatility.
- **Causality & Accounting Seal:** Strictly causal (`G4` prefix-invariance delta = `0.0`), `exact-zero` ledger conservation residual across all 7 weekday schedules and all 4 fee schedules (`SEED_R15 = 20261245`).

## 3. Mathematical Formulation

### 3.1 M1 Signal-Velocity-Scaled Cubic Skorokhod Corridor & H3 v2 Adaptive ATR Stop

$$
\delta_{i,t} = \operatorname{clip}\!\left(\kappa \left(\frac{3 c_{\text{fee}}}{2 \gamma \max(\sigma_{i,t}^2, 0.04) \max(|v_{i,t}|, s_{\min})}\right)^{1/3},\; \delta_{\min},\; \delta_{\max}\right) \tag{1}
$$

$$
w_{i,t}^{\text{exec}} = \begin{cases} 0, & w_{i,t}^* \le 10^{-6} \text{ (forced exit)} \\ w_{i,t^-} , & |w_{i,t}^* - w_{i,t^-}| \le \delta_{i,t} \\ \operatorname{clip}(w_{i,t}^* - \operatorname{sgn}(w_{i,t}^* - w_{i,t^-}) \delta_{i,t}, 0, 1), & |w_{i,t}^* - w_{i,t^-}| > \delta_{i,t} \end{cases} \tag{2}
$$

$$
k_{\text{ATR}}(t) = \operatorname{clip}\!\left(2.4 + 1.2 (H_{i,t} - 0.50) - 0.90 \max(0, p_{\text{crisis}} - 0.20) - 0.35 \max(0, \sigma_{i,t} - 0.80),\; 1.6,\; 3.4\right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\delta_{i,t}$ | M1 cubic Skorokhod no-trade half-width (`kappa = 0.85`, `gamma = 4.0`, `s_min = 0.05`, `[0.025, 0.22]`) |
| $c_{\text{fee}}, \sigma_{i,t}, v_{i,t}$ | One-way fee rate (`fee_bps / 10,000`), causal annualized vol, and 6-bar (24h) fast-trend z-score velocity |
| $k_{\text{ATR}}(t), H_{i,t}$ | H3 v2 regime-adaptive ATR14 stop multiplier (`[1.6, 3.4]`) conditioned on causal Variance-Ratio Local Hurst $H_{i,t}$ |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — #1 R15 PRE-2025 CER_5 & SHARPE (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0110, Romano–Wolf p_adj = 0.0170 (< 0.05 vs 50/50 B&H), Holm (M=8) p_Holm = 0.0770 (conservative FWER non-significant at 0.05). Top Round 15 risk-adjusted performance: standardized notional, CER_5 = +17.50%, Sharpe = 1.3216, MaxDD_1m = 29.85% (beating CTRL_R8_Y6_V1 +1.53% by +15.97 pp and CTRL_VOL_TARGET_BTC +14.27% by +3.23 pp), plus #1 quarantined 2025–2026 crash wealth.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ. (DOI: `10.1146/annurev-financial-110716-032534`)
2. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch. (DOI: `10.1007/s00780-013-0213-6`)
3. **Vallois, P. (1983).** *Le problème de Skorokhod sur $\mathbb{R}$: une approche avec le temps local.* Séminaire de Probabilités XVII
4. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.* Int. J. Theor. Appl. Finance
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
7. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
8. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Shreve, S. E., & Soner, H. M. (1994).** *Optimal Investment and Consumption with Transaction Costs.* Annals of Applied Probability, 4(3), 609–692.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026pelops,
  author      = {{Black Candle Research}},
  title       = {Pelops: Round 15 Family V1 — R8-Y6 v2 + M1 Signal-Velocity-Scaled Cubic Skorokhod Corridor + H3 Adaptive ATR Stops},
  institution = {Black Candle Research},
  number      = {BCR-WP-169},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round15-v1-y6-v2-cubic-skorokhod-h3-adaptive-atr/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-168 Vulcan](./round13-l8-multiscale-aum-delay-5x5-placebo-audit.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-170 Phineus →](./round15-v2-z1-v2-local-hurst-core-satellite.md)
