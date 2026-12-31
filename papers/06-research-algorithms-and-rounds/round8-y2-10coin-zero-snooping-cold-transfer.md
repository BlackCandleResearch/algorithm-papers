[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Triptolemus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round8-y2-10coin-zero-snooping-cold-transfer/)

# BCR-WP-130 · Triptolemus

**Round 8 Family Y2 — Track B 10-Coin Zero-Snooping Cold Out-of-Universe Transfer (trial-02): 100%-Frozen Round 7 Champions Across 10 Unseen Kraken USD Coins**

*Triptolemus — The Unseen-Universe Cold-Transfer Envoy*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-130` |
| **Designation** | **Triptolemus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Strictly causal post-warmup weekly/daily 20:00 UTC multi-coin portfolio & per-coin evaluation (7-weekday Mon..Sun mean) + 4h breakout / 1m maker execution on a single standardized notional pure-Decimal netted ledger |
| **Universe** | TRIAL02_10COIN_UNSEEN_PORTFOLIO — 10 strictly unseen Kraken USD coins (LTC, XRP, BCH, XLM, ADA, LINK, ATOM, DOT, SOL, AVAX; 0% XBTUSD/ETHUSD overlap; Stage-0 certified trial-02-multiasset-pre2025/, 21,570,381 pre-2025 rows) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Triptolemus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round8-y2-10coin-zero-snooping-cold-transfer/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Across Rounds 1–7, all `19,578` direct-lineage / `76,559` full-archive evaluations touched the reused 2-coin `trial-01/` (`XBTUSD` + `ETHUSD`) dataset, severely deflating Tier-3/Tier-4 DSR. To measure genuine out-of-universe generalization free of 7-round data-snooping bias, Stage 0 constructed a blind-sanitized `10`-coin pre-2025 vault (`trial-02-multiasset-pre2025/`, `50/50` CSVs, `0` rows `>= 1735689600`, `XBTUSD`/`ETHUSD` fail-closed rejected).

**Round 8 Family Y2 (Triptolemus)** transfers Round 7's `100%`-frozen champions (`S_P1` Min-CVaR + Urgency Maker + Chop-SPRT, `U_S1` Semicorrelation NCO, `T_S1`/`T_P1` Vol-Matched `5m`-Bipower Skorokhod, and `P150`) cold with **zero retuned parameters** onto all `10` unseen `trial-02` coins — both as a single `standardized notional` causal multi-coin portfolio and individually across all `10` coins and Early (`2013–2018`) vs Late (`2019–2021`) listing cohorts.

> *When 100%-frozen Round 7 champions (`S_P1`, `U_S1`, `T_S1/T_P1`, `P150`) are transferred cold with zero retuning and zero BTC/ETH overlap onto 10 unseen Kraken USD coins under strict causal listing eligibility, do they preserve positive after-cost compounding across all 10 coins and clear Objective 1 (`Holm M_R8 = 6`) or Objective 2 (`5/5` drawdown specialist)?*

## 2. Algorithm Specification

- **Strict Unseen Universe Firewall (`assert_strictly_unseen_trial02_universe`):** Fail-closed rejects `XBTUSD` and `ETHUSD`, ensuring `0%` overlap with `trial-01/` and `0` prior `trial-02` search trials.
- **Causal Listing & Warmup Eligibility Operator (`core_r8/`):** Coin $`i`$ activates sleeve $`s(i)`$ strictly after its own Kraken history meets full warmup (`180d` & `>= 180` `4h` bars for `P150`/Buy&Hold; `365d` for `Weekly Linear`; `364d` for `5m`-Bipower Skorokhod; plus `+126d` post-signal-warmup unpadded return history before entering `S_P1` Min-CVaR or `U_S1` NCO active set $`\mathcal{A}_t`$). Pre-listing / pre-warmup sleeves receive exact weight `0.0` (`exact-zero` trades, zero price backfill, zero survivorship bias).
- **Dimension-Consistent Frozen Box Bounds:** $`(w_{\min}(d), w_{\max}(d)) = (0.40/d, \min(0.85, 2.20/d))`$ reduces identically to Round 7 `S_P1`'s `(0.10, 0.55)` at $`d = 4`$ while preserving strict feasibility across $`d \in \{2,\dots,20\}`$ (`max_kkt = 6.66e-16`).
- **Evaluation Grid (`260 / 260 VERIFIED`, `R8-Y2-0001..0260`):**
- 10-coin unseen netted `standardized notional` portfolio (`Y2_P1`, `Y2_S1`, `Y2_S2`, `Y2_S2B`, `Y2_S3`, Berger IUT controls, `Y2_CTRL_RISK_MATCHED_10COIN_P150_CASH`, and `NO_MAKER` / `NO_CHOP_SPRT` ablations) across 5 Kraken cost tiers (`COST_0_BPS`, `COST_26_BPS`, `COST_40_BPS`, `COST_80_BPS`, `COST_STRESS`).
- `100` individual per-coin cold-transfer cells (`10` coins × `5` strategies × `2` cost tiers) + `16` Early (`LTC, XLM, XRP, BCH, ADA`) vs Late (`ATOM, LINK, DOT, SOL, AVAX`) listing-cohort cells.

## 3. Mathematical Formulation

### 3.1 Causal Multi-Coin Eligibility Operator (`Zero Backfill`, `Zero Survivorship Bias`)

```math
\mathcal{I}_{\text{elig}, i, s}(t) = \mathbf{1}\!\left(t \ge t_{\text{list}, i} + \Delta_{\text{warmup}, s}\right), \qquad \mathcal{A}_t = \left\{i \in \mathcal{U}_{\text{trial-02}} : \mathcal{I}_{\text{elig}, i}(t) = 1\right\}, \qquad w_{s(i), t} \equiv 0 \;\; \forall\, i \notin \mathcal{A}_t \tag{1}
```

### 3.2 Dimension-Consistent Frozen Zero-Mean `Min-CVaR_0.95` Transfer (`Y2_P1`)

Over $`d_t = \vert \mathcal{S}_t\vert`$ active post-warmup sleeves and trailing $`W = 126`$ demeaned sleeve returns $`\tilde{X}_\tau`$:

```math
\min_{w \in [w_{\min}(d_t),\, w_{\max}(d_t)]^{d_t}, \, \mathbf{1}^\top w = 1, \, \zeta, \, u \ge 0} \; \zeta + \frac{1}{0.05\,W} \sum_{\tau=1}^{W} u_\tau + \frac{c}{13}\|w - w_{\text{prev}}\|_1 \qquad \text{s.t.} \quad -\tilde{X}_\tau^\top w - \zeta - u_\tau \le 0 \tag{2}
```

```math
w_{\min}(d_t) = \frac{0.40}{d_t}, \qquad w_{\max}(d_t) = \min\!\left(0.85,\, \frac{2.20}{d_t}\right), \qquad w_{\text{exec},t} = m_{\text{ChopSPRT},t} \cdot \Pi_{\text{Skorokhod},5\text{pp}}(w_{\text{base},t}) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\mathcal{U}_{\text{trial-02}}, \mathcal{A}_t`$ | 10 strictly unseen Kraken USD coins (`0%` BTC/ETH) and the causal active eligible subset at time $`t`$ |
| $`t_{\text{list},i}, \Delta_{\text{warmup},s}`$ | First observed Kraken bar timestamp for coin $`i`$ and sleeve-specific causal warmup duration (`180d/364d/365d + 126d`) |
| $`w_{\min}(d_t), w_{\max}(d_t)`$ | Dimension-consistent active-subspace box bounds matching Round 7 `(0.10, 0.55)` identically at $`d_t = 4`$ |
| $`m_{\text{ChopSPRT},t}`$ | Zero-decay Chop-Damped Vol-SPRT crisis multiplier frozen identically from Round 7 (`0` retuned parameters) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 Full Replacement FAIL (p_IUT = 0.7177, p_Holm (M_R8=6) = 1.0000, p_RW StepM = 1.0000, live_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist FAIL (2/5) (authoritative synchronized Phase 3 verdict; +8.37 pp higher DD vs 10-Coin P150, -0.25 pp CER_5, ex_top_3 flip). Verified Breakthrough R8_DISC_2: With 0 retuned parameters, 0 prior trial-02 search trials, and 0% BTC/ETH overlap, BOTH frozen S_P1 (20,201.29, +6.25% CER_5, Cold_1 DSR = 0.9751, Cold_4 DSR = 0.8175) and frozen T_S1 Skorokhod (29,790.70, +11.28% CER_5, 22.60% DD, Cold_4 DSR = 0.9456) finished profitable and beat standalone P150 on Ending USD across all 10 / 10 unseen coins, while beating 10-coin Buy & Hold by +113.44 pp/yr CER_5 (p_30d = 0.0012)!
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
2. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
3. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
4. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
5. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
6. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
7. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18, 1–37 (`GERHOLD-2012-CUBIC-TC`, DOI: `10.1007/s00780-013-0210-y`).
8. **Vallois, P. (1983).** *Le problème de Skorokhod sur ℝ: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`, DOI: `10.1007/BFb0068315`).
9. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
10. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
11. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
12. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
13. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
14. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
15. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
16. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
17. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
18. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (`LDP-2020-NCO`, DOI: `10.1017/9781108883658`, SSRN: `3469961`).
19. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
20. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`, ISBN: `978-0070340022`).
21. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026triptolemus,
  author      = {{Black Candle Research}},
  title       = {Triptolemus: Round 8 Family Y2 — Track B 10-Coin Zero-Snooping Cold Out-of-Universe Transfer (trial-02): 100%-Frozen Round 7 Champions Across 10 Unseen Kraken USD Coins},
  institution = {Black Candle Research},
  number      = {BCR-WP-130},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round8-y2-10coin-zero-snooping-cold-transfer/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-129 Telamon](./round8-y1-apex-nco-l2wdro-skorokhod-maker-sprt.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-131 Antilochus →](./round8-y3-12coin-cross-sectional-residual-momentum.md)
