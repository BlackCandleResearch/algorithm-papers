[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Zetes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round6-p-velocity-skorokhod-corridor-trend/)

# BCR-WP-120 · Zetes

**Round 6 Family P — Signal-Velocity-Scaled Skorokhod Corridor Multi-Scale Trend**

*Zetes — The Velocity-Scaled Corridor Sprinter*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-120` |
| **Designation** | **Zetes** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC (P_P1, P_S1), 7-weekday weekly (P_S2), and 7-sleeve split (P_S3), with continuous 1m liquidation / mark accounting |
| **Universe** | Single-asset XBTUSD (primary exploratory) and frozen ETHUSD replication, Kraken spot (long-or-cash only) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Zetes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round6-p-velocity-skorokhod-corridor-trend/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 5 Family H (`R5_DISC_4`) proved that **Skorokhod nearest-boundary reflection** beat jump-to-center rebalancing by `standardized notional` while cutting fees `-39.39%` at identical `5 pp` band width — yet its constant-drift Shreve–Soner cubic-root band (`H_P1`) ballooned to `~20 pp` half-width at `80 bp` fees, causing sluggish entry into fast crypto breakouts (`standardized notional`).

Round 6 Family P incorporates **causal signal velocity** $`v_t = \vert \Delta \bar{s}_t\vert / \hat{\sigma}_{\Delta s, 60\text{d}, t-1}`$ directly into the Gârleanu–Pedersen / Shreve–Soner cubic-root corridor denominator, tightening the Skorokhod reflection boundary when trend momentum accelerates (`P_P1`) and testing an asymmetric breakout-acceleration / consolidation-buffer variant (`P_S1`):

> *Does scaling the cubic-root Skorokhod no-trade corridor inversely with causal signal velocity (`P_P1`) — and asymmetrically contracting buy boundaries on upward breakouts (`P_S1`) — cure Round 5 `H_P1`'s entry lag and outperform fixed `5 pp` Skorokhod and `Native P150` on net `CER_5`?*

## 2. Algorithm Specification

- **5-Horizon Volatility-Normalized Multi-Scale Trend Signal:**
- Across horizons $`h \in \{14, 28, 91, 182, 364\}`$ days, compute daily `60`-day sample log-return volatility $`\hat{\sigma}_{1\text{d}, t}`$ and annualized $`\hat{\sigma}_{60\text{d}, t} = \sqrt{365.25}\,\hat{\sigma}_{1\text{d}, t}`$.
- Form average standardized trend $`\bar{s}_t = \frac{1}{5}\sum_{h} (\ln P_t - \ln P_{t-h}) / (\hat{\sigma}_{1\text{d}, t}\sqrt{h})`$ and unbanded target weight $`w_t^* = \operatorname{clip}\!\left((\sigma_{\text{target}} / \hat{\sigma}_{60\text{d}, t})\max(0, \tanh(\bar{s}_t)),\; 0,\; 1\right)`$ with $`\sigma_{\text{target}} = 0.25`$.
- **Strictly Causal Normalized Signal Velocity ($`v_t, v_t^+, v_t^-`$):**
- Compute daily signal change $`\Delta \bar{s}_t = \bar{s}_t - \bar{s}_{t-1}`$ and strictly prior (`lo..t-1`, `min 10` obs, `60`-day window) standard deviation $`\hat{\sigma}_{\Delta s, 60\text{d}, t-1}`$ (floored at `1e-6`).
- Normalized velocity $`v_t = \vert \Delta \bar{s}_t\vert / \hat{\sigma}_{\Delta s, 60\text{d}, t-1}`$, directional components $`v_t^+ = \max(0, \Delta \bar{s}_t / \hat{\sigma}_{\Delta s, 60\text{d}, t-1})`$ and $`v_t^- = \max(0, -\Delta \bar{s}_t / \hat{\sigma}_{\Delta s, 60\text{d}, t-1})`$.
- **Primary Velocity-Scaled Cubic-Root Skorokhod Corridor (`P_P1`):**
- Half-width $`\delta_t = \operatorname{clip}\!\left(\kappa \left(\frac{3 c_{\text{fee}}}{2 \gamma \hat{\sigma}_{60\text{d}, t}^2 (1 + \alpha_{\text{vel}} v_t)}\right)^{1/3},\; 0.005,\; 0.25\right)`$ with $`\gamma = 5.0, \kappa = 1.0, \alpha_{\text{vel}} = 4.0`$ (sensitivity $`\alpha_{\text{vel}} \in \{2.0, 8.0\}`$).
- Applies **strict Skorokhod nearest-boundary reflection** $`u_t^+ = \operatorname{clip}(u_t^-, [w_t^* - \delta_t]_+, \min(1, w_t^* + \delta_t))`$ — zero jump-to-center overshoot.
- **Secondary Asymmetric Breakout Skorokhod (`P_S1_ASYM_BREAKOUT_SKOROKHOD`):**
- Separate lower/buy half-width $`\delta_{\text{buy}, t}`$ and upper/sell half-width $`\delta_{\text{sell}, t}`$:
- On upward acceleration ($`v_t^+ \gt 0`$): aggressively contracts buy boundary with $`\kappa_{\text{buy,up}} = 0.75, \alpha_{\text{up}} = 8.0`$.
- During sideways consolidation ($`v_t^+ = 0, v_t^- \le 1.0`$): widens both boundaries to $`\kappa_{\text{cons}} = 1.25, \alpha = 0`$ to absorb whipsaws.
- On genuine downward breakdowns ($`v_t^- \gt 1.0`$): contracts sell boundary using excess velocity $`v_t^- - 1.0`$ with $`\kappa = 1.0, \alpha_{\text{vel}} = 4.0`$.
- **Comparators (`314` pre-registered cells: `305` verified + `9` prior-year excluded):**
- Exact R5 `H_P1` reproduction (`P_CTRL_R5_CONST_DRIFT_CUBIC`), `P_CTRL_FIXED_5PP_SKOROKHOD` (`standardized notional`), `P_CTRL_WEEKLY_LINEAR`, `P_CTRL_NATIVE_P150`, matched-exposure/vol controls, and Objective-2 `P_CTRL_RISK_MATCHED_P150_CASH`.

## 3. Mathematical Formulation

### 3.1 Multi-Scale Trend Target & Causal Signal Velocity

```math
\bar{s}_t = \frac{1}{5} \sum_{h \in \{14, 28, 91, 182, 364\}} \frac{\ln P_t - \ln P_{t-h}}{\hat{\sigma}_{1\text{d}, t}\sqrt{h}}, \qquad w_t^* = \operatorname{clip}\!\left(\frac{\sigma_{\text{target}}}{\hat{\sigma}_{60\text{d}, t}}\max\!\left(0, \tanh(\bar{s}_t)\right),\; 0,\; 1\right) \tag{1}
```

```math
v_t = \frac{|\bar{s}_t - \bar{s}_{t-1}|}{\hat{\sigma}_{\Delta s, 60\text{d}, t-1}}, \qquad v_t^+ = \max\!\left(0,\; \frac{\bar{s}_t - \bar{s}_{t-1}}{\hat{\sigma}_{\Delta s, 60\text{d}, t-1}}\right), \qquad v_t^- = \max\!\left(0,\; \frac{\bar{s}_{t-1} - \bar{s}_t}{\hat{\sigma}_{\Delta s, 60\text{d}, t-1}}\right) \tag{2}
```

### 3.2 Velocity-Scaled Cubic-Root Skorokhod Half-Width (`P_P1`)

```math
\delta_t(\kappa, \alpha, v) = \operatorname{clip}\!\left(\kappa \left(\frac{3\,c_{\text{fee}}}{2\,\gamma\,\hat{\sigma}_{60\text{d}, t}^2\,(1 + \alpha\,v)}\right)^{1/3},\; 0.005,\; 0.25\right) \tag{3}
```

with primary parameters $`\kappa = 1.0`$, $`\alpha_{\text{vel}} = 4.0`$, $`\gamma = 5.0`$, satisfying exact analytical $`(c_2/c_1)^{1/3}`$ fee scaling and $`(1 + \alpha_{\text{vel}} v_t)^{-1/3}`$ velocity contraction.

### 3.3 Asymmetric Breakout-Up Corridor (`P_S1`) & Skorokhod Reflection

```math
\delta_{\text{buy}, t} = \begin{cases} \delta_t(0.75, 8.0, v_t^+), & v_t^+ > 0, \\ \delta_t(1.25, 0.0, 0), & v_t^+ = 0, \end{cases} \qquad \delta_{\text{sell}, t} = \begin{cases} \delta_t(1.0, 4.0, v_t^- - 1), & v_t^- > 1.0, \\ \delta_t(1.25, 0.0, 0), & v_t^- \le 1.0 \end{cases} \tag{4}
```

```math
L_t = \max(0, w_t^* - \delta_{\text{buy}, t}), \qquad U_t = \min(1, w_t^* + \delta_{\text{sell}, t}), \qquad u_t^+ = \operatorname{clip}\!\left(u_t^-,\; L_t,\; U_t\right) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\bar{s}_t, w_t^*`$ | 5-horizon (`14..364d`) average standardized trend score and unbanded vol-targeted weight ($`\sigma_{\text{target}}=0.25`$) |
| $`v_t, v_t^+, v_t^-`$ | Strictly causal normalized signal velocity and positive/negative directional components |
| $`\hat{\sigma}_{60\text{d}, t}, \hat{\sigma}_{\Delta s, 60\text{d}, t-1}`$ | Annualized 60d price volatility and strictly prior 60d signal-change standard deviation |
| $`c_{\text{fee}}, \gamma, \kappa, \alpha_{\text{vel}}`$ | Proportional one-way fee rate, risk aversion (`5.0`), band scale (`1.0`), and velocity sensitivity (`4.0`) |
| $`\delta_{\text{buy}, t}, \delta_{\text{sell}, t}`$ | Asymmetric lower (buy-entry) and upper (sell-exit) Skorokhod corridor half-widths |
| $`u_t^-, u_t^+`$ | Pre-decision drifted portfolio weight and post-reflection executed weight |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) (p_IUT = 0.6557, p_Holm = 1.0000, p_RW = 1.0000, Obj-1 FAIL / Obj-2 FAIL) — Verified Breakthrough R6_DISC_4: P_P1 (32,125.44, CER_5 = +14.43%, 1m MaxDD = 17.16%) beat R5 constant-drift H_P1 (27,587.03) by +4,538.41 (p_30d = 0.0856); P_S1 asymmetric breakout Skorokhod reached36,446.20 (CER_5 = +15.25%, 19.38% DD, +8,859.17 vs H_P1, p_30d = 0.0569) with consistent frozen ETHUSD transfer (25,550.41)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
2. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2012/2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance and Stochastics, 18(1), 1–37 (`GERHOLD-2012-CUBIC-TC`, DOI: `10.1007/s00780-013-0210-y`).
3. **Vallois, P. (1983).** *Le problème de Skorokhod sur $`\mathbb{R}`$: une approche avec le temps local.* Séminaire de Probabilités XVII, Lecture Notes in Mathematics 986 (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
4. **Hurst, B., Ooi, Y. H., & Pedersen, L. H. (2017).** *A Century of Evidence on Trend-Following Investing.* Journal of Portfolio Management, 44(1), 15–29 (`HOP-2017-TREND`, DOI: `10.3905/jpm.2017.44.1.015`).
5. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* Journal of Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* Journal of Portfolio Management, 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
7. **Shreve, S. E., & Soner, H. M. (1994).** *Optimal Investment and Consumption with Transaction Costs.* Annals of Applied Probability, 4(3), 609–692. DOI: `10.1214/aoap/1177004966`.
8. **Janeček, K., & Shreve, S. E. (2004).** *Asymptotic Analysis for Optimal Investment and Consumption with Transaction Costs.* Finance and Stochastics, 8(2), 181–206. DOI: `10.1007/s00780-003-0113-4`.
9. **Moreau, L., Muhle-Karbe, J., & Soner, H. M. (2017).** *Trading with Small Price Impact.* Mathematical Finance, 27(2), 350–400. DOI: `10.1111/mafi.12098` (arXiv:`1405.5125`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026zetes,
  author      = {{Black Candle Research}},
  title       = {Zetes: Round 6 Family P — Signal-Velocity-Scaled Skorokhod Corridor Multi-Scale Trend},
  institution = {Black Candle Research},
  number      = {BCR-WP-120},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round6-p-velocity-skorokhod-corridor-trend/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-119 Tiphys](./round6-o-urgency-hybrid-maker-router.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-121 Aequitas →](./round6-q-zero-mu-hrp-semicorr-min-cvar.md)
