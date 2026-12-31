[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Briareus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bc-63-campaign-277-studies/)

# BCR-WP-086 · Briareus

**Black Candle 6.3 Mega-Campaign: Structured Master Catalog (277 Studies / 56,032 Catalog 31 Rows)**

*Briareus — The Hundred-Handed 277-Study Campaign*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-086` |
| **Designation** | **Briareus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Multi-clock evaluation across 1m, 5m, 15m, 1h, 4h, and 1d Kraken bars (primary daily/4h execution with +60s release, +900s deadline, 1% 1m volume capacity caps) |
| **Universe** | 8 Kraken spot USD pairs (XBT, ETH, LTC, XRP, ADA, LINK, DOT, SOL, 2015–2024, multi-scale institutional notional wallets) + limited pre-2025 Hyperliquid perp diagnostics (~674d daily / 743 4h bars) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Briareus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bc-63-campaign-277-studies/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

The **Black Candle 6.3 Mega-Campaign** was Black Candle's largest systematic literature-to-code falsification effort, translating mathematical and econometric trading rules linked to **`2,176` verified academic PDFs** into **`56,032` Catalog 31 evaluation records** across **`277` canonical studies** (`257` directories/ledgers under `reports/` + `20` standalone `corpus/extensions/`, `passage/`, and `challenge/` studies).

> **Central Research Question:** Across the full spectrum of academic quantitative finance — technical trading rule grids (`M39`, `8,483` rules), formulaic alphas (`E128`/`alpha128`), online portfolio selection (`M108`), neural forecasting (`M125c`), genetic programming (`M98`), cross-sectional rankers (`M121c`), portfolio optimizers + Law V bear switches (`M110`), cross-venue feed switching (`M109`), calendar timing (`M124`), first-passage diagnostics (`P20–P37`), and Romano–Wolf FWER screens (`M122`) — does **any** rule survive Kraken spot costs (`80 bp` round-trip), 1% 1m volume capacity caps, triple passive benchmarks (`cash`, `costed hold`, `exposure-matched hold`), leave-best-period deletion, and familywise multiplicity control?

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`).

## 2. Algorithm Specification

### 2.1 Disposition & Five Laws v1 Tier Accounting (`277` Total)

| Disposition | `reports/*` (`257`) | Standalone (`20`) | Total (`277`) | Five Laws Tier | Meaning |
| --- | --- | --- | --- | --- | --- |
| `PROMISING_FOR_DEEP_REPRO` | `0` | `0` | **`0`** | `A / B / C` | Zero post-cost survivors |
| `FAILED_OOS_OR_CONCENTRATION` | `50` | `0` | **`50`** | `D` | Collapsed OOS or flipped negative on leave-best-3d/30d deletion |
| `FAILED_COSTS` | `40` | `1` | **`41`** | `D` | Gross/low-fee gains destroyed by `~80 bp` Kraken spot round-trip costs |
| `NO_ECONOMIC_EDGE` | `38` | `11` | **`49`** | `D` | Trailed `cash`, `costed hold`, or `exposure-matched hold` |
| `FAILED_STATISTICS` | `18` | `3` | **`21`** | `D` (`20`) / `X` (`1`) | Failed Holm–Bonferroni, Romano–Wolf stepwise FWER, or placebo gates |
| `DIAGNOSTIC_ONLY` | `101` | `3` | **`104`** | `X` | Catalogs `01–31`, capacity/rounding/lot audits, stage-1 structural metrics, non-executable `P20–P37` |
| `TAINTED_WRAPPER_FLAG` | `10` | `2` | **`12`** | `X` | Quarantined unsealed runs (`8` Parquet col-72 crashes `M106,107,111–114,116,118`; `har120`/`smooth126`; `2` incomplete catalogs — forensically audited `0` hidden wins) |
| **Total** | **`257`** | **`20`** | **`277`** | **`160 D` / `117 X`** | **100% reconciled (`10,469` CSVs, `67` JSONs)** |

### 2.2 Complete 16-Theme Breakdown (`equation_index_inventory.json`)

| # | Black Candle 6.3 Theme | Studies | Representative Series & Mechanisms |
| --- | --- | --- | --- |
| 1 | **Catalog & Audit Infrastructure** | `43` | `catalog01..catalog31`, `queue-reconciliation`, `z11-ineligible.csv` (`192` look-ahead rows quarantined) |
| 2 | **Technical Indicator Grid** | `39` | `M39` (`8,483` daily TTR rules, `340,305` rows), `M39extra60` (`67,864` 1h->1d labels), `M39five` (`5m`) |
| 3 | **Volatility / Multifractal / Microstructure** | `35` | `M111` (Abdi–Ranaldo/Corwin–Schultz), `scales112` (Rak multifractal), `width115` (Kwapień MF-DFA), `med116`, `har120` |
| 4 | **Execution & Integer Lot Feasibility** | `24` | `capacity` (1% 1m vol cap), `M87` (Tan lot quantization), `M88` (`15m` deferral), `M91`, `M100`, `M103`, `dot85e`/`reserve85e` |
| 5 | **Online Learning & Regret/Coupling** | `22` | `M102` (FTRL/Hedge/OGD/DA intraday), `M105`, `M108` (PAMR/CWMR/OLMAR/EG/CRP/UP, `384` configs) |
| 6 | **Portfolio Optimization & Drawdown Gates** | `18` | `M38` (robust ambiguity sets), `M96`, `M97d`, `M110` (NCO, Black–Litterman, Risk Parity + Law V bear cash switch) |
| 7 | **Cross-Sectional & Seasonal Momentum** | `17` | `M55` (Heston–Sadka), `M121b/c` (exact tie-repaired ranker), `E128`/`alpha128` (`191` Kakushadze/WorldQuant alphas) |
| 8 | **Calendar & Session Timing** | `16` | `calendar114`, `phase119` (30d timer repair), `M124` (31d LODO calendar phase selector, `38,400` wallets) |
| 9 | **Linear/Regularized Forecast & Smoothness** | `14` | `M125c` (`96.NDLinear.robust` `336h -> 96h`), `smooth126` (`M126`, `176` `standardized notional` wallets) |
| 10 | **Change-Point / Sequential / Bandit** | `12` | `M18` (HMM), `M76` (Thompson sampling), `M106` (BOCPD reset), `M85e` (structural break) |
| 11 | **Support/Resistance & First-Passage** | `10` | `P20..P37` (`passage/p29` `23` barrier rules — strictly non-executable price-path diagnostics) |
| 12 | **Machine Learning / Neural / Committee** | `10` | `M93`/`M94` (committees from `1.05M` pool), `M98` (`567` GP symbolic trees), `hybrid117` (ARIMA+XGBoost), `emd123` (Palma EMD/IMF) |
| 13 | **Cross-Venue Feed Switching** | `9` | `M109` (`switch109`: Hyperliquid vs Kraken 30d block switcher, `392` learners, `501,760` contrasts) |
| 14 | **Statistical Inference & Resampling** | `6` | `M122`/`M122sim` (Romano–Wolf stepwise FWER with partial-block variance `Q`, `4,536` tests on `E87` Amihud) |
| 15 | **Multi-Study Consolidated Economic Panel** | `1` | `economic31-01` (`E96..E116`, `582` recent labels, `516` supported) |
| 16 | **Multi-Study Post-CP31 Extensions** | `1` | `E118..E127b` (wavelets, entropy, Hurst, Amihud, tail-VaR, cross-exchange lead-lag) |

## 3. Mathematical Formulation

### 3.1 Triple Passive Benchmark & Multiplicative Cost Decay

Every Black Candle 6.3 economic wallet starts with $`W_0`$ (`standardized notional` or `standardized notional`) under Kraken spot received-asset fee $`f = 0.008`$ (or legacy `26 bp` taker + `~14 bp` spread/slippage $`\implies \kappa_{\text{rt}} \approx 80\text{ bp}`$ round-trip) and additive adverse impact $`i = 0.0004`$. Across $`N`$ round-trips, multiplicative friction drag scales as $`(1 - f)^{2N} \left(\frac{1-i}{1+i}\right)^N`$, forcing gross edge per round-trip above $`\frac{1}{(1-f)^2}\frac{1+i}{1-i} - 1`$. A candidate passes only if it simultaneously beats:

```math
W_{\text{cand}} > \max\!\Big(W_{\text{cash}},\;\; W_{\text{costed\_hold}},\;\; W_{\text{exposure\_matched\_hold}}\Big) \tag{1}
```

under full terminal liquidation (preventing selective realization bias caught in `E101`) and a **1% 1-minute candle volume participation cap** ($`q_{\text{fill}} \le 0.01 \cdot V_{1\text{m}}`$).

### 3.2 Decision-Hash Deduplication & Romano–Wolf Stepwise FWER (`M122`)

Before multiple testing, strategies with identical SHA-256 decision vectors (functional aliases such as `m39extra60`'s `MA.2.1.0.400` and `OBV.2.1.0.400`) are collapsed. For remaining hypotheses $`k \in \mathcal{K}`$ with log-return differential series $`d_{k,t}`$ and partial-block variance estimator $`\hat{Q}_k`$, Romano–Wolf stepwise studentized max-statistic tests:

```math
T_{\max}^{(r)} = \max_{k \in \mathcal{K}_r} \frac{\bar{d}_k}{\sqrt{\hat{Q}_k / T}}, \qquad p_{k}^{\text{RW}} = \frac{1 + \sum_{b=1}^{B}\mathbf{1}\!\left[T_{\max}^{(r),*b} \ge t_k\right]}{B + 1}, \tag{2}
```

supplemented by Holm–Bonferroni step-down adjustment and leave-best-3-day / leave-best-30-day deletion checks.

### 3.3 Representative Flagship Formulations Evaluated

- **`M125c` (`NDLinear` `336h -> 96h`):** Causal moving-average trend + residual linear projection $`\hat{y}_{t+96} = W_{\text{trend}}\,\bar{x}_{t-335:t} + W_{\text{res}}\,(x_{t-335:t} - \bar{x}_{t-335:t})`$ refit annually.
- **`M121c` (Exact Rational Tie-Repaired Cross-Sectional Ranker):** Exact deterministic tie resolution eliminating `82/234` IEEE-754 float-tie flips observed in `M121b`.
- **`M124` (31-Day LODO Calendar Selector):** Leave-one-day-out robust phase mean over rolling 31-day calendar slots.
- **`M110` (Law V Bear-Cash Portfolio Optimizer):** Nested Clustered Optimization (NCO), Black–Litterman, and Risk Parity gated to `0%` cash whenever trailing 60-day BTC return $`\lt -10\%`$.

## 4. Symbol Glossary

| Symbol |
| --- |
| $`f, i, \kappa_{\text{rt}}`$ |
| $`V_{1\text{m}}, q_{\text{fill}}`$ |
| $`d_{k,t}, \hat{Q}_k`$ |
| $`T_{\max}^{(r)}, p_k^{\text{RW}}`$ |

## 5. Governance & Research Firewall

- **Status:** 0 / 277 SURVIVORS (0 Tier A · 0 Tier B · 0 Tier C · 160 Tier D Rejected · 117 Tier X Diagnostic/Insufficient/Quarantined). Challenger slot remains EMPTY; retrospective 2015–2024 OHLCV moratorium enforced.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Kakushadze, Z., & Serur, J. A. (2018).** *151 Trading Strategies.*
2. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* *Econometrica*, 73(4), 1237–1282.
3. **Sullivan, R., Timmermann, A., & White, H. (1999).** *Data-Snooping, Technical Trading Rule Performance, and the Bootstrap.* *Journal of Finance*, 54(5), 1647–1691.
4. **Hudson, R., & Urquhart, A. (2021).** *Technical Trading and Cryptocurrencies.* *Annals of Operations Research*, 297.
5. **Zeng, A., Chen, M., Zhang, L., & Xu, Q. (2023).** *Are Transformers Effective for Time Series Forecasting?* (DLinear / NLinear architecture behind `M125c`).
6. **Auer, P., Cesa-Bianchi, N., Freund, Y., & Schapire, R. E. (2002)** & **Garivier, A., & Moulines, É. (2011).** Nonstochastic and non-stationary bandit algorithms (`M76`/`M102`). —
7. **Adams, R. P., & MacKay, D. J. C. (2007).** *Bayesian Online Changepoint Detection* (`M106`).
8. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix* (`M110`).
9. **Bailey, D. H., & López de Prado, M. (2014)** & **Bailey et al. (2015/2017).** DSR & PBO. —
10. **Kakushadze, Z. (2016).** *101 Formulaic Alphas.* *Wilmott*, 2016(84), 72–81. `arXiv:1601.00991`.
11. **Li, B., & Hoi, S. C. H. (2014).** *Online Portfolio Selection: A Survey* (PAMR, CWMR, OLMAR, `M108`). *ACM Computing Surveys*, 46(3), 1–36. DOI `10.1145/2512962`.
12. **Amihud, Y. (2002).** *Illiquidity and Stock Returns* (`E87`/`M122`). *Journal of Financial Markets*, 5(1), 31–56. DOI `10.1016/S1386-4181(01)00024-6`.
13. **López de Prado, M. (2019).** *A Robust Estimator of the Efficient Frontier* (Nested Clustered Optimization, `M110`). SSRN `3469961`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026briareus,
  author      = {{Black Candle Research}},
  title       = {Briareus: Black Candle 6.3 Mega-Campaign: Structured Master Catalog (277 Studies / 56,032 Catalog 31 Rows)},
  institution = {Black Candle Research},
  number      = {BCR-WP-086},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bc-63-campaign-277-studies/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-085 Persephone](../05-regime-detectors-and-mixes/weinstein-4stage-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-087 Talos →](./bcr-644-daily-defensive-and-breadth.md)
