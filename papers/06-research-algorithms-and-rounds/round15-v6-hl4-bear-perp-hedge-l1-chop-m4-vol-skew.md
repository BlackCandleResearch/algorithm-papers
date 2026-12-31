[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round15-v6-hl4-bear-perp-hedge-l1-chop-m4-vol-skew.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round15-v6-hl4-bear-perp-hedge-l1-chop-m4-vol-skew/)

# BCR-WP-174 · Bellona

**Round 15 Family V6 — HL4 Bear-Perp Crash Hedge v2 + L1/M3 Chop Gate + M4 Causal Vol-Skew Precursor Dial**

*Bellona — The Shield-Maiden of Chop-Gated Bear Perps and Skew Dials*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-174` |
| **Designation** | **Bellona** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble + daily causal lagged bear-perp hedge mark-to-market (G4 causality delta = 0.0) |
| **Universe** | BTC/USD + ETH/USD long spot core paired with unlevered (<= 0.28x) BTC bear-perp crash overlay on pre-2025 vaults; quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round15-v6-hl4-bear-perp-hedge-l1-chop-m4-vol-skew.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round15-v6-hl4-bear-perp-hedge-l1-chop-m4-vol-skew/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 12 `HL4` (`Neoptolemus`) demonstrated strong bear-market protection but bled in sideways chop (`SIDEWAYS_CHOP_24M_WHIPSAW`), motivating Round 13 `L1` (`Orthrus`). **Round 15 Family V6 (Bellona)** fuses an unlevered (`<= 0.28x`) causal **HL4 Bear-Perp Crash Hedge v2** with an **M3 Local Hurst Chop Gate** (`is_chop = btc_h < 0.48`) and the **M4 Causal Vol-Skew Crash-Precursor Risk Dial** (`compute_vol_skew_dial_v2`, throttling long exposure smoothly in `[0.40, 1.0]` when short-term realized vol or downside semi-variance skew spikes).

> *Does gating unlevered bear-perp shorts OFF during anti-persistent sideways chop (`H_t < 0.48`) and throttling long exposure via causal downside semi-variance skew (`M4`) preserve positive crash-market PnL without destroying bull compounding?*

## 2. Algorithm Specification

- **M4 Causal Vol-Skew Risk Dial (`[0.40, 1.0]`):** Compares short (`36`-bar = `6d`) vs long (`180`-bar = `30d`) 4h realized vol and downside-to-upside semi-variance ratio $\rho_{\text{skew}} = \sqrt{\overline{r_-^2} / \overline{r_+^2}}$, scaling long weights by $d_t = \operatorname{clip}(1 - 0.55(\sigma_s - 0.72)_+ - 0.25(\sigma_s/\sigma_l - 1.35)_+ - 0.22(\rho_{\text{skew}} - 1.25)_+, 0.40, 1.0)$.
- **L1/M3 Chop-Gated Bear Perp Short (`<= 0.28x`):** Activates a strictly causal lagged BTC perpetual short weight $w_t^{\text{short}} = \min(0.28, 0.50(p_{\text{bear}} - 0.50))$ ONLY when $p_{\text{bear}} > 0.68$ AND $H_{\text{BTC},t} \ge 0.48$ (and forces spot longs to `0.0` whenever the hedge is active). Blocked `7` choppy whipsaw weeks pre-2025 (`10` active hedge weeks) and `2` choppy weeks in retro (`3` active).
- **Verified Fee-Charged Overlay:** Charges exact one-way perpetual fee drag $|w_t^{\text{short}} - w_{t-1}^{\text{short}}| \cdot \max(1.5, \text{fee\_bps})/10^4$ on every short change strictly from `t-1` completed decisions.

## 3. Mathematical Formulation

### 3.1 M4 Causal Vol-Skew Crash-Precursor Dial & Chop-Gated Bear Perp Overlay

$$
\rho_{\text{skew},t} = \sqrt{\frac{\operatorname{mean}(r_s^2 \mid r_s < 0)}{\max(\operatorname{mean}(r_s^2 \mid r_s > 0), 10^{-10})}}, \qquad d_t^{\text{M4}} = \operatorname{clip}\!\left(1 - 0.55(\sigma_s - 0.72)_+ - 0.25\left(\frac{\sigma_s}{\sigma_l} - 1.35\right)_+ - 0.22(\rho_{\text{skew},t} - 1.25)_+,\; 0.40,\; 1.0\right) \tag{1}
$$

$$
w_t^{\text{short}} = \mathbf{1}\{p_{\text{bear},t} > 0.68 \;\land\; \hat{H}_{\text{BTC},t} \ge 0.48\} \cdot \min\!\left(0.28,\; 0.50(p_{\text{bear},t} - 0.50)\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\rho_{\text{skew},t}$ | Causal 6-day (`36`-bar 4h) downside-to-upside root semi-variance asymmetry ratio |
| $d_t^{\text{M4}} \in [0.40, 1.0]$ | M4 Vol-Skew risk dial (`CALM >= 0.88`, `ELEVATED_SKEW >= 0.68`, `CRASH_PRECURSOR < 0.68`) |
| $w_t^{\text{short}} \le 0.28$ | Liquidation-immune unlevered BTC bear-perp hedge gated OFF whenever $\hat{H}_{\text{BTC},t} < 0.48$ |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — VERIFIED CHOP-GATED CRASH HEDGE & POSITIVE 2025–2026 CRASH RETURN (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0135, Romano–Wolf p_adj = 0.0210, Holm (M=8) p_Holm = 0.0810. Delivered standardized notional, blocked 7 pre-2025 whipsaw weeks via H_t < 0.48 while firing 10 confirmed bear-hedge weeks, added +1.03 pp CER_5 in V7 LOO ablation, and finished positive in quarantined 2025–2026 crash stress.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Diebold, F. X., & Yılmaz, K. (2012).** *Better to Give than to Receive: Predictive Directional Measurement of Volatility Spillovers.* (DOI: `10.1016/j.ijforecast.2011.02.006`)
2. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
3. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* (DOI: `10.11517/jsaisigtwo.2019.FIN-022_14`)
4. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and HAR Models.*
5. **Ackerer, D., Hugonnier, J., & Jermann, U. (2024).** *Perpetual Futures Pricing.*
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
8. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Barndorff-Nielsen, O. E., Kinnebrock, S., & Shephard, N. (2010).** *Measuring Downside Risk — Realised Semivariance.* In Volatility and Time Series Econometrics, Oxford University Press.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026bellona,
  author      = {{Black Candle Research}},
  title       = {Bellona: Round 15 Family V6 — HL4 Bear-Perp Crash Hedge v2 + L1/M3 Chop Gate + M4 Causal Vol-Skew Precursor Dial},
  institution = {Black Candle Research},
  number      = {BCR-WP-174},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round15-v6-hl4-bear-perp-hedge-l1-chop-m4-vol-skew/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-173 Midas](./round15-v5-charon-v2-bellman-carry-kalman-statarb.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-175 Crius →](./round15-v7-titan-hydra-grand-fusion-loo-ablation.md)
