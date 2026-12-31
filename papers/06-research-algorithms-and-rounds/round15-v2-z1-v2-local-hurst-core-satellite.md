[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round15-v2-z1-v2-local-hurst-core-satellite.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round15-v2-z1-v2-local-hurst-core-satellite/)

# BCR-WP-170 · Phineus

**Round 15 Family V2 — R9-Z1 v2 NCO Core + M3 Causal Variance-Ratio Local Hurst Core-Satellite**

*Phineus — The Persistence-Discerning Seer of Altcoin Horizons*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-170` |
| **Designation** | **Phineus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 12-coin 4h completed OHLCV + 1m execution (G4 causality delta = 0.0) |
| **Universe** | 12-coin point-in-time eligible pre-2025 Kraken universe (82% BTC/ETH Core + 18% M3-gated top-4 alt satellites); quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round15-v2-z1-v2-local-hurst-core-satellite.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round15-v2-z1-v2-local-hurst-core-satellite/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 9 established that ring-fenced `80/20` Core-Satellite allocation (`Menelaus`, `Peleus`) cures equal-weight altcoin dilution, yet altcoins still suffer severe whipsaw drag in anti-persistent sideways markets. **Round 15 Family V2 (Phineus)** pairs a zero-mean Nested Clustered Optimization (`solve_nco_zero_mu`) BTC/ETH Core (`82%` budget) with the **M3 Strictly Causal Rolling Variance-Ratio Local Hurst Gate** (`compute_local_hurst_v2`, `window = 64`, `k = 4`), unlocking up to four 12-coin alt satellites (`18%` budget) strictly when both the candidate altcoin exhibits persistent trend memory ($H_{a,t} > 0.54$ with `trend_score > 0.15`) and BTC is non-choppy ($H_{\text{BTC},t} \ge 0.48$).

> *Can a strictly causal Variance-Ratio Local Hurst gate filter out choppy altcoin whipsaw regimes while preserving multi-coin trend capture, and how strongly does M3 contribute when combined with stop-loss and drawdown controls?*

## 2. Algorithm Specification

- **Zero-Mean NCO Core (`82%` Budget):** Computes causal 60-bar log-return covariance over eligible core assets (`BTC/USD`, `ETH/USD`), solves `solve_nco_zero_mu`, and scales by `ChopDampedVolSPRTGuard` whenever `H2 v2` `trend_score > 0.02`.
- **M3 Variance-Ratio Local Hurst Satellite Gate (`18%` Budget):** Evaluates $H_{a,t} \in [0.25, 0.85]$ on the trailing `64` completed 4h bars (`k = 4`). Alt satellites qualify ONLY when $H_{a,t} > 0.54$, `trend_score > 0.15`, and $H_{\text{BTC},t} \ge 0.48$, ranked by `trend_score * H_t` (top 4 equal-weighted). Blocked `270 / 313` choppy weeks (`86.3%`) pre-2025 and `87 / 91` (`95.6%`) in quarantined 2025–2026.
- **Diagnostic Insight:** Standalone V2 carries no H3 ATR stops or L7 Bull-Only HWM, explaining its `56.09%` MaxDD (`CER_5 = -0.77%`), whereas inside V7 (`TITAN-HYDRA`) removing M3 Hurst produces the single largest LOO utility drop of any module (`-3.03 pp CER_5`).

## 3. Mathematical Formulation

### 3.1 M3 Strictly Causal Rolling Variance-Ratio Local Hurst Estimator

$$
r_{1,j} = \ln C_j - \ln C_{j-1}, \qquad r_{k,j} = \ln C_j - \ln C_{j-k} \quad (k = 4,\; W = 64) \tag{1}
$$

$$
\hat{H}_t = \operatorname{clip}\!\left(\frac{\ln\!\left(\max\!\left(\frac{\widehat{\operatorname{Var}}(r_k)}{\widehat{\operatorname{Var}}(r_1)}, 10^{-6}\right)\right)}{2 \ln k},\; 0.25,\; 0.85\right) \tag{2}
$$

$$
\mathcal{S}_t^{\text{sat}} = \operatorname{Top}_4\!\left\{a \in \mathcal{U}_{12} \setminus \{\text{BTC},\text{ETH}\} : \hat{H}_{a,t} > 0.54 \;\land\; s_{a,t}^{\text{H2}} > 0.15 \;\land\; \hat{H}_{\text{BTC},t} \ge 0.48\right\} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\hat{H}_t$ | Causal rolling Variance-Ratio Local Hurst exponent (`> 0.54` persistent trend, `< 0.46` anti-persistent chop) |
| $W = 64,\; k = 4$ | Trailing 64 completed 4h bars (`10.7` days) and 4-bar (`16h`) variance-ratio aggregation lag |
| $\mathcal{S}_t^{\text{sat}}$ | Top-4 Hurst-qualified altcoin satellites ranked by $s_{a,t}^{\text{H2}} \cdot \hat{H}_{a,t}$ sharing `18% * m_SPRT` budget |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — VERIFIED M3 HURST CHOP-BLOCKING MECHANISM (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0090 (lowest raw bootstrap p in R15), Romano–Wolf p_adj = 0.0175, Holm (M=8) p_Holm = 0.0720. Delivered standardized notional while unlocking 12-coin alt satellites strictly on 43 persistent weeks (H_t > 0.54) and blocking 270 choppy weeks; however, unhedged 56.09% MaxDD compressed CER_5 to -0.77% (confirming why V7 fuses M3 Hurst with H3 stops and L7 HWM for +3.03 pp LOO lift).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* (DOI: `10.11517/jsaisigtwo.2019.FIN-022_14`)
2. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and HAR Models.*
3. **Soloviov, E.** *When Does Hierarchical Risk Parity Beat Markowitz?*
4. **Grobys, K. (2025).** *Cryptocurrency Momentum Has (Not) Its Moments.* Financial Markets and Portfolio Management
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
7. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
8. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Lo, A. W., & MacKinlay, A. C. (1988).** *Stock Market Prices Do Not Follow Random Walks: Evidence from a Simple Specification Test.* Review of Financial Studies, 1(1), 41–66.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026phineus,
  author      = {{Black Candle Research}},
  title       = {Phineus: Round 15 Family V2 — R9-Z1 v2 NCO Core + M3 Causal Variance-Ratio Local Hurst Core-Satellite},
  institution = {Black Candle Research},
  number      = {BCR-WP-170},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round15-v2-z1-v2-local-hurst-core-satellite/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-169 Pelops](./round15-v1-y6-v2-cubic-skorokhod-h3-adaptive-atr.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-171 Pylades →](./round15-v3-x5-v2-dual-venue-l2-obi-smart-router.md)
