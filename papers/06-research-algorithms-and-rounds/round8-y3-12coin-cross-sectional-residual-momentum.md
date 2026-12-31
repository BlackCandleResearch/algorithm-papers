[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Antilochus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round8-y3-12coin-cross-sectional-residual-momentum/)

# BCR-WP-131 · Antilochus

**Round 8 Family Y3 — Track B 12-Coin Cross-Sectional Residual Momentum (Blitz–Huij–Martens 2011): Causal 90d OLS Market-Factor Residuals, SMA50 Breadth Gate, 5 pp Skorokhod Corridor & 1m Maker Rebalancing**

*Antilochus — The Twelve-Coin Cross-Sectional Momentum Charioteer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-131` |
| **Designation** | **Antilochus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 20:00 UTC cross-sectional OLS residual ranking (7-weekday Mon..Sun mean) + daily 20:00 UTC SMA50 breadth gate & 5 pp Skorokhod 13-simplex reflection + 1m Offset-Only Adaptive CJ Maker on a standardized notional pure-Decimal netted ledger |
| **Universe** | CANONICAL_12COIN_USD — XBTUSD, ETHUSD (trial-01/) + 10 unseen Kraken USD coins (trial-02-multiasset-pre2025/, < 2025-01-01T00:00:00Z), strict causal post-warmup admission |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Antilochus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round8-y3-12coin-cross-sectional-residual-momentum/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 5 Family K (`Terpsichore`, `standardized notional`, `REJECT`) failed because `2`-coin raw total-return rotation loaded heavily on time-varying market beta and whipped at reversals. In equities, Blitz, Huij & Martens (2011) showed that stripping market-factor beta via rolling OLS residuals eliminates beta-driven momentum crashes, while Grobys (2025) documented extreme crash risk in raw crypto cross-sectional momentum.

**Round 8 Family Y3 (Antilochus)** tests whether Blitz–Huij–Martens `90d` causal OLS residual momentum across `12` causal Kraken USD coins — paired with an adaptive Top-$`K`$ spot selector, inverse `5m`-Bipower volatility weights, a causal SMA50 cross-coin breadth gate (scaling smoothly to `100%` USD cash in crypto winters), `5 pp` Skorokhod `13`-simplex reflection, and `1m` Offset-Only Adaptive CJ Maker execution — beats raw cross-sectional momentum (`Y3_S2`) and all 6 Berger IUT controls.

> *Does stripping causal `90d` OLS market-factor beta across 12 Kraken USD coins (`Y3_P1`) outperform raw cross-sectional momentum (`Y3_S2`) and clear Objective 1 (`Holm M_R8 = 6`) or Objective 2 (`5/5` drawdown specialist)?*

## 2. Algorithm Specification

- **Causal 12-Coin Eligibility:** Coin $`i \in \{1,\dots,12\}`$ enters active set $`\mathcal{A}_t`$ strictly after `warmup_days = 180` calendar days and $`\ge 90`$ observed daily returns on its own Kraken bars (zero backfill, zero survivorship bias).
- **Rolling `90d` OLS Residual Momentum (`L = 90d`, `J = 60d`):** Fits causal OLS $`r_{i,\tau} = \hat{\alpha}_{i,t} + \hat{\beta}_{i,t} r_{M,\tau} + \hat{\varepsilon}_{i,\tau}`$ over $`\tau \in [t-89, t]`$ against the prior-day equal-active market factor $`r_{M,\tau}`$ (also tested against `BTC`-beta in `Y3_S3` and `BTC+ETH` 2-factor in `Y3_S5`), then scores standardized `J = 60d` residual drift $`S_{i,t}^{\text{res}}`$ (`J < L` avoids the OLS intercept zero-sum identity).
- **Breadth-Gated Top-$`K`$ Sizing & `5 pp` Skorokhod `13`-Simplex Corridor:** Selects $`K_t = \min(4, \lceil \vert \mathcal{A}_t\vert /3 \rceil)`$ coins with $`S_{i,t}^{\text{res}} \gt 0`$, weights by inverse `5m`-Bipower volatility ($`\sigma_{\text{target}} = 0.35`$, $`w_i \le 0.35`$), multiplies by causal cross-sectional SMA50 breadth $`B_t \in [0, 1]`$, reflects inside a `5 pp` $`L_1`$ Skorokhod deadband on $`(w_1,\dots,w_{12}, w_{\text{USD}})`$, and routes via `1m` Offset-Only Adaptive CJ Maker (`16/25 bp` maker + `5 bp` adverse queue).
- **Matrix Coverage (`245` pre-registered cells: `R8-Y3-0001..0245`):** `230 VERIFIED` + `15 EXCLUDED` (`R8-Y3-0130..0180`, insufficient full prior calendar year pre-2016) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Blitz–Huij–Martens (2011) Causal `90d` OLS Residual Score (`J = 60d`)

```math
r_{M,\tau} = \frac{1}{|\mathcal{A}_{\tau-1}|} \sum_{j \in \mathcal{A}_{\tau-1}} r_{j,\tau}, \qquad r_{i,\tau} = \hat{\alpha}_{i,t} + \hat{\beta}_{i,t}\,r_{M,\tau} + \hat{\varepsilon}_{i,\tau} \quad (\tau \in [t-89, t]) \tag{1}
```

```math
S^{\text{res}}_{i,t} = \frac{\sum_{\tau=t-J+1}^{t} \hat{\varepsilon}_{i,\tau}}{\sqrt{J}\,\max\!\left(\operatorname{std}_{90\text{d}}(\hat{\varepsilon}_i),\, 10^{-8}\right)} \tag{2}
```

### 3.2 Causal SMA50 Breadth Gate & `5 pp` Skorokhod `13`-Simplex Reflection

```math
B_t = \frac{1}{|\mathcal{A}_t|} \sum_{j \in \mathcal{A}_t} \mathbf{1}\!\left(P_{j,t} > \text{SMA}_{50\text{d},j,t}\right) \in [0, 1], \qquad \tilde{w}_{i,t} = B_t \cdot \min\!\left(0.35,\; \frac{\sigma_{\text{target}} / K_t}{\sigma_{\text{BV},60\text{d},i,t}}\right)\,\mathbf{1}\!\left(i \in \text{Top}_{K_t}^+(S^{\text{res}})\right) \tag{3}
```

```math
w_{\text{exec},t} = \Pi_{\text{Skorokhod}, 5\text{pp}}\!\left(\tilde{w}_t;\; w_{\text{exec}, t-1}\right), \qquad w_{\text{USD},t} = 1 - \sum_{i=1}^{12} w_{\text{exec},i,t} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\mathcal{A}_t, r_{M,\tau}`$ | Causal active eligible coin subset at time $`t`$ and equal-active cross-coin market factor return |
| $`\hat{\alpha}_{i,t}, \hat{\beta}_{i,t}, \hat{\varepsilon}_{i,\tau}`$ | Rolling `90d` causal OLS intercept, market-factor beta, and idiosyncratic residual for coin $`i`$ |
| $`S_{i,t}^{\text{res}}, K_t`$ | Standardized `J = 60d` residual momentum score and adaptive Top-$`K`$ slot count $`\min(4, \lceil \lvert \mathcal{A}_t \rvert / 3 \rceil)`$ |
| $`B_t, \sigma_{\text{BV},60\text{d},i,t}`$ | Causal 12-coin SMA50 trend breadth gate (`0` = 100% USD cash) and `60d` `5m`-Bipower volatility |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 Full Replacement FAIL (p_IUT = 0.9914, p_Holm (M_R8=6) = 1.0000, p_RW StepM = 1.0000, live_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist FAIL (3/5) (+19.50 pp higher DD than 12-Coin P150, -3.42 pp CER_5, zero concentration flip). Verified Breakthrough R8_DISC_5: Raw cross-sectional momentum (Y3_S2, 58,326.68, CER_5 = +16.94%, Sharpe_1d = 1.3058, 29.09% DD, STRESS46,308.16 / +13.06%) decisively beat Blitz–Huij–Martens residual momentum by +9.47 pp/yr CER_5, while the causal SMA50 breadth gate saved 28.23 pp 1m MaxDD and +12.94 pp/yr CER_5 vs always-in (R8-Y3-0228, 60.88% MaxDD, -5.47% CER_5)!
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Jegadeesh, N., & Titman, S. (1999/2001).** *Profitability of Momentum Strategies: An Evaluation of Alternative Explanations.* J. Finance, 56(2), 699–720 (`TITMAN-1999-CSMOM`, DOI: `10.1111/0022-1082.00342`).
2. **Grobys, K. (2025).** *Cryptocurrency Momentum Has (Not) Its Moments.* Financial Markets and Portfolio Management (`GROBYS-2025-CRYPTOMOM`, DOI: `10.1007/s11408-025-00474-9`).
3. **Vallois, P. (1983).** *Le problème de Skorokhod sur ℝ: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068315`).
4. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
5. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
6. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
8. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
9. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
10. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
11. **Blitz, D., Huij, J., & Martens, M. (2011).** *Residual Momentum.* Journal of Empirical Finance, 18(3), 506–521 (`BHM-2011-RESIDMOM`, DOI: `10.1016/j.jempfin.2011.01.003`).
12. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026antilochus,
  author      = {{Black Candle Research}},
  title       = {Antilochus: Round 8 Family Y3 — Track B 12-Coin Cross-Sectional Residual Momentum (Blitz–Huij–Martens 2011): Causal 90d OLS Market-Factor Residuals, SMA50 Breadth Gate, 5 pp Skorokhod Corridor \& 1m Maker Rebalancing},
  institution = {Black Candle Research},
  number      = {BCR-WP-131},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round8-y3-12coin-cross-sectional-residual-momentum/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-130 Triptolemus](./round8-y2-10coin-zero-snooping-cold-transfer.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-132 Laocoon →](./round8-y4-12coin-pca-absorption-systemic-risk.md)
