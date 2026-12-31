[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round18-u6-9m-1m-intraday-stopgap-audit-and-hydra-ultra-12h-stdlib.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round18-u6-9m-1m-intraday-stopgap-audit-and-hydra-ultra-12h-stdlib/)

# BCR-WP-198 · Vesta

**Round 18 Stage 8 — 9.19M Real 1m-Bar Intraday Stop-Gap & Latency Audit, Quarantined 2025–2026 Retro Stress & Pure-Stdlib HYDRA-ULTRA 12h Engine**

*Vesta — The Roman Keeper of the Unbroken Hearth, Nine-Million-Minute Audit, and Zero-Residual Stdlib Ledger*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-198` |
| **Designation** | **Vesta** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Real 1m (60s) intrabar audit (0m, 1m, 5m, 15m, 30m, 60m, 120m execution shifts) over 12h_p0 target weights + causal 12h pure-stdlib controller (730.5 bars/yr) |
| **Universe** | 3-asset liquid core (BTC/USD, ETH/USD, SOL/USD, 9,189,730 sealed pre-2025 1m bars, holdout_rows_parsed == 0); quarantined 2025–2026 retro stress (qualifying_eligible = False) |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round18-u6-9m-1m-intraday-stopgap-audit-and-hydra-ultra-12h-stdlib.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round18-u6-9m-1m-intraday-stopgap-audit-and-hydra-ultra-12h-stdlib/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 18 Stage 8 & `wic_candidate_r18/` (`U6`, Vesta)** pairs two strict operational-integrity tests: (1) an unforgiving **`9,189,730`-bar real `1m` intraday execution, latency (`0m -> 120m`), and `-8%` intrabar stop-gap audit** plus quarantined `2025–2026` retrospective crash stress (`C7_12H_P0_RETRO`), and (2) a **100% pure-stdlib `wic_candidate_r18/` reference controller** (`0` third-party imports AST-verified, `exact-zero` `Decimal` conservation residual, `10/10` chaos resilience, `LIVE_ENABLED = False`, `ORDER_ROUTING_MODE = "SHADOW_PAPER_ONLY"`).

> *Does a `12h` signal survive `0m..120m` real `1m`-bar execution delays and naive `-8%` intrabar hard stops, and can the complete `HYDRA-ULTRA 12h` causal weight step + exact `Decimal` ledger run in zero-dependency Python stdlib?*

## 2. Algorithm Specification

- **Real `9.19M` `1m`-Bar Intraday Stop-Gap & Latency Audit (`run_real_1m_intraday_audit`):** Maps every `12h_p0` bar close `ts_eval` to `exec_ts = ts_eval + 60 * delay_m` via exact `np.searchsorted` on sealed pre-2025 `1m` arrays (`BTC/ETH/SOL`, `9,189,730` bars, `holdout_rows_parsed == 0`), computes the exact worst `1m` low between consecutive fills, and forces a realistic gap stop-out (`-8% - 15 bp` slippage) whenever any held position (`w > 0.02`) touches `-8%` intrabar.
- **Honest Falsification of Naive `-8%` Intrabar Hard Stops:** Applying a flat `-8%` `1m` intrabar stop to `12h` trend signals triggers **`391–405` intrabar stop-outs**, whipsawing MaxDD from `9.98%` (bar-close `12h_p0`) to **`77.89%–81.37%`** and turning `CER_5` negative (`-22.40%` at `1m` delay to `-29.13%` at `120m`), even though raw CAGR stays positive (`+20.35%..+26.74%`). This provides an unambiguous empirical proof that `12h` trend engines require volatility-scaled / bar-close exits rather than tight fixed `-8%` `1m` stops.
- **Pure-Stdlib `HYDRA-ULTRA 12h` Controller :** Uses exclusively `dataclasses`, `decimal`, `math`, and `typing` (`sys.stdlib_module_names` AST-verified in ): computes `20`-bar Kaufman Efficiency Ratio `ER`, multi-lag (`2, 4, 8`) variance-ratio Hurst `H`, dual-horizon momentum (`0.6 * mom_14 + 0.4 * mom_42`), `730.5`-bars/yr annualized vol scaling (`target_vol = 0.28`, floor `0.12`, cap `1.5x`), `ER × Hurst` multiplier with `conformal_floor = 0.58`, and cubic Skorokhod no-trade reflection (`kappa = 0.045`).
- **Exact `Decimal` Conservation & `10/10` Chaos Suite:** Verifies a 3-step `BUY -> TRIM -> EXIT` cycle at `4 bp` (`ROUND_HALF_UP` to `exact-zero.01`, `1e-8` qty precision) yielding **`exact-zero` conservation residual** (`final_cash = standardized notional`, `fees = standardized notional`) and `10/10` finite `[0, 1]` weight outputs under empty, zero, constant, crash, exponential, alternating, `1e-6`, and `1e8` price shocks.

## 3. Mathematical Formulation

### 3.1 Pure-Stdlib `HYDRA-ULTRA 12h` Weighting & Skorokhod Reflection

$$
\operatorname{ER}_{20} = \frac{|C_t - C_{t-20}|}{\sum_{k=1}^{20} |C_{t-k+1} - C_{t-k}|}, \qquad H_q = \operatorname{clip}\!\left(\frac{1}{2}\frac{\ln(V_q / V_1)}{\ln q},\, 0.15,\, 0.90\right), \quad q \in \{2, 4, 8\} \tag{1}
$$

$$
m_t = \max\!\left(0.58,\; 0.5(0.5 + \operatorname{ER}_{20}) + 0.5(0.5 + \max(0, \bar{H} - 0.35))\right), \qquad s_t = \max(0,\, (0.6\,r_{14} + 0.4\,r_{42}) \cdot \min(1.5, \tfrac{0.28}{\max(\hat{\sigma}_{\text{ann}}, 0.12)}) \cdot m_t) \tag{2}
$$

$$
w_t = \begin{cases} w_{t-1}, & |w_t^{\text{tgt}} - w_{t-1}| \le \kappa \\ w_t^{\text{tgt}} - \operatorname{sgn}(w_t^{\text{tgt}} - w_{t-1})\frac{\kappa}{2}, & |w_t^{\text{tgt}} - w_{t-1}| > \kappa \end{cases} \qquad (\kappa = 0.045) \tag{3}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\operatorname{ER}_{20}, \bar{H}$ | 20-bar Kaufman Efficiency Ratio and mean multi-lag (`q=2,4,8`) log-return variance-ratio Hurst exponent |
| $\hat{\sigma}_{\text{ann}}$ | Trailing 30-bar `12h` log-return volatility annualized by $\sqrt{730.5}$ |
| $\kappa = 0.045$ | Pure-stdlib Skorokhod no-trade deadband half-width suppressing low-value churn |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — PURE-STDLIB WIC PASS & HONEST 1M INTRABAR STOP-GAP EXPOSURE (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False, ORDER_ROUTING_MODE = SHADOW_PAPER_ONLY) — Pure-stdlib passes AST stdlib check (0 non-stdlib imports), 0.00 Decimal conservation residual, 10/10 chaos tests, and 3/3 pytest; quarantined 2025-2026 retro C7_12H_P0 holds 6.39% MaxDD; real 9,189,730 1m-bar audit honestly falsifies naive -8% intrabar hard stops on 12h signals (391-405 stop triggers, 77.89%-81.37% DD, CER_5 -22.40%..-29.13%, 0m->120m decay -4.48 pp CAGR).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Lehalle, C.-A., & Mounjid, O. (2017).** *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency.* Working Paper
2. **Kato, T. (2014).** *Non-linearity of Market Impact Functions: Empirical and Simulation-Based Studies.* (DOI: `10.11540/jsiamt.24.3_203`)
3. **Mikhailov, A. Yu. (2020).** *Development of the Cryptocurrency Market: The Hurst Method.*
4. **Soloviov, E. (2025).** *Conformal Prediction for Financial Returns: Where Coverage Survives and Where It Breaks.*
5. **Barndorff-Nielsen, O. E., Hansen, P. R., Lunde, A., & Shephard, N. (2011).** *Multivariate Realised Kernels: Consistent Positive Semi-Definite Estimators of the Covariation of Equity Prices with Noise and Non-Synchronous Trading.*
6. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Statistical Science (DOI: `10.1214/23-STS894`)
7. **Kaufman, P. J. (1995).** *Smarter Trading: Improving Performance in Changing Markets.* McGraw-Hill.
8. **Lo, A. W., & MacKinlay, A. C. (1988).** *Stock Market Prices Do Not Follow Random Walks: Evidence from a Simple Specification Test.* Review of Financial Studies, 1(1), 41–66.
9. **Shreve, S. E., & Soner, H. M. (1994).** *Optimal Investment and Consumption with Transaction Costs.* Annals of Applied Probability, 4(3), 609–692.
10. **Almgren, R., & Chriss, N. (2001).** *Optimal Execution of Portfolio Transactions.* Journal of Risk, 3(2), 5–39.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026vesta,
  author      = {{Black Candle Research}},
  title       = {Vesta: Round 18 Stage 8 — 9.19M Real 1m-Bar Intraday Stop-Gap \& Latency Audit, Quarantined 2025–2026 Retro Stress \& Pure-Stdlib HYDRA-ULTRA 12h Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-198},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round18-u6-9m-1m-intraday-stopgap-audit-and-hydra-ultra-12h-stdlib/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-197 Eurybia](./round18-u5-5billion-path-garch-evt-student-t-clayton-copula.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-199 Aeacus →](../07-market-scanner-engines/indicator-engine-and-governance.md)
