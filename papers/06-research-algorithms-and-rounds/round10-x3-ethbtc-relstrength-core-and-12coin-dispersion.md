[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round10-x3-ethbtc-relstrength-core-and-12coin-dispersion.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round10-x3-ethbtc-relstrength-core-and-12coin-dispersion/)

# BCR-WP-145 · Dioscuri

**Round 10 Family X3 — Track C Causal ETH/BTC Log-Ratio Relative-Strength Core Tilt & 12-Coin Dispersion-Gated Top-3 Leader-Rotation Satellite**

*Dioscuri — The Twin-Star Relative-Strength Tilt and Twelve-Coin Rotator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-145` |
| **Designation** | **Dioscuri** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC causal (<= t-1) ETH/BTC 20d/60d relative-strength + OU exhaustion core tilt ([0.25, 0.75]) + weekly CSD_t + SMA50 12-coin Top-3 leader-rotation satellite (7-weekday mean) on one standardized notional pure-Decimal ledger |
| **Universe** | Canonical 12-coin Kraken spot (trial-01/ XBT, ETH + 10 PIT-eligible trial-02 alts, strictly < 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + 6 quarantined 2025–2026 retro cells |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round10-x3-ethbtc-relstrength-core-and-12coin-dispersion.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round10-x3-ethbtc-relstrength-core-and-12coin-dispersion/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Holdout `2025–2026` revealed stark cross-asset leadership divergence (`ETH P150 +11.46%` vs `BTC P150 -8.78%`), while broad altcoin baskets suffer drag during low-dispersion crypto winters. **Round 10 Family X3 (Dioscuri)** combines two causal cross-sectional pillars: (1) an `ETH/BTC` log-ratio `20d/60d` relative-strength core tilt bounded to `[0.25, 0.75]` with Ornstein–Uhlenbeck exhaustion damping, and (2) a `12`-coin Top-3 leader-rotation satellite gated by BOTH cross-sectional return dispersion (`CSD_t`) and `SMA50` breadth.

> *Does tilting BTC/ETH Core toward the causal relative-strength leader and gating 12-coin altcoin rotation by cross-sectional dispersion outperform static `50/50` core weights and contrarian OU mean-reversion?*

## 2. Algorithm Specification

- **Pillar 1 (`ETH/BTC` Log-Ratio Relative-Strength + OU Exhaustion):** Strictly causal (`daily_ts[k] < t` via `searchsorted(..., side="left") - 1`) log-ratio $R_k = \log(P_{\text{ETH},k}/P_{\text{BTC},k})$, `20d/60d` vol-normalized momentum tilt mapped into `[0.25, 0.75]` ETH share with OU z-score exhaustion brake, contrasted directly against a contrarian OU mean-reversion comparator.
- **Pillar 2 (`12`-Coin Dispersion-Gated Top-3 Leader Satellite):** Point-in-time eligible `12`-coin universe; activates Top-3 residual-momentum leaders only when cross-sectional dispersion `CSD_t` AND `SMA50` breadth confirm idiosyncratic altcoin dispersion (`X3_S5` reallocates unused satellite budget back to tilted Core).
- **Unpruned Matrix (`200` cells, `R10-X3-0001..0200`):** `191` pre-2025 verified + `6` quarantined retro + `3` excluded (`0` failed).

## 3. Mathematical Formulation

### 3.1 Strictly Causal `ETH/BTC` Log-Ratio Relative-Strength Tilt

$$
R_k = \log\!\left(\frac{P_{\text{ETH},k}}{P_{\text{BTC},k}}\right), \qquad z_{\text{RS},t} = \frac{1}{2}\!\left(\frac{R_{t-1}-R_{t-21}}{\hat{\sigma}_{R,20}} + \frac{R_{t-1}-R_{t-61}}{\hat{\sigma}_{R,60}}\right), \qquad \alpha_{\text{ETH},t} = \operatorname{clip}\!\left(0.50 + 0.25\,\tanh(z_{\text{RS},t}\cdot d_{\text{OU},t}),\; 0.25,\; 0.75\right) \tag{1}
$$

### 3.2 Cross-Sectional Dispersion & Breadth Satellite Gate

$$
\text{CSD}_t = \sqrt{\frac{1}{N_{\text{elig},t}}\sum_{i \in \mathcal{U}_t}\left(r_{i,20\text{d}} - \bar{r}_{20\text{d}}\right)^2}, \qquad g_{\text{sat},t} = \mathbf{1}\!\left(\text{CSD}_t \ge \tau_{\text{CSD}}\right) \cdot \mathbf{1}\!\left(\text{Breadth}_{\text{SMA50},t} \ge \tau_{B}\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $R_k,\, z_{\text{RS},t}$ | Daily `20:00 UTC` `ETH/BTC` log-price ratio and multi-horizon (`20d/60d`) vol-normalized relative-strength score |
| $d_{\text{OU},t},\, \alpha_{\text{ETH},t}$ | Ornstein–Uhlenbeck exhaustion damping factor and bounded `[0.25, 0.75]` ETH core tilt share |
| $\text{CSD}_t,\, \mathcal{U}_t$ | Cross-sectional `20d` return dispersion across PIT-eligible coins $\mathcal{U}_t$ (`<= 12` coins) |

## 5. Governance & Research Firewall

- **Status:** REJECT (MECHANISM PROOF: MOMENTUM TILT > CONTRARIAN OU) — Objective-1 FAIL (p_IUT = 0.7870 / 0.7964 / 0.8024, Holm M=6 = 1.0000, RW StepM = 0.8375); Objective-2 FAIL (3/5) (30,761.10, CER_5 = +12.85%, Sharpe = 1.1786, 1m MaxDD = 18.40%, -17.57 pp DD cut). Verified Discovery R10_DISC_6: Causal ETH/BTC relative-strength beat contrarian OU mean-reversion by +1,159.01 (+1.78 pp CER_5), 12-coin dispersion satellite added +4,545.86, and reallocating unused satellite cash to tilted Core (X3_S5) lifted terminal wealth to34,239.06 (+13.21% CER_5).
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
6. **Holý, V., et al. (2025).** *Estimation of Ornstein-Uhlenbeck Process Using Ultra-High-Frequency Data.* Ann. Oper. Res. (DOI: `10.1007/s10479-025-06855-7`).
7. **Asia-Pacific Corpus (2020).** *Cointegration Pairs Trading Between Cryptocurrency Markets.* JSAI 2020 (DOI: `10.11517/pjsai.JSAI2020.0_2L4GS1305`).
8. **Jegadeesh, N., & Titman, S. (1999/2001).** *Profitability of Momentum Strategies: An Evaluation of Alternative Explanations.* J. Finance, 56(2), 699–720 (NBER WP).
9. **Grobys, K. (2025).** *Cryptocurrency Momentum Has (Not) Its Moments.* Financ. Mark. Portf. Manag. (DOI: `10.1007/s11408-025-00474-9`).
10. **Tadi, M., & Witzany, J. (2023).** *Copula-Based Trading of Cointegrated Cryptocurrency Pairs.* Preprint (`arXiv:2305.06961`).
11. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* J. Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
12. **Vallois, P. (1983).** *Le problème de Skorokhod sur R: une approche avec le temps local.* Séminaire de Probabilités XVII, LNM 986, 227–239 (DOI: `10.1007/BFb0068318`).
13. **Moreira, A., & Muir, T. (2017).** *Volatility-Managed Portfolios.* J. Finance, 72(4), 1611–1644 (DOI: `10.1111/jofi.12513`).
14. **Herbster, M., & Warmuth, M. K. (1998).** *Tracking the Best Expert.* Mach. Learn., 32(2), 151–178 (DOI: `10.1023/a:1007424614876`).
15. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (DOI: `10.1080/1350486X.2018.1434009`).
16. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Stat. Sci., 38(4), 576–601 (DOI: `10.1214/23-STS894`).
17. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
18. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (DOI: `10.21314/JCF.2016.322`).
19. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* Econom. Rev., 28(4), 372–375 (DOI: `10.1080/07474930802459016`).
20. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (DOI: `10.1111/j.1468-0262.2005.00615.x`).
21. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: Nested Clustered Optimization).* Cambridge Elements in Quantitative Finance (DOI: `10.1017/9781108883658`, SSRN `3469961`).
22. **Rockafellar, R. T., & Uryasev, S. (2000).** *Optimization of Conditional Value-at-Risk.* J. Risk, 2(3), 21–41 (DOI: `10.21314/JOR.2000.038`).
23. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* J. Bus., 53(1), 61–65 (DOI: `10.1086/296071`).
24. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
25. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026dioscuri,
  author      = {{Black Candle Research}},
  title       = {Dioscuri: Round 10 Family X3 — Track C Causal ETH/BTC Log-Ratio Relative-Strength Core Tilt \& 12-Coin Dispersion-Gated Top-3 Leader-Rotation Satellite},
  institution = {Black Candle Research},
  number      = {BCR-WP-145},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round10-x3-ethbtc-relstrength-core-and-12coin-dispersion/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-144 Calypso](./round10-x2-flat-only-mean-reversion-and-tbill-attribution.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-146 Epimetheus →](./round10-x4-grossman-zhou-dd15-cushion-and-20000path-clayton-copula.md)
