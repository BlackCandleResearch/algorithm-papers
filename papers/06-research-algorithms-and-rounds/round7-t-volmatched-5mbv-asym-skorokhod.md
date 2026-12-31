[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Calais.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round7-t-volmatched-5mbv-asym-skorokhod/)

# BCR-WP-124 · Calais

**Round 7 Family T — Vol-Matched 5m-Bipower Asymmetric Velocity-Scaled Gârleanu–Pedersen Skorokhod Corridor & Slow-Trend Sleeve Replacement**

*Calais — The Vol-Matched Bipower Corridor Sprinter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-124` |
| **Designation** | **Calais** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC continuous Skorokhod reflection using causal 5m (300s) Bipower Variation (T_P1, T_S1, T_S3) + 7-weekday multi-sleeve netted book (T_S2, T_S2B) |
| **Universe** | Primary XBTUSD spot, 100%-frozen-parameter ETHUSD transfer, and joint XBTUSD + ETHUSD standardized notional netted multi-sleeve replacement (T_S2) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Calais.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round7-t-volmatched-5mbv-asym-skorokhod/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

In Round 6 Family P (**Zetes**), asymmetric breakout velocity-scaled Skorokhod reflection (`P_S1_ASYM_BREAKOUT_SKOROKHOD`) beat Round 5's constant-drift cubic corridor `H_P1` (**Caduceus**, `standardized notional`) by `standardized notional` (`standardized notional`, `CER_5 = +15.25%` vs `P150`'s `+15.16%`) at half the drawdown (`19.38%` vs `39.47%`) and `68%` fewer fills than Fixed `5 pp`. Yet Gate 3 forensics isolated two coupled ceilings: (1) its frozen `sigma_target = 0.25` starved average exposure to `~22.09%` vs `P150`'s natural `~35%` volatility budget, and (2) daily close-to-close `60d` volatility inflated on isolated jump bars, distorting both target weights and cubic-root corridor widths.

**Round 7 Family T (Calais)** resolves both ceilings by lifting risk budgets to match `P150` (`sigma_target = 0.35` in `T_P1`, `0.50` in `T_S1`), replacing close-to-close volatility with jump-robust strictly causal **`5m` Barndorff-Nielsen & Shephard Bipower Variation** $`\hat{\sigma}_{\text{BV},60\text{d},t}`$, testing 2nd-order signal curvature (`T_S3`), and testing `T_P1` as a low-drawdown multi-sleeve replacement for `49.14%`-MaxDD `Weekly Linear` (`T_S2`).

> *Does matching `P150`'s `0.35` volatility budget and upgrading to jump-robust `5m` Bipower continuous volatility enable Asymmetric Velocity Skorokhod reflection to clear Objective 1 (`Holm M_R7 = 6`) or Objective 2 (`P150 + Cash`) on `BTC` with positive frozen `ETH` transfer and superior multi-sleeve slow-trend replacement?*

## 2. Algorithm Specification

- **Strictly Causal `5m` Bipower Continuous Volatility (`FamilyTFrozenConfig`):** Computes daily `24h` Bipower Variation strictly from true adjacent `300s` (`5m`) log-returns (`min_5m_adj_pairs_per_day = 144` of `288`, zero gap fabrication) averaged over trailing `60d` (`min_bv_valid_days = 30`, daily floor `1e-8`, annualized via $`\sqrt{365.25}`$).
- **5-Horizon Continuous-Vol Trend Signal:** $`h \in \{14, 28, 91, 182, 364\}`$ days (`t >= 364` warmup), scaled by $`\hat{\sigma}_{\text{BV},1\text{d},60,t}\sqrt{h}`$ and mapped through $`\max(0, \tanh(\bar{s}_t^{\text{BV}}))`$ to target risk budgets $`\sigma_{\text{target}} = 0.35`$ (`T_P1`), `0.50` (`T_S1`), or `0.25` (`T_CTRL_R6_P_S1_25` exact `exact-zero` repro).
- **Asymmetric Velocity & Curvature Corridor:** Risk aversion $`\gamma = 5.0`$, bounds $`[\delta_{\min}, \delta_{\max}] = [0.005, 0.25]`$, strictly prior-window (`t-1`) `60d` velocity and curvature normalization (`vel_vol_floor = 1e-6`, `min_vel_obs = 10`). Buy side tightens strongly on upward velocity ; sell side activates on breakdowns beyond `1.0σ` . `T_S3` activates 2nd-order curvature $`\beta_{\text{accel}} = 2.0`$. Execution enforces **Skorokhod nearest-boundary reflection ONLY**.
- **Multi-Sleeve Replacement (`T_S2` & `T_S2B`):** On the single `standardized notional` shared-cash netted Decimal ledger (`BTC + ETH + USD`), `T_S2` replaces `(BTC, ETH) Weekly Linear` with `(BTC, ETH) T_P1` (`25%` each alongside `P150`); `T_S2B` equal-weights all `6` sleeves (`1/6` each).
- **Matrix Coverage (`308` pre-registered cells: `R7-T-0001..0308`):** `299` verified + `9` ETH `early_2016_2018` prior-year warmup excluded (`0` failed, `0` skipped, `0` blocked).

## 3. Mathematical Formulation

### 3.1 Strictly Causal `5m` Bipower Continuous Volatility ($`\hat{\sigma}_{\text{BV},60\text{d},t}`$)

```math
BV_{1\text{d},t} = \frac{\pi}{2}\frac{288}{M_{\text{adj},t}}\sum_{j} |r_{5\text{m},j}|\,|r_{5\text{m},j-1}|, \qquad \hat{\sigma}_{\text{BV},1\text{d},60,t} = \max\!\left(\sqrt{\frac{1}{|\mathcal{V}_t|}\sum_{v \in \mathcal{V}_t} v},\; 10^{-8}\right), \qquad \hat{\sigma}_{\text{BV},60\text{d},t} = \sqrt{365.25}\,\hat{\sigma}_{\text{BV},1\text{d},60,t} \tag{1}
```

### 3.2 Vol-Matched 5-Horizon Target Weight, Velocity & 2nd-Order Curvature

```math
s_{h,t}^{\text{BV}} = \frac{\ln P_t - \ln P_{t-h}}{\hat{\sigma}_{\text{BV},1\text{d},60,t}\sqrt{h}}, \qquad \bar{s}_t^{\text{BV}} = \frac{1}{5}\sum_{h \in \{14,28,91,182,364\}} s_{h,t}^{\text{BV}}, \qquad w_t^*(\sigma_{\text{target}}) = \operatorname{clip}\!\left(\frac{\sigma_{\text{target}}}{\hat{\sigma}_{\text{BV},60\text{d},t}}\max\!\left(0,\;\tanh(\bar{s}_t^{\text{BV}})\right),\; 0,\; 1\right) \tag{2}
```

```math
v_t^\pm = \max\!\left(0,\; \frac{\pm(\bar{s}_t^{\text{BV}} - \bar{s}_{t-1}^{\text{BV}})}{\hat{\sigma}_{\Delta s,60\text{d},t-1}}\right), \qquad a_t = \max\!\left(0,\; \frac{|\Delta^2 \bar{s}_t^{\text{BV}}|}{\hat{\sigma}_{\Delta^2 s,60\text{d},t-1}}\right) \tag{3}
```

### 3.3 Asymmetric Velocity-Curvature Cubic-Root Skorokhod Corridor

```math
\delta_{\text{buy},t} = \operatorname{clip}\!\left(\kappa_{\text{buy},t}\left(\frac{3 c_{\text{fee}}}{2\gamma \hat{\sigma}_{\text{BV},60\text{d},t}^2 \left(1 + \alpha_{\text{buy},t} v_t^+ + \beta_{\text{accel}} a_t\right)}\right)^{1/3},\; 0.005,\; 0.25\right) \tag{4}
```

```math
\delta_{\text{sell},t} = \operatorname{clip}\!\left(\kappa_{\text{sell},t}\left(\frac{3 c_{\text{fee}}}{2\gamma \hat{\sigma}_{\text{BV},60\text{d},t}^2 \left(1 + \alpha_{\text{sell},t} \tilde{v}_t^- + \beta_{\text{accel}} a_t\right)}\right)^{1/3},\; 0.005,\; 0.25\right), \qquad u_t^+ = \operatorname{clip}\!\left(u_t^-,\; \max(0, w_t^* - \delta_{\text{buy},t}),\; \min(1, w_t^* + \delta_{\text{sell},t})\right) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`BV_{1\text{d},t}, \hat{\sigma}_{\text{BV},60\text{d},t}`$ | Daily `5m` adjacent Bipower Variation and annualized `60d` jump-robust continuous volatility |
| $`\bar{s}_t^{\text{BV}}, w_t^*(\sigma_{\text{target}})`$ | 5-horizon standardized continuous-vol trend score and frictionless target weight (`0.35` primary / `0.50` high) |
| $`v_t^+, v_t^-, a_t`$ | Strictly $`\mathcal{F}_{t-1}`$-scaled upward/downward signal velocity and 2nd-order signal curvature (`T_S3`) |
| $`\delta_{\text{buy},t}, \delta_{\text{sell},t}`$ | Asymmetric cubic-root singular-control no-trade half-widths bounded in `[0.50 pp, 25.0 pp]` |
| $`u_t^-, u_t^+`$ | Pre-rebalance drifted portfolio weight and post-reflection executed weight (Skorokhod minimal displacement) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) (Obj-1 FAIL, Obj-2 FAIL; p_IUT = 0.3259, p_Holm (M_R7=6) = 1.0000, p_RW StepM = 0.5282) — Verified Breakthrough R7_DISC_3: T_P1 compounded to 63,627.61 (CER_5 = +18.64%, 1m MaxDD = 23.55%), beating all 7 IUT controls on point CER_5 (min ΔCER_5 = +1.27 pp/yr) and adding an exact +27,181.41 over R6 P_S1; high-budget T_S1 (0.50) beat Native P150 in terminal USD on BOTH BTC (94,723.71) AND frozen ETH (51,689.96)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
2. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance and Stochastics, 18(1), 1–37 (`GERHOLD-2012-CUBIC-TC`, DOI: `10.1007/s00780-013-0210-y`).
3. **Muhle-Karbe, J., Reppen, M., & Soner, H. M. (2017).** *A Primer on Portfolio Choice with Small Transaction Costs.* Annu. Rev. Financ. Econ., 9, 301–331 (arXiv:`1612.01302`, DOI: `10.48550/arXiv.1612.01302`).
4. **Vallois, P. (1983).** *Le problème de Skorokhod sur $`\mathbb{R}`$: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
5. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
6. **Scaillet, O., Treccani, A., & Trevisan, C. (2018/2020).** *High-Frequency Jump Analysis of the Bitcoin Market.* J. Financ. Econom., 18(2), 209–232 (`R668-0071`, DOI: `10.1093/jjfinec/nby013`).
7. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
8. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
9. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
10. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
11. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
12. **Shreve, S. E., & Soner, H. M. (1994).** *Optimal Investment and Consumption with Transaction Costs.* Annals of Applied Probability, 4(3), 609–692 (DOI: `10.1214/aoap/1177004966`).
13. **Moreau, L., Muhle-Karbe, J., & Soner, H. M. (2017).** *Trading with Small Price Impact.* Mathematical Finance, 27(2), 350–400 (DOI: `10.1111/mafi.12098`, arXiv:`1405.5123`).
14. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scand. J. Stat., 6(2), 65–70 (`JSTOR 4615733`). · **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026calais,
  author      = {{Black Candle Research}},
  title       = {Calais: Round 7 Family T — Vol-Matched 5m-Bipower Asymmetric Velocity-Scaled Gârleanu–Pedersen Skorokhod Corridor \& Slow-Trend Sleeve Replacement},
  institution = {Black Candle Research},
  number      = {BCR-WP-124},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round7-t-volmatched-5mbv-asym-skorokhod/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-123 Diomedes](./round7-s-clean-moq-mincvar-chop-sprt.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-125 Sophrosyne →](./round7-u-wasserstein-dro-cvar-and-nco.md)
