[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round9-z5-proximal-eg-oco-universal-meta-portfolio.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round9-z5-proximal-eg-oco-universal-meta-portfolio/)

# BCR-WP-139 · Teucer

**Round 9 Family Z5 — Track E Regret-Bounded Online Convex Optimization Universal Meta-Portfolio Over Five Orthogonal Specialists: Proximal Exponentiated Gradient, Online Newton Step & Herbster–Warmuth Fixed-Share**

*Teucer — The Five-Expert Sublinear-Regret Coordinator*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-139` |
| **Designation** | **Teucer** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly vol-normalized OCO simplex meta-update (Proximal EG / ONS / Fixed-Share, 7-weekday Mon..Sun mean, KKT <= 7.87e-11) + 5 pp Skorokhod meta-simplex deadband + zero-decay ER_20d Chop-Damped Vol-SPRT + 1m Offset-Only CJ Maker inside ONE standardized notional pure-Decimal 12-coin netted ledger |
| **Universe** | Canonical 12-Coin Kraken USD Spot (XBTUSD, ETHUSD + 10 unseen trial-02 altcoins, 180d causal warmup, < 2025-01-01T00:00:00Z) combining 5 orthogonal frozen causal experts (E1..E5) |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round9-z5-proximal-eg-oco-universal-meta-portfolio.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round9-z5-proximal-eg-oco-universal-meta-portfolio/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

All prior Rounds 6–8 and `Z1–Z3` allocators (`HRP`, `Min-CVaR`, `NCO`, `l2`-WDRO) rely on rolling batch covariance or historical loss distributions. **Round 9 Family Z5 (Teucer)** tests a strictly orthogonal frontier paradigm: **distribution-free regret-bounded Online Convex Optimization (OCO)** dynamically weighting `5` frozen, non-redundant specialist engines (`E1..E5`) inside ONE `standardized notional` pure-`Decimal` 12-coin netted spot wallet so opposing expert orders cancel internally at `exact-zero` fee.

> *Can L1-turnover-penalized Proximal Exponentiated Gradient (`Z5_P1`), Online Newton Step (`Z5_S1`), or Herbster–Warmuth Fixed-Share (`Z5_S2`) over five orthogonal specialist engines beat equal-weight (`Z5_S3`) and all IUT controls net of Kraken friction while satisfying finite-sample sublinear OCO regret bounds?*

## 2. Algorithm Specification

- **Five Orthogonal Frozen Specialist Engines (`N = 5` Experts, Zero Leverage):**
- `E1` (`BTC+ETH Y1_A5`): 4-sleeve `[BTC/ETH × P150/WkLin]` zero-mean `126d` LW+Semicorrelation NCO (`standardized notional`, `+21.72% CER_5`, `16.99%` DD).
- `E2` (`BTC+ETH R7 S_P1`): 4-sleeve zero-mean Rockafellar–Uryasev `Min-CVaR_0.95` LP (`standardized notional`, `+21.78% CER_5`, `23.68%` DD — best hindsight expert).
- `E3` (`BTC+ETH Y1_S2`): 4-sleeve `[BTC/ETH × P150/T_S1]` Euclidean `l2`-WDRO `CVaR_0.95` SOCP (`standardized notional`, `+19.48% CER_5`, `21.65%` DD).
- `E4` (`10`-Coin Unseen `Y2_S2`): `10`-coin `trial-02` `T_S1` Skorokhod (`standardized notional`, `+13.26% CER_5`, `21.69%` DD, `0%` BTC/ETH overlap).
- `E5` (`12`-Coin `Y3_S2`): `12`-coin Raw Cross-Sectional Momentum Top-4 gated by causal `SMA50` breadth (`standardized notional`, `+15.75% CER_5`, `28.61%` DD).
- **Three Regret-Bounded OCO Meta-Allocators + `5 pp` Skorokhod Meta-Deadband:**
- `Z5_P1` (Primary): Helmbold–Schapire–Singer–Warmuth (1998) KL-Proximal Exponentiated Gradient with $L_1$-turnover penalty $c_{\text{to}} = 0.015$, active simplex floor $q_{\min} = 0.03$, exact 1D dual bisection (`max KKT = 7.87e-11`), and anytime adaptive step size $\eta_m$ ($O(\sqrt{T \ln N})$ static regret).
- `Z5_S1`: Hazan–Agarwal–Kale (2007) second-order Online Newton Step (`ONS`, Mahalanobis projection `KKT < 1e-12`, $O(N \ln T)$ exp-concave regret).
- `Z5_S2`: Herbster–Warmuth (1998) Fixed-Share ($\alpha_{\text{fs}} = 0.04$, tracking regret across regime switches).
- **Unpruned Matrix Coverage (`200` pre-registered cells: `R9-Z5-0001..0200`):** `197 VERIFIED` + `3 EXCLUDED` (`R9-Z5-0166..0168`, insufficient full prior-year ETH 2015) (`0` failed, `0` skipped, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 Causal Volatility-Normalized Log-Wealth Gradient & Proximal EG Update

At weekly rebalance step $m$, with causal trailing `60d` annualized expert volatility $\sigma_{m,k} = \max(\sqrt{365.25}\,\operatorname{std}_{60\text{d}}(r_{\cdot,k}), 0.10)$ and $\sigma_{\text{ref}} = 0.25$:

$$
\tilde{R}_{m,k} = \operatorname{clip}\!\left(1 + \frac{\sigma_{\text{ref}}}{\sigma_{m,k}}(R_{m,k} - 1),\; 0.50,\; 2.00\right), \qquad g_{m,k} = \frac{\tilde{R}_{m,k}}{\sum_{j \in \mathcal{E}_m} q_{m,j}\tilde{R}_{m,j}} \tag{1}
$$

$$
q_{m+1}^{\text{raw}} = \arg\min_{q \in \Delta_{\mathcal{E}_m},\; q \ge q_{\min}} \left\{ -\langle g_m, q - q_m \rangle + c_{\text{to}}\|q - q_m\|_1 + \frac{1}{\eta_m} D_{\text{KL}}(q \,\|\, q_m) \right\}, \qquad \eta_m = \min\!\left(\eta_{\max},\; \sqrt{\frac{2\ln \lvert \mathcal{E}_m \rvert}{\sum_{s=1}^m \|g_s - \bar{g}_s\mathbf{1}\|_\infty^2 + G_0^2}}\right) \tag{2}
$$

### 3.2 Online Newton Step (`Z5_S1`), Fixed-Share (`Z5_S2`) & Cross-Expert Internal Netting

$$
A_m = A_{m-1} + g_m g_m^\top, \qquad q_{m+1}^{\text{ONS}} = \Pi_{\Delta_{\mathcal{E}_m}, q \ge q_{\min}}^{A_m}\!\left(q_m + \gamma_{\text{ons}}^{-1} A_m^{-1} g_m\right) \tag{3}
$$

$$
v_{m,k} \propto q_{m,k} \exp(\eta_m g_{m,k}), \qquad q_{m+1,k}^{\text{FS}} = (1 - \alpha_{\text{fs}}) v_{m,k} + \frac{\alpha_{\text{fs}}}{\lvert \mathcal{E}_m \rvert - 1} \sum_{j \ne k} v_{m,j} \tag{4}
$$

$$
q_{m+1} = \Pi_{\text{Skorokhod},5\text{pp}}(q_m^{\text{exec}}, q_{m+1}^{\text{raw}}), \qquad w_{\text{exec},a}(t) = m_{\text{ChopSPRT}}(t) \sum_{k \in \mathcal{E}(t)} q_{m,k}\, w_a^{(E_k)}(t) \tag{5}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\tilde{R}_{m,k}, g_{m,k}$ | Bounded causal vol-normalized weekly gross relative of expert $k$ and log-wealth gradient |
| $c_{\text{to}}, q_{\min}, \eta_m$ | $L_1$ turnover damping (`0.015`), active simplex floor (`0.03`), and doubling-free anytime step size |
| $A_m, \alpha_{\text{fs}}$ | Second-order ONS outer-product curvature accumulator (`Z5_S1`) and Fixed-Share switching rate (`0.04`, `Z5_S2`) |
| $q_{m,k}, w_a^{(E_k)}(t)$ | Active meta-weight on expert $k$ and expert $k$'s causal spot target weight on coin $a \in \{1..12\}$ |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 Full Replacement FAIL (synchronized p_IUT = 0.8609, local shard 0.8537, p_Holm (M_R9=6) = 1.0000, p_RW StepM = 1.0000, live_enabled = false, deployment_authority = false); Objective-2 Drawdown Specialist FAIL (4/5). Verified Breakthrough R9_DISC_5: Compounded to 53,369.81 (CER_5 = +20.23%, Sharpe_1d = 1.5228, 1m MaxDD = 20.38%; COST_STRESS =47,768.24 / +18.29%), empirically verified sublinear OCO regret (Regret / sqrt(T ln 5) = 0.0051 << 1 vs best hindsight expert E2 R7 S_P1), eliminated standardized notional in internal cross-expert turnover (exact-zero LOO residual), beat second-order ONS (51,764.37), and cross-validated Z2/Z3's <= 20%–25% altcoin cap via 3-expert BTC+ETH-only Z5_A5 (60,799.26, +20.96% CER_5).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Zinkevich, M. (2003).** *Online Convex Programming and Generalized Infinitesimal Gradient Ascent.* ICML 2003, 928–936 (`ZINKEVICH-2003-OCO`).
2. **Herbster, M., & Warmuth, M. K. (1998).** *Tracking the Best Expert.* Machine Learning, 32(2), 151–178 (`HERBSTER-WARMUTH-1998-FIXED-SHARE`, DOI: `10.1023/a:1007424614876`).
3. **Mohajerin Esfahani, P., & Kuhn, D. (2018).** *Data-driven distributionally robust optimization using the Wasserstein metric.* (`ESFAHANI-KUHN-2018-WDRO`).
4. **Ledoit, O., & Wolf, M. (2004).** *Honey, I Shrunk the Sample Covariance Matrix.* (`LW-2004-SHRINK`).
5. **BCR Controlled Replication of López de Prado (2016).** *When Does Hierarchical Risk Parity Beat Markowitz?* (`HRP-VALIDATION-LOCAL`).
6. **DeMiguel, V., Garlappi, L., & Uppal, R. (2009).** *Optimal Versus Naive Diversification.* (`DGU-2005-ONEOVERN`).
7. **Jegadeesh, N., & Titman, S. (1999/2001).** *Profitability of Momentum Strategies.* (`TITMAN-1999-CSMOM`).
8. **Grobys, K. (2025).** *Cryptocurrency Momentum Has (Not) Its Moments.* (`GROBYS-2025-CRYPTOMOM`).
9. **Acerbi, C., & Tasche, D. (2002).** *On the Coherence of Expected Shortfall.* (`ACERBI-2002-ES`).
10. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* (`R668-0229`).
11. **Gerhold, S., Guasoni, P., Muhle-Karbe, J., & Schachermayer, W. (2014).** *Transaction Costs, Trading Volume, and the Liquidity Premium.* (`GERHOLD-2012-CUBIC-TC`).
12. **Vallois, P. (1983).** *Le problème de Skorokhod sur R.* (`VALLOIS-1983-SKOROKHOD`).
13. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* (`CDJ-2018-OBSIGNALS`).
14. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* (`CJ-2016-EXEC`).
15. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (`RGVS-2023-SEQ`).
16. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* (`ZLH-2013-DDSTOP`).
17. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* (`BLDP-2014-DSR`).
18. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting.* (`R668-0002`).
19. **Patton, A., Politis, D. N., & White, H. (2009).** *Automatic Block-Length Selection Correction.* (`R668-0029`).
20. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (`R668-0032`).
21. **Helmbold, D. P., Schapire, R. E., Singer, Y., & Warmuth, M. K. (1998).** *On-Line Portfolio Selection Using Multiplicative Updates.* Mathematical Finance, 8(4), 325–347 (`HSSW-1998-EXP-GRADIENT`, DOI: `10.1111/1467-9965.00058`).
22. **Hazan, E., Agarwal, A., & Kale, S. (2007).** *Logarithmic Regret Algorithms for Online Convex Optimization.* Machine Learning, 69(2–3), 169–192 (`HAK-2007-ONLINE-NEWTON-STEP`, DOI: `10.1007/s10994-007-5016-8`).
23. **López de Prado, M. (2020).** *Machine Learning for Asset Managers (Ch. 7: NCO).* (`LDP-2020-NCO`).
24. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* (`PARKINSON-1980-RANGE`).
25. **Kaufman, P. J. (1995).** *Smarter Trading.* (`KAUFMAN-1995-ER`).
26. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* (`PR-1994-STATBOOT`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026teucer,
  author      = {{Black Candle Research}},
  title       = {Teucer: Round 9 Family Z5 — Track E Regret-Bounded Online Convex Optimization Universal Meta-Portfolio Over Five Orthogonal Specialists: Proximal Exponentiated Gradient, Online Newton Step \& Herbster–Warmuth Fixed-Share},
  institution = {Black Candle Research},
  number      = {BCR-WP-139},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round9-z5-proximal-eg-oco-universal-meta-portfolio/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-138 Philoctetes](./round9-z4-shadow-paper-engine-parity-and-law1-killswitch.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-140 Melampus →](./round9-z6-rough-vol-hurst-and-adaptive-conformal-tail.md)
