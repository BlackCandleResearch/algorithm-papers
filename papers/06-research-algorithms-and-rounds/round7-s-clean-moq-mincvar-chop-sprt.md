[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Diomedes.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round7-s-clean-moq-mincvar-chop-sprt/)

# BCR-WP-123 · Diomedes

**Round 7 Family S — Clean Pre-Registered M + O + Q Institutional Core: Zero-Mean Min-CVaR / HRP + Urgency Hybrid 1m Maker + Chop-Damped Vol-SPRT**

*Diomedes — The Disciplined Vanguard of Drawdown Defense*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-123` |
| **Designation** | **Diomedes** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 4-simplex zero-mean CVaR_0.95 allocation (7-weekday Mon..Sun mean) + 4h breakout / 1m stop urgency maker routing + daily 20:00 UTC Chop-Damped Vol-SPRT crisis guard on a single standardized notional shared-cash netted Decimal ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot across 4 productive sleeves (BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN) (long-or-cash only) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Diomedes.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round7-s-clean-moq-mincvar-chop-sprt/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

In Round 6 (`R6_DISC_1`), exact `exact-zero`-residual leave-one-out ablation across Family R (**Jason**) proved that Pillar `N`'s `20%` GAS-EVT volatility cap imposed `standardized notional` of bull-market drag (`GATE_N_OWN_TAIL_VOL == FAIL`), whereas the clean 3-pillar **`M + O + Q`** stack (`R_ABL_NO_GAS_VOL`, `R6-R-0028`) achieved the all-time 6-round record `CER_5 = +21.00%` (`standardized notional`, `Sharpe_1d = 1.4679`, `1m MaxDD = 24.67%`). Simultaneously, Round 6 Family Q (**Aequitas**) showed zero-mean Rockafellar–Uryasev `Min-CVaR_0.95` LP (`Q_S1`, `+20.73% CER_5`, `+20.35%` under `COST_STRESS`) outperformed HRP under severe friction, while Round 6's `2,000`-path stress suite exposed that un-damped asymmetric Page–CUSUM (`M_P1`, **Ajax**) suffered whipsaw false alarms in `SIDEWAYS_CHOP_24M_WHIPSAW` (`59.60%–64.80%` survival).

**Round 7 Family S (Diomedes)** formally pre-registers the clean 3-pillar `M + O + Q` architecture inside `Holm M_R7 = 6` with **zero Pillar `N` volatility cap**, pairing Zero-Mean `CVaR_0.95` LP (`S_P1`) / HRP Semicorrelation (`S_S1`) and Urgency Hybrid `1m` Post-Only Maker (`O`) with `core_r7/`'s **Chop-Damped Volatility-Normalized Wald SPRT Guard** (using strictly causal multi-scale Kaufman Efficiency Ratios $`ER_{20\text{d}}, ER_{60\text{d}}`$).

> *Does pre-registering the pruned 3-pillar `M + O + Q` core — upgrading allocation to zero-mean `CVaR_0.95` LP and replacing un-damped CUSUM with `ER_20d`/`ER_60d` Chop-Damped Vol-SPRT — clear Objective 1 (Full Replacement under `Holm M_R7 = 6`) or Objective 2 (Drawdown-Reduction Specialist vs simulated `4-Sleeve + Cash` with no `ex_top_3`/`ex_best_year` concentration flip) while curing `SIDEWAYS_CHOP_24M_WHIPSAW`?*

## 2. Algorithm Specification

- **4-Sleeve Cross-Asset Netted Book (`FamilySFrozenConfig`):** `(BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN)` on a single `standardized notional` shared-cash pure-`Decimal` ledger (`core_r7/`), netting opposing internal sleeve flows at `exact-zero` fee before external order dispatch.
- **Pillar `Q` Zero-Mean Allocation (`\hat{\mu} \equiv \mathbf{0}` on $`\Delta_4`$):**
- **Primary (`S_P1_CLEAN_MOQ_MINCVAR_SPRT`):** Trailing `126`-day demeaned sleeve net returns $`\tilde{X}_\tau = X_\tau - \bar{X}`$, Rockafellar–Uryasev `CVaR_0.95` (`alpha = 0.95`) + amortized `L1` turnover penalty (`c_one_way / 13.0`), box bounds `[0.10, 0.55]^4`, solved via `scipy.optimize.linprog(method="highs-ds")` with hard primal-dual KKT tolerance `< 1e-10` and `HOLD_ACTUAL` tie-break (`1e-12`), filtered through a `5 pp` Skorokhod L1 nearest-boundary deadband.
- **Secondary 1 (`S_S1_CLEAN_MOQ_HRP_SPRT`):** `126`-day blended Ledoit–Wolf + Estrada downside semicovariance (`0.50 / 0.50`, `min_shrinkage_delta = 0.15`, `var_floor = 1e-8`) + single-linkage HRP recursive bisection + `5 pp` Skorokhod deadband (direct pre-registered upgrade of Round 6 `R_ABL_NO_GAS_VOL`).
- **Secondary 2 (`S_S2_CLEAN_MOQ_NO_GUARD`):** Identical to `S_P1` with `m_t == 1.0` identically, isolating the exact bull-market opportunity cost of the Chop-Damped Vol-SPRT guard.
- **Pillar `O` Execution (Urgency Hybrid `1m` Post-Only Maker):** Scheduled weekly/corridor rebalances use `T_hor = 60m` (`3600s`) post-only limits (`5 bp` offset, `eps_queue = 5 bp` / `15 bp` stress, strict pass-through `<` / `>`, `25 bp` Kraken starter maker / `16 bp` Pro40 / `80 bp` fallback); `4h` P150 breakouts use tight `T_hor = 15m` (`900s`) post-only limits; `1m` `2*ATR14` protective stops cross immediately via `100%` taker (`T_hor = 0m`).
- **Upgraded Pillar `M` (`ChopDampedVolSPRTGuard`, `core_r7/`):**
- Strict base-vs-executed weight separation (`w_exec = m_t * w_base`, zero `0.5^k` decay).
- Strictly $`\mathcal{F}_{t-1}`$ `60d` volatility (`sigma_floor = 0.005`, `init = 0.02`), Wald SPRT drift test $`H_0: \mu_{0,z} = 0.0`$ vs $`H_1: \mu_{1,z} = -0.50`$, bounds $`B_1 = \ln(0.90/0.05) \approx 2.8904`$ (`alpha_1=0.05, beta_1=0.10`) and $`B_2 = \ln(0.95/0.01) \approx 4.5539`$ (`alpha_2=0.01, beta_2=0.05`), drawdown gates `(dd_1, dd_2) = (0.12, 0.22)`, multipliers `(0.50, 0.25)`, and `10`-day stepwise smooth recovery (`dd_deep_hold = 0.25`, `dd_deep_override = 0.35`).
- Multi-scale Kaufman Efficiency Ratios (`er_window = 20`, `er_long_window = 60`, `er_long_warmup = 30`, `er_floor = 0.18`, `er_full = 0.34`, `eta_gate_min = 0.20`, `chop_decay_boost = 0.50`, flash override `z_flash = 3.0`) damp false-alarm LLR accumulation during zero-drift sideways whipsaw while preserving instant flash-crash and directional bear protection.
- **Matrix Coverage (`305` pre-registered cells: `R7-S-0001..0305`):** `288` verified + `15` pre-warmup excluded + `2` Hyperliquid missing-feed blocked (`0` failed, `0` skipped).

## 3. Mathematical Formulation

### 3.1 Clean 3-Pillar `M + O + Q` Composition

```math
w_{\text{exec},t} = m_{\text{ChopSPRT},t} \cdot \Pi_{\text{Skorokhod},5\text{pp}}\!\left[ w_{\text{Zero-}\mu,t}(Q) \right] \longrightarrow \mathcal{R}_{\text{Urgency-15m/60m-Maker}}(O) \tag{1}
```

### 3.2 Zero-Mean Rockafellar–Uryasev `CVaR_0.95` Linear Program (`S_P1`, $`\hat{\mu} \equiv \mathbf{0}`$)

Over trailing $`W = 126`$ demeaned daily `20:00 UTC` sleeve net returns $`\tilde{X}_\tau = X_\tau - \bar{X}`$:

```math
\min_{w \in [0.10, 0.55]^4, \, \mathbf{1}^\top w = 1, \, \zeta, \, u \ge 0} \; \zeta + \frac{1}{(1 - 0.95) W} \sum_{\tau=1}^{W} u_\tau + \frac{c_{\text{one\_way}}}{13.0} \|w - w_{\text{prev}}\|_1 \qquad \text{s.t.} \quad -\tilde{X}_\tau^\top w - \zeta - u_\tau \le 0 \tag{2}
```

### 3.3 Multi-Scale Kaufman Efficiency Ratio & Chop-Damped Volatility-Normalized SPRT

```math
ER_{W,t} = \frac{\left|\sum_{k=0}^{W-1} r_{t-k}\right|}{\sum_{k=0}^{W-1} |r_{t-k}|} \in [0, 1], \qquad ER_{\text{eff},t} = \min\!\left(ER_{20\text{d},t},\; ER_{60\text{d},t}\right) \tag{3}
```

```math
\eta_{\text{chop},t} = \begin{cases} 1.0, & \text{if } z_t \le -3.0 \;\text{(flash bypass)}, \\ 0.0, & \text{else if } N_{20\text{d},t} \ge 0 \;\lor\; N_{60\text{d},t} \ge 0 \;\text{(unless deep bear override)}, \\ \max\!\left(\operatorname{clip}\!\left(\frac{ER_{\text{eff},t} - 0.18}{0.34 - 0.18},\; 0,\; 1\right),\; 0.50\,\mathbf{1}_{DD_t \ge 0.35 \land N_{60\text{d},t} < 0}\right), & \text{otherwise.} \end{cases} \tag{4}
```

```math
\Delta L_t^{\text{raw}} = (\mu_{1,z} - \mu_{0,z})\!\left(z_t - \frac{\mu_{0,z} + \mu_{1,z}}{2}\right), \qquad \Delta L_t = \begin{cases} \eta_{\text{chop},t}\,\Delta L_t^{\text{raw}}, & \Delta L_t^{\text{raw}} > 0, \\ \Delta L_t^{\text{raw}}\!\left(1 + 0.50(1 - \eta_{\text{chop},t})\right), & \Delta L_t^{\text{raw}} \le 0, \end{cases} \qquad L_t = \max(0,\; L_{t-1} + \Delta L_t) \tag{5}
```

State 2 (`0.25x`) triggers iff $`L_t \ge B_2 \land DD_t \ge 0.22 \land (\eta_{\text{chop},t} \ge 0.20 \lor \text{flash})`$; State 1 (`0.50x`) triggers iff $`L_t \ge B_1 \land DD_t \ge 0.12 \land (\eta_{\text{chop},t} \ge 0.20 \lor \text{flash})`$. Step-up recovery advances one tier after `10` consecutive healthy days (`L_t < 0.50 B_1` with `DD_t < 0.25` or positive `10d` trend, OR `10d` trend $`\gt 0`$, OR chop-calm `ER_eff < 0.18 & DD_t < 0.22 & z_t > -1.0`).

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`w_{\text{Zero-}\mu,t}, w_{\text{exec},t}`$ | Unthrottled 4-sleeve risk-parity / Min-CVaR base weights and guard-scaled executed weights |
| $`\tilde{X}_\tau, \zeta, u_\tau`$ | Demeaned daily sleeve net returns (`W = 126`), Value-at-Risk auxiliary variable, and excess-loss epigraph slacks |
| $`ER_{20\text{d},t}, ER_{60\text{d},t}, ER_{\text{eff},t}`$ | Strictly causal 20-day, 60-day, and effective minimum Kaufman directional efficiency ratios |
| $`\eta_{\text{chop},t} \in [0, 1]`$ | Continuous chop-damping factor suppressing LLR buildup in oscillatory sideways regimes |
| $`z_t, DD_t, L_t, B_1, B_2`$ | $`\mathcal{F}_{t-1}`$ vol-standardized log-return, causal drawdown, reflected Wald/Page LLR, and tier thresholds (`2.8904`, `4.5539`) |

## 5. Governance & Research Firewall

- **Status:** CONTINUE RESEARCH (EXPLORATORY) / QUALIFIED_DRAWDOWN_SPECIALIST (Exploratory) — Objective-1 Full Replacement FAIL (p_IUT = 0.1813, p_Holm (M_R7=6) = 1.0000, p_RW StepM = 0.3483, live_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist PASS (5/5) — FIRST-EVER pre-registered primary across Rounds 1–7 (1 / 35) to pass all 5/5 Objective-2 drawdown-specialist & ex_top_3/ex_best_year checks
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* Journal of Banking & Finance, 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
2. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
3. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification: How Inefficient is the 1/N Portfolio Strategy?* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
4. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
5. **BCR Internal Controlled Replication (HRP vs Ledoit–Wolf).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
6. **Vallois, P. (1983).** *Le problème de Skorokhod sur $`\mathbb{R}`$: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068318`).
7. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Statistical Science, 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
8. **Howard, S. R., Ramdas, A., McAuliffe, J., & Sekhon, J. (2021).** *Time-uniform, nonparametric, nonasymptotic confidence sequences.* Ann. Stat., 49(2), 1055–1080 (`HRMS-2021-CONFSEQ`, DOI: `10.1214/20-AOS1991`).
9. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011/2012).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* Theory Probab. Appl., 56(3), 457–484 (`R668-0195`, DOI: `10.1137/S0040585X97985534`).
10. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
11. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
12. **Avellaneda, M., & Stoikov, S. (2008).** *High-Frequency Trading in a Limit Order Book.* Quant. Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
13. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (`CONT-KUKANOV-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
14. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
15. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
16. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
17. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
18. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* Journal of Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
19. **López de Prado, M. (2016).** *Building Diversified Portfolios that Outperform Out of Sample.* J. Portf. Manag., 42(4), 59–69 (`LDP-2016-HRP`, DOI: `10.3905/jpm.2016.42.4.059`).
20. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`, ISBN `978-0070340022`).
21. **Estrada, J. (2008).** *Mean-Semivariance Behavior: Downside Risk and Capital Asset Pricing.* Int. Rev. Econ. Finance, 16(2), 169–185 (DOI: `10.1016/j.iref.2005.03.003`).
22. **Wald, A. (1945).** *Sequential Tests of Statistical Hypotheses.* Ann. Math. Stat., 16(2), 117–186 (DOI: `10.1214/aoms/1177731118`). · **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scand. J. Stat., 6(2), 65–70 (`JSTOR 4615733`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026diomedes,
  author      = {{Black Candle Research}},
  title       = {Diomedes: Round 7 Family S — Clean Pre-Registered M + O + Q Institutional Core: Zero-Mean Min-CVaR / HRP + Urgency Hybrid 1m Maker + Chop-Damped Vol-SPRT},
  institution = {Black Candle Research},
  number      = {BCR-WP-123},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round7-s-clean-moq-mincvar-chop-sprt/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-122 Jason](./round6-r-unified-hf-stack-and-2000path-stress.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-124 Calais →](./round7-t-volmatched-5mbv-asym-skorokhod.md)
