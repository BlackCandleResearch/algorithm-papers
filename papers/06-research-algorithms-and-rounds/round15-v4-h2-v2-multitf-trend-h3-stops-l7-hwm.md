[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round15-v4-h2-v2-multitf-trend-h3-stops-l7-hwm.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round15-v4-h2-v2-multitf-trend-h3-stops-l7-hwm/)

# BCR-WP-172 · Tydeus

**Round 15 Family V4 — H2 v2 Unclipped Multi-TF Asymmetric Trend + H3 v2 Adaptive ATR Stops + L7 Bull-Only HWM Ratchet**

*Tydeus — The Unclipped Vanguard of Multi-Horizon Convexity and Bull Watermarks*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-172` |
| **Designation** | **Tydeus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly Mon–Sun 20:00 UTC 7-schedule ensemble over 3-coin core (BTC/ETH/SOL) 4h OHLCV + 1m intrabar adaptive ATR stops (G4 delta = 0.0) |
| **Universe** | 3-coin high-liquidity core (BTC/USD, ETH/USD, SOL/USD, with 0.45x SOL satellite tilt cap) on pre-2025 sealed Kraken vaults; quarantined 2025–2026 stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round15-v4-h2-v2-multitf-trend-h3-stops-l7-hwm.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round15-v4-h2-v2-multitf-trend-h3-stops-l7-hwm/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 11 `H2` (`Meleager`) proved that banning short-horizon profit clipping preserves `standardized notional` of right-tail convexity, while Round 13 `L7` (`Tethys`) proved that locking the high-water mark static during bear markets cuts drawdown by `-20.17 pp` versus naive 75-day HWM decay. **Round 15 Family V4 (Tydeus)** unifies **H2 v2 unclipped multi-timeframe asymmetric trend** (`18/60/180`-bar `4h`), **H3 v2 Hurst/crisis-adaptive ATR stops**, and **L7 Bull-Only HWM Ratchet** (`bull_unlock_prob = 0.62`, `dd_max = 0.22`, `dd_cushion = 0.10`) over `BTC/ETH/SOL` to form a pure, right-skewed trend pod.

> *Does combining unclipped multi-horizon upside convexity (`H2 v2`) with regime-adaptive ATR stops (`H3 v2`) and bear-locked high-water marks (`L7`) produce a positive-skew trend engine suitable as an orthogonal pod inside `V8 HYDRA-META v2`?*

## 2. Algorithm Specification

- **H2 v2 Unclipped Multi-TF Asymmetric Trend:** Computes volatility-normalized z-scores at fast (`18` bars = `3d`), medium (`60` bars = `10d`), and slow (`180` bars = `30d`) 4h horizons, blends $z = 0.25 z_f + 0.45 z_m + 0.30 z_s$, and maps positive scores smoothly via $s^{\text{H2}} = 1.35 \tanh(0.75 \max(0, z)) \in [0, 1.35]$ with immediate zero cutoff on $z \le 0$.
- **L7 Bull-Only HWM Ratchet:** Wraps `BullOnlyHWMRatchet(bull_unlock_prob=0.62, break_block_prob=0.22, bull_hwm_half_life_days=75.0, dd_max=0.22, dd_cushion=0.10)`, keeping HWM frozen during bear regimes and unlocking on `63` confirmed pre-2025 bull steps (`16` in quarantined retro).
- **Risk-Parity Tilt & V8 Pod Role:** Allocates proportionally to $\text{cap}_a \cdot s_a^{\text{H2}} / \max(\sigma_a, 0.25)$ (`cap = 1.0` BTC/ETH, `0.45` SOL, max `0.60`/asset) scaled by $0.96 \cdot m_{\text{HWM}}$, protected by 1m H3 adaptive ATR stops. Achieves the highest return skewness (`+0.3829`) of all 8 R15 families.

## 3. Mathematical Formulation

### 3.1 H2 v2 Unclipped Multi-Horizon Asymmetric Trend & Regime Probabilities

$$
z_h = \frac{C_t / \overline{C}_h - 1}{\max\!\left(\sigma_t / \sqrt{2191.5 / h},\; \epsilon_h\right)}, \qquad z_{\text{raw}} = 0.25 z_{18} + 0.45 z_{60} + 0.30 z_{180} \tag{1}
$$

$$
s_t^{\text{H2}} = \mathbf{1}\{z_{\text{raw}} > 0\} \cdot 1.35 \tanh(0.75 z_{\text{raw}}), \qquad p_{\text{bull}} = \sigma\!\left(z_{60} + z_{180}\right), \qquad p_{\text{bear}} = \sigma\!\left(-(z_{60} + z_{180} + 0.70)\right) \tag{2}
$$

$$
w_{a,t} = \min\!\left(0.60,\; \frac{\text{cap}_a \cdot s_{a,t}^{\text{H2}} / \max(\sigma_{a,t}, 0.25)}{\sum_j \text{cap}_j \cdot s_{j,t}^{\text{H2}} / \max(\sigma_{j,t}, 0.25)} \cdot 0.96 \cdot m_t^{\text{HWM}}\right) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $z_{18}, z_{60}, z_{180}$ | Volatility-normalized 4h distance-to-MA z-scores across `3d`, `10d`, and `30d` horizons (`eps = 0.02, 0.04, 0.06`) |
| $s_t^{\text{H2}} \in [0, 1.35]$ | Unclipped asymmetric upside trend score (convex above 1.0 prior to portfolio normalization; hard zero on downtrends) |
| $m_t^{\text{HWM}}$ | L7 Bull-Only HWM drawdown-cushion throttle (`dd_max = 0.22`, `dd_cushion = 0.10`, locked static whenever $p_{\text{bull}} < 0.62$) |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — ORTHOGONAL CONVEXITY POD 2 OF V8 HYDRA-META V2 (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0200, Romano–Wolf p_adj = 0.0230, Holm (M=8) p_Holm = 0.0810. Delivered standardized notional, CER_5 = +8.74%, Sharpe = 1.0601, positive skewness (+0.3829, highest in R15), and 36.25% MaxDD with 63 confirmed L7 Bull-Only HWM unlocks — serving as Pod 2 (25.97% mean weight) in V8 HYDRA-META v2.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Leung, T., & Li, X. (2015).** *Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit.* Int. J. Theor. Appl. Finance
2. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insur. Math. Econ., 53(3)
3. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* Int. J. Theor. Appl. Finance, 8(1)
4. **Grobys, K. (2025).** *Cryptocurrency Momentum Has (Not) Its Moments.* Financial Markets and Portfolio Management
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
7. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
8. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
10. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
11. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Mathematical Finance, 3(3), 241–276 (DOI: `10.1111/j.1467-9965.1993.tb00044.x`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tydeus,
  author      = {{Black Candle Research}},
  title       = {Tydeus: Round 15 Family V4 — H2 v2 Unclipped Multi-TF Asymmetric Trend + H3 v2 Adaptive ATR Stops + L7 Bull-Only HWM Ratchet},
  institution = {Black Candle Research},
  number      = {BCR-WP-172},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round15-v4-h2-v2-multitf-trend-h3-stops-l7-hwm/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-171 Pylades](./round15-v3-x5-v2-dual-venue-l2-obi-smart-router.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-173 Midas →](./round15-v5-charon-v2-bellman-carry-kalman-statarb.md)
