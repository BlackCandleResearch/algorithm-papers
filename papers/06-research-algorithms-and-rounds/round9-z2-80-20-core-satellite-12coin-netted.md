[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round9-z2-80-20-core-satellite-12coin-netted.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round9-z2-80-20-core-satellite-12coin-netted/)

# BCR-WP-136 · Menelaus

**Round 9 Family Z2 — Track B Institutional 80/20 Core-Satellite 12-Coin Netted Portfolio: Ring-Fenced BTC+ETH Apex Core + Capped 10-Coin Unseen Altcoin Satellite**

*Menelaus — The Ring-Fenced Eighty-Twenty Coalition Steward*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-136` |
| **Designation** | **Menelaus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly 80% BTC+ETH Core (Z1_P1 7-weekday Mon..Sun mean, KKT <= 7.18e-11) + daily 20:00 UTC 20% 10-coin unseen Altcoin Satellite (T_S1 Skorokhod + Y3_S2 Raw XSec Top-4 + SMA50 breadth gate) + zero-decay ER_20d Chop-Damped Vol-SPRT + 5 pp Skorokhod deadband + 1m Offset-Only Adaptive CJ Maker inside ONE standardized notional pure-Decimal 12-coin netted ledger |
| **Universe** | Canonical 12-Coin Kraken USD Spot (trial-01/ XBTUSD, ETHUSD Core + certified trial-02-multiasset-pre2025/ 10 unseen altcoins LTCUSD, XRPUSD, BCHUSD, XLMUSD, ADAUSD, LINKUSD, ATOMUSD, DOTUSD, SOLUSD, AVAXUSD with 180d causal post-listing warmup, 0 backfill, < 2025-01-01T00:00:00Z) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round9-z2-80-20-core-satellite-12coin-netted.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round9-z2-80-20-core-satellite-12coin-netted/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 8 exposed an institutional multi-asset allocation paradox:

- **`Y5_P1` (`Agamemnon`, `standardized notional`, `+6.03% CER_5`, `14.06%` MaxDD):** Symmetric `12`-coin `24`-sleeve NCO allocated `10/12 = 83.3%` of sleeve slots to higher-churn, lower-compounding altcoins, starving `BTC+ETH` Core by `standardized notional` vs `Static 4-Sleeve BTC+ETH`.
- **Unseen Altcoin Dispersion Engines Worked Strongly:** `Y2_S2` (`Triptolemus` `T_S1` Skorokhod) earned `+11.28% CER_5` (`standardized notional`) cold with zero retuning across `10` unseen `trial-02` coins (`10/10` profitable), and `Y3_S2` (`Antilochus` Raw Cross-Sectional Momentum Top-4 + `SMA50` breadth gate) delivered `+16.94% CER_5` (`standardized notional`, `Sharpe = 1.3058`).

**Round 9 Family Z2 (Menelaus)** cures symmetric altcoin dilution by ring-fencing `80%` structural capital for the `BTC+ETH` Apex Core (`Z1_P1`) and capping the `10`-coin unseen Altcoin Satellite at `20%` inside a single `standardized notional` pure-`Decimal` 12-coin netted account (`core_r9/`), audited via a `exact-zero`-residual 6-arm LOO bridge (`Z2_A1..A6`).

> *Does ring-fencing an institutional `80/20` Core-Satellite partition (`80%` `BTC+ETH` Apex Core + `20%` `50/50` `T_S1` Skorokhod / `Y3_S2` Raw XSec Top-4 + `SMA50` breadth Satellite) inside one `standardized notional` pure-`Decimal` netted account cure Round 8's altcoin dilution and earn Black Candle's first-ever 12-coin Objective-2 Drawdown-Specialist qualification?*

## 2. Algorithm Specification

- **Structural `80/20` Core-Satellite Partition (`0` Backfill, `180d` Causal Post-Listing Warmup):**
- **Core (`80%`):** `Z1_P1` `BTC+ETH` Apex Core (secondaries test `R7 S_P1` Core in `Z2_S1`/`Z2_S2`, `75/25` and `85/15` splits in `Z2_S3`/`Z2_S4`, and `Z1_S1` `Y1_A5` Pure NCO Core in `Z2_S5`).
- **Capped `10`-Coin Unseen Altcoin Satellite (`20%`):** Equal `50/50` blend of `T_S1` Vol-Matched `5m`-Bipower Asymmetric-Velocity Skorokhod (`10` unseen `trial-02` coins, mean `8.20` causally active coins over `2019–2024`) and `Y3_S2` Raw Cross-Sectional Momentum Top-4 (`60d` formation inverse-vol weights) gated by causal `SMA50` breadth. During altcoin bear winters, causal `SMA50` breadth and `T_S1` zero-flooring automatically park unused satellite weight in USD cash without forcing sales of the `80%` Core.
- **Portfolio Crisis Guard, Shared-Cash Netting & Offset-Only CJ Maker:** Zero-decay `ER_20d` Chop-Damped Vol-SPRT + `5 pp` Skorokhod deadband routed via Offset-Only Adaptive CJ `1m` Maker (`77.57%` passive fill rate) on `core_r9/`.
- **Unpruned Matrix Coverage (`210` pre-registered cells: `R9-Z2-0001..0210`):** `207 VERIFIED` + `3 EXCLUDED` (`R9-Z2-0168..0170`, insufficient full prior-year ETH 2015) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Ring-Fenced `80/20` Core-Satellite Partition & Capped Unseen Altcoin Satellite

$$
w_{\text{total},t} = B_{\text{core}} \cdot w_{\text{core}}(t;\,\text{BTC, ETH}) + B_{\text{sat}} \cdot w_{\text{sat}}(t;\,\mathcal{A}_{10}(t^-)), \qquad (B_{\text{core}}, B_{\text{sat}}) = (0.80, 0.20) \tag{1}
$$

$$
w_{\text{sat}}(t) = \tfrac{1}{2}\,w_{T\_S1,\mathcal{A}_{10}}(t) + \tfrac{1}{2}\,w_{\text{RawXSecTop4,SMA50},\mathcal{A}_{10}}(t), \qquad \sum_{i \in \mathcal{A}_{10}(t^-)} w_{\text{sat},i}(t) \le 1 \tag{2}
$$

where coin $i$ enters $\mathcal{A}_{10}(t^-)$ strictly after standardized notional $ completed UTC days post-Kraken-listing (`core_r9/`, zero backfill).

### 3.2 Portfolio Execution Guard & Shared-Cash Netting

$$
w_{\text{exec},t} = m_{\text{ChopSPRT},t} \cdot \Pi_{\text{Skorokhod},5\text{pp}}\!\left(w_{\text{total},t}\right), \qquad \Delta q_{a,t}^{\text{net}} = \text{target\_qty}_{a,t}(w_{\text{exec},a,t}) - q_{a,t^-} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $B_{\text{core}}, B_{\text{sat}}$ | Structural Core-Satellite capital budgets (`0.80` Core / `0.20` Satellite; sensitivity tested at `75/25` and `85/15`) |
| $\mathcal{A}_{10}(t^-)$ | Strictly causal active set of unseen `trial-02` altcoins with $\ge 180\text{d}$ completed Kraken listing history |
| $w_{T\_S1}, w_{\text{RawXSecTop4,SMA50}}$ | `5m`-Bipower Asym-Velocity Skorokhod trend weights and `60d` Raw Cross-Sectional Momentum Top-4 (`SMA50`-gated) weights |
| $m_{\text{ChopSPRT},t}, \Delta q_{a,t}^{\text{net}}$ | Portfolio Chop-Damped Vol-SPRT multiplier and single-account netted asset order quantity (`core_r9/`) |

## 5. Governance & Research Firewall

- **Status:** CONTINUE RESEARCH (EXPLORATORY) / QUALIFIED_DRAWDOWN_SPECIALIST — Objective-1 Full Replacement FAIL (p_IUT = 0.3722, p_Holm (M_R9=6) = 1.0000, p_RW StepM = 0.3722, live_enabled = false, deployment_authority = false); Objective-2 Lower-Drawdown Specialist PASS (5/5) (First-Ever 12-Coin Multi-Asset Qualifier across Rounds 1–9, cumulative 6/47). Verified Breakthrough R9_DISC_2: Compounded to 53,746.70 (CER_5 = +20.33%, Sharpe_1d = 1.5280, 1m MaxDD = 21.38%, -14.58 pp vs Static 4-Sleeve; COST_STRESS =47,745.48 / +18.34%), beating symmetric 12-coin Equal-Active 24-Sleeve (27,828.72) by +25,917.98, clearing standardized notional / +4.75 pp (p_30d = 0.0384) vs 4-Sleeve + Cash with 0 concentration flips (ex_top_3 = +1.85 pp, ex_2023 = +2.57 pp), while Z2_S2 (S_P1 Core + Raw XSec Sat) hit standardized notional (+21.50% CER_5).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (`ESFAHANI-KUHN-2018-WDRO`, DOI: `10.1007/s10107-017-1172-1`).
2. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (`LW-2004-SHRINK`, DOI: `10.3905/jpm.2004.110`).
3. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
4. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (`DGU-2005-ONEOVERN`, DOI: `10.1093/rfs/hhm075`).
5. **Jegadeesh, N., & Titman, S. (1999/2001).** *Profitability of Momentum Strategies: An Evaluation of Alternative Explanations.* J. Finance, 56(2), 699–720 (`TITMAN-1999-CSMOM`, DOI: `10.1111/0022-1082.00342`).
6. **Grobys, K. (2025).** *Cryptocurrency Momentum Has (Not) Its Moments.* Financial Markets and Portfolio Management (`GROBYS-2025-CRYPTOMOM`, DOI: `10.1007/s11408-025-00474-9`).
7. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (`ACERBI-2002-ES`, DOI: `10.1016/S0378-4266(02)00283-2`).
8. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (`CUZ-2005-CDAR`, DOI: `10.1142/S0219024905002767`).
9. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (`R668-0229`, DOI: `10.1111/jofi.12080`).
10. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18, 1–37 (`GERHOLD-2012-CUBIC-TC`, DOI: `10.1007/s00780-013-0210-y`).
11. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII (`VALLOIS-1983-SKOROKHOD`).
12. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
13. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in Volatility.* Rev. Econ. Stat., 89(4), 701–720 (`ABD-2007-HARCJ`, DOI: `10.1162/rest.89.4.701`).
14. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (`R668-0200`, DOI: `10.1111/jofi.12513`).
15. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (`CDJ-2018-OBSIGNALS`).
16. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
17. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
18. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
19. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`).
20. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`).
21. **Patton, A., Politis, D. N., & White, H. (2009).** *Automatic Block-Length Selection Correction.* Econom. Rev., 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
22. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
23. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements (`LDP-2020-NCO`, SSRN: `3469961`).
24. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (`RU-2000-CVAR`, DOI: `10.21314/JOR.2000.038`).
25. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (`PARKINSON-1980-RANGE`, DOI: `10.1086/296071`).
26. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill (`KAUFMAN-1995-ER`).
27. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (`PR-1994-STATBOOT`, DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026menelaus,
  author      = {{Black Candle Research}},
  title       = {Menelaus: Round 9 Family Z2 — Track B Institutional 80/20 Core-Satellite 12-Coin Netted Portfolio: Ring-Fenced BTC+ETH Apex Core + Capped 10-Coin Unseen Altcoin Satellite},
  institution = {Black Candle Research},
  number      = {BCR-WP-136},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round9-z2-80-20-core-satellite-12coin-netted/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-135 Idomeneus](./round9-z1-apex-core-nco-l2wdro-wklin-vm1-maker-sprt.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-137 Peleus →](./round9-z3-regime-breadth-core-sat-l2-and-10000path-stress.md)
