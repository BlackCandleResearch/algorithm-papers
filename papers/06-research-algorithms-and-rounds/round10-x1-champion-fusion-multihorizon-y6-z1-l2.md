[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round10-x1-champion-fusion-multihorizon-y6-z1-l2.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round10-x1-champion-fusion-multihorizon-y6-z1-l2/)

# BCR-WP-143 · Asclepius

**Round 10 Family X1 — Track A Champion Fusion (R8-Y6-0043 + R9-Z1-0025) & Multi-Horizon 1h/4h/1d Trend Core**

*Asclepius — The Multi-Horizon Champion Fusion and Climax Falsifier*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-143` |
| **Designation** | **Asclepius** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Multi-horizon 1h fast breakout/climax profit-lock + 4h P150 + 1d 20:00 UTC slow macro / Weekly Linear / T_S1 Skorokhod + weekly 50/50 NCO + l2-WDRO SOCP (7-weekday mean) on one standardized notional pure-Decimal netted ledger |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot (trial-01/, strictly < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + real 2017–2018 -84% crash OOS + 5 quarantined non-qualifying 2025–2026 retro cells |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round10-x1-champion-fusion-multihorizon-y6-z1-l2.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round10-x1-champion-fusion-multihorizon-y6-z1-l2/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Following the Stage-2 `2025–2026` Holdout Unseal where **`R8-Y6-0043`** (`T_S1` Skorokhod + `PCA-AR` + empirical L2) and **`R9-Z1-0025`** (`Weekly Linear` + non-capping `V_M1` HAR-CJ+GAS) were the sole `5/5` true-OOS Objective-2 winners, **Round 10 Family X1 (Asclepius)** fused both certified champions into a 6-sleeve `BTC+ETH` book and tested adding a strictly causal `1h / 4h / 1d` multi-horizon trend hierarchy (`1h` `3*ATR` climax profit-lock + `96h` confirmed breakout + `1d` slow macro filter) under unified `core_r10/`.

> *Does fusing the two live OOS winners (`Y6 + Z1`) with a fast `1h` climax profit-lock and `1d` macro filter improve pre-2025 `CER_5` and crisis resilience, or does fast `1h` profit-taking truncate parabolic crypto trend convexity?*

## 2. Algorithm Specification

- **Horizon 1 (`1h + 4h` Fast Breakout & Climax Profit-Lock):** Base `4h` `P150` (`150`-bar high entry, `75`-bar low exit, `0.20 / RV60_4h`, `2.0*ATR14_4h` `1m` stop), augmented with:
- *`1h` Climax Profit-Lock:* When open run-up `>= 3.0 * ATR14_4h` and completed `1h` close breaks below prior `36h` Donchian low, exits early (re-entering only on `24h` high reclaim while `4h P150` stays active).
- *`1h` Confirmed Volatility Breakout:* When `4h P150` is flat, `1d` macro breadth `>= 0.75`, `close > SMA60_4h`, `96h` high breakout, `ER_24h >= 0.40`, and `RV48_1h <= 1.10`, enters at `0.75x` base sizing.
- **Horizon 2 & 3 (`Y6 + Z1` Core Fusion):** Combines `T_S1` (`5m`-Bipower Asymmetric-Velocity Skorokhod) + `Weekly Linear` (`365d` tangent weight) + `50/50 NCO + l2-WDRO` SOCP (`KKT < 1e-10`) + `PCA-AR` + non-capping `V_M1` `[0.25, 1.00]` + `Chop-Damped Vol-SPRT` + empirical L2 CJ Maker.
- **Unpruned Matrix (`206` cells, `R10-X1-0001..0206`):** `198` pre-2025 verified + `5` quarantined non-qualifying retro + `3` excluded (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Champion Fusion 6-Simplex `50/50` Semicorrelation NCO + $\ell_2$-WDRO SOCP

$$
w_{\text{alloc},t} = \tfrac{1}{2}\,w_{\text{NCO}}\!\left(\Sigma_{\text{LW+Down},126\text{d}}\right) + \tfrac{1}{2}\,w_{\ell_2\text{-WDRO}}\!\left(\text{CVaR}_{0.95},\,\varepsilon_W = 0.00075\right), \qquad \hat{\mu} \equiv \mathbf{0} \tag{1}
$$

### 3.2 Causal `1h` Climax Profit-Lock Trigger (Falsified Mechanism)

$$
\text{Exit}_{1\text{h}}(t) = \mathbf{1}\!\left(P_t - P_{\text{entry}} \ge 3.0\,\text{ATR}_{14,4\text{h}}(t)\right) \cdot \mathbf{1}\!\left(C_{1\text{h},t} < \min_{1 \le j \le 36} L_{1\text{h},t-j}\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\Sigma_{\text{LW+Down},126\text{d}}$ | `50/50` Ledoit–Wolf shrunk covariance + downside semicovariance over trailing `126d` demeaned sleeve returns |
| $\varepsilon_W$ | Euclidean `1`-Wasserstein ambiguity ball radius (`0.00075`) |
| $\text{ATR}_{14,4\text{h}}(t)$ | Causal `14`-bar `4h` Average True Range at timestamp $t$ |
| $C_{1\text{h},t},\, L_{1\text{h},t-j}$ | Completed `1h` close and trailing `36h` bar lows strictly prior to decision timestamp $t$ |

## 5. Governance & Research Firewall

- **Status:** REJECT (HONEST ZERO-TUNING MECHANISM FALSIFICATION) — Objective-1 FAIL (p_IUT = 0.8178 / 0.8255 / 0.8321, Holm M=6 = 1.0000, RW StepM = 0.8375); Objective-2 FAIL (3/5) (33,218.11, CER_5 = +12.81%, Sharpe = 1.1496, 1m MaxDD = 18.37%, -17.59 pp vs benchmark, -1,683.72 vs RM+Cash). Verified Discovery R10_DISC_4: Exact Zero-Residual LOO bridge proved 1h 3*ATR climax profit-locking truncated parabolic right tails by standardized notional vs pure Y6+Z1 fusion, directly motivating Round 11 H2's asymmetric no-clip hierarchy.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* Math. Program., 171(1–2), 115–166 (DOI: `10.1007/s10107-017-1172-1`).
2. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* BCR Validation & Microstructure Monograph (`HRP-VALIDATION-LOCAL`).
3. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* J. Portf. Manag., 30(4), 110–119 (DOI: `10.3905/jpm.2004.110`).
4. **Daniel, K., & Moskowitz, T. J. (2016).** *Momentum Crashes.* J. Financ. Econ., 122(2), 221–247 (DOI: `10.3386/w20439`).
5. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* Rev. Financ. Stud., 22(5), 1915–1953 (DOI: `10.1093/rfs/hhm075`).
6. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* J. Bank. Financ., 26(7), 1487–1503 (DOI: `10.1016/S0378-4266(02)00283-2`).
7. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1), 13–58 (DOI: `10.1142/S0219024905002767`).
8. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
9. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* Finance Stoch., 18, 1–37 (DOI: `10.1007/s00780-013-0210-y`).
10. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII, LNM 986, 227–239 (DOI: `10.1007/BFb0068318`).
11. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* J. Financ. Econom., 2(1), 1–37 (DOI: `10.1093/jjfinec/nbh001`).
12. **Andersen, T. G., Bollerslev, T., & Diebold, F. X. (2007).** *Roughing It Up: Including Jump Components in Volatility.* Rev. Econ. Stat., 89(4), 701–720 (DOI: `10.1162/rest.89.4.701`).
13. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (DOI: `10.1111/jofi.12513`).
14. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (DOI: `10.1080/1350486X.2018.1434009`).
15. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (DOI: `10.1007/s11579-016-0162-z`).
16. **Avellaneda, M., & Stoikov, S. (2008).** *High-frequency trading in a limit order book.* Quant. Finance, 8(3), 217–224 (DOI: `10.1080/14697680701381228`).
17. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (DOI: `10.1214/23-STS894`).
18. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
19. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
20. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
21. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
22. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (DOI: `10.1017/9781108883658`, SSRN `3469961`).
23. **Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012).** *Time Series Momentum.* J. Financ. Econ., 104(2), 228–250 (DOI: `10.1016/j.jfineco.2011.11.003`).
24. **Patton, A. J., & Sheppard, K. (2015).** *Good Volatility, Bad Volatility: Signed Jumps and the Persistence of Volatility.* Rev. Econ. Stat., 97(3), 683–697 (DOI: `10.1162/REST_a_00503`).
25. **Kritzman, M., Li, Y., Page, S., & Rigobon, R. (2011).** *Principal Components as a Measure of Systemic Risk.* J. Portf. Manag., 37(4), 112–126 (DOI: `10.3905/jpm.2011.37.4.112`).
26. **Creal, D., Koopman, S. J., & Lucas, A. (2013).** *Generalized Autoregressive Score Models with Applications.* J. Appl. Econom., 28(5), 777–795 (DOI: `10.1002/jae.1279`).
27. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
28. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026asclepius,
  author      = {{Black Candle Research}},
  title       = {Asclepius: Round 10 Family X1 — Track A Champion Fusion (R8-Y6-0043 + R9-Z1-0025) \& Multi-Horizon 1h/4h/1d Trend Core},
  institution = {Black Candle Research},
  number      = {BCR-WP-143},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round10-x1-champion-fusion-multihorizon-y6-z1-l2/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-142 Alcyoneus](./holdout-unseal-2025-2026-single-shot-oos-evaluation.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-144 Calypso →](./round10-x2-flat-only-mean-reversion-and-tbill-attribution.md)
