[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round17-c5-multiclock-1d-4h-1h-fusion-btc-hazard.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round17-c5-multiclock-1d-4h-1h-fusion-btc-hazard/)

# BCR-WP-189 · Hemera

**Round 17 Family C5 — True 3-Clock Multi-Timeframe Fusion (1d Macro EMA200/Hurst/BOCPD + 4h Core Signal/Carry + 1h OwnBTCCrashHazard Execution)**

*Hemera — The Tri-Horizon Goddess of Daily Macro Light, Four-Hour Core, and Hourly Crash Watch*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-189` |
| **Designation** | **Hemera** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | True 3-clock hierarchical execution on 1h grid (1d closed-bar macro filter -> 4h closed-bar core weights -> 1h immediate OwnBTCCrashHazard exit; G4 multi-clock poison delta = 0.0) |
| **Universe** | 3-asset liquid crypto universe (BTC/USD, ETH/USD, SOL/USD) aligned causally across native 1h, 4h, and 1d sealed pre-2025 Kraken vaults (HOLDOUT_CUTOFF_TS = 1735689600, holdout_rows_parsed_total = 0) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round17-c5-multiclock-1d-4h-1h-fusion-btc-hazard.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round17-c5-multiclock-1d-4h-1h-fusion-btc-hazard/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Single-timeframe strategies face an inescapable trade-off: `1d` captures macro regimes with low turnover but reacts too slowly to flash cascades, whereas `1h` sees crashes fast but churns in chop. **Round 17 Family C5 (Hemera)** resolves this tension via a **strictly causal 3-clock hierarchy** running on the `1h` execution grid (`_align_higher_tf_signal_to_panel` projects ONLY completed `close_ts <= t_1h` bars, verified by independent `r17_reviewer` real-bar future-poison test with `pre_max_delta = 0.0`): the **`1d` clock** sets macro `EMA120/EMA200` permission, 60-day Local Hurst, and `M106` BOCPD shock probability; the **`4h` clock** generates core `V1 + YZ/HAR-RV + Hurst + Conformal + F104` weights; and the **`1h` clock** fires immediate `OwnBTCCrashHazard4h1h` crash exits (bypassing the 3-day normal rebalance grid).

> *Can a strictly causal 3-clock architecture (`1d` macro × `4h` core × `1h` fast crash shield) slash drawdown below `16%` across both pre-2025 and quarantined 2025–2026 crashes while remaining statistically significant (`DSR_T1 > 0.95`)?*

## 2. Algorithm Specification

- **Strict Multi-Clock Causal Projection (`_align_higher_tf_signal_to_panel`):** Maps completed `1d` and `4h` signals onto every `1h` bar via `idx = searchsorted(src_close_ts, dst_close_ts, side='right') - 1`, guaranteeing zero intrabar leakage (`G4` real-bar poison test verified `pre_max_delta == 0.0` with active `post_max_delta > 0`).
- **Three-Tier Signal Hierarchy (`run_family_c5_multiclock`):** (1) `1d` macro tier: `1.0` above `EMA120`, `0.72` between `EMA200` and `EMA120`, `0.35` below `EMA200`, modulated by 1d Hurst; (2) `4h` core tier: `V1` trend + `P3` YZ/HAR-RV + `M3` Hurst + `P4` conformal dial + `F104` ER boost; (3) `1h` execution tier: immediate zero-weight override whenever `OwnBTCCrashHazard4h1h` fires on `1h` bars (`reb_mask = 3d_grid | hazard_fire`) plus `4.0x` ATR stop.
- **Drawdown Defense & `C8` Synergy:** Delivers **`15.13%` pre-2025 MaxDD** and **`10.16%` quarantined 2025–2026 MaxDD** (`standardized notional` positive retro wealth), `+14.07%` pre-2025 `CER_5` (`+12.35%` WF OOS, tiny `1.72 pp` IS-to-OOS decay), `DSR_T1 = 0.9658` (`T1b = 0.9825`), and earns **`19.4%` mean online weight** as an orthogonal defensive pod inside `C8 HYDRA-OMEGA`.

## 3. Mathematical Formulation

### 3.1 Strictly Causal Cross-Clock Projection & Tri-Horizon Allocation Rule

$$
\pi_{s \to 1h}(x; t) = x_{\max\{\tau \,:\, \text{close\_ts}_s(\tau) \le \text{close\_ts}_{1h}(t)\}}, \qquad s \in \{4h, 1d\} \tag{1}
$$

$$
p^{\text{macro}}_{i,1d} = \begin{cases} 1.00, & C^{(1d)}_{i} \ge \text{EMA}^{(1d)}_{120,i} \\ 0.72, & \text{EMA}^{(1d)}_{200,i} \le C^{(1d)}_{i} < \text{EMA}^{(1d)}_{120,i} \\ 0.35, & C^{(1d)}_{i} < \text{EMA}^{(1d)}_{200,i} \end{cases} \tag{2}
$$

$$
w^{\text{raw}}_{i,t} = \begin{cases} 0, & \text{hazard\_fire}^{(1h)}_{\text{BTC},t} = 1 \\ \operatorname{clip}\!\left(\pi_{4h\to 1h}(w^{\text{core}}_{i})\cdot \pi_{1d\to 1h}(p^{\text{macro}}_{i})\cdot\left(0.85 + 0.30(\pi_{1d\to 1h}(\hat{H}^{(1d)}_i) - 0.50)\right)\cdot d^{\text{BTC},1h}_{\text{haz},t},\; 0,\; 0.58\right), & \text{otherwise} \end{cases} \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\pi_{s \to 1h}(x; t)$ | Strictly causal closed-bar lookup mapping completed `4h` or `1d` state onto the `1h` execution timestamp (`G4 delta = 0.0`) |
| $p^{\text{macro}}_{i,1d}$ | Daily macro trend permission ladder (`1.0 / 0.72 / 0.35`) from `EMA120` and `EMA200` |
| $\text{hazard\_fire}^{(1h)}_{\text{BTC},t}$ | Hourly `OwnBTCCrashHazard4h1h` binary trigger that overrides the 3-day rebalance grid to flatten exposure immediately |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — LOW-DRAWDOWN 3-CLOCK ENGINE & POD 2 OF C8 HYDRA-OMEGA (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False) — p_boot = 0.0265, Romano–Wolf p_adj = 0.0265, Holm (M=8) p_Holm = 0.0350 (< 0.05), DSR_T1 = 0.9658 (T1b = 0.9825). Pre-2025 standardized notional, CER_5 = +14.07%, Sharpe = 1.2888, MaxDD = 15.13%, WF 2022–24 OOS CER_5 = +12.35%; quarantined retro 2025–2026 standardized notional (10.16% DD); 19.4% mean weight in C8.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Adams, R. P., & MacKay, D. J. C. (2007).** *Bayesian Online Changepoint Detection.* arXiv:0710.3742
2. **Wood, K., Roberts, S., & Zohren, S. (2021).** *Slow Momentum with Fast Reversion: A Trading Strategy Using Deep Learning and Changepoint Detection.* J. Financial Data Science
3. **Daniel, K., & Moskowitz, T. J. (2014).** *Momentum Crashes.* J. Financ. Econ.
4. **Gibbs, I., & Candès, E. (2021).** *Adaptive Conformal Inference Under Distribution Shift.* NeurIPS (arXiv:2106.00170v3)
5. **Takaishi, T. (2019).** *Rough Volatility and Trading Volume of Bitcoin.* Asia-Pacific Financial Markets / arXiv
6. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and Heterogeneous Autoregressive Models.* J. Time Ser. Anal.
7. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
8. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
9. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
10. **Müller, U. A., et al. (1997).** *Volatilities of Different Time Resolutions — Analyzing the Dynamics of Market Components.* J. Empirical Finance, 4(2–3), 213–239.
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hemera,
  author      = {{Black Candle Research}},
  title       = {Hemera: Round 17 Family C5 — True 3-Clock Multi-Timeframe Fusion (1d Macro EMA200/Hurst/BOCPD + 4h Core Signal/Carry + 1h OwnBTCCrashHazard Execution)},
  institution = {Black Candle Research},
  number      = {BCR-WP-189},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round17-c5-multiclock-1d-4h-1h-fusion-btc-hazard/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-188 Pomona](./round17-c4-asymmetric-trim-reentry-hartilt-v1-carry-sweep.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-190 Concordia →](./round17-c6-bellman-wedge-vs-skorokhod-charon-statarb.md)
