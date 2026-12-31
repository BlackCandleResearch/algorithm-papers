[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Palinurus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round7-w-dynamic-cartea-jaimungal-maker/)

# BCR-WP-127 · Palinurus

**Round 7 Family W — Dynamic Cartea–Jaimungal Adaptive-Offset, Microstructure-Drift Horizon & Two-Tranche Split 1m Post-Only Execution Engine**

*Palinurus — The Adaptive-Drift Microstructure Helmsman*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-127` |
| **Designation** | **Palinurus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Event-driven post-netting 1m adaptive microstructure router (core_r7/) on a single standardized notional shared-cash Decimal ledger (T_hor in {0, 5, 15, 30, 60}m) |
| **Universe** | Joint XBTUSD + ETHUSD 4-sleeve netted book (W_P1, W_S1) plus standalone XBTUSD (W_S2) and ETHUSD (W_S3) P150 breakout validation |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Palinurus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round7-w-dynamic-cartea-jaimungal-maker/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 6 Family O (**Tiphys**) verified significant starter-tier post-only execution alpha (`O_P1`: `standardized notional`, `p = 0.0001` vs `80 bp` taker; `O_S2`: `standardized notional` on BTC P150) using coarse static signal categories (`60m` scheduled / `15m` breakout) and fixed offsets. Yet `O_P1` remained blind to real-time `1m` order-flow imbalance (`OFI`), intrabar range volatility, and adverse short-horizon drift (`standardized notional` fallback chase drag) and routed large `> standardized notional` net orders as undivided single blocks.

**Round 7 Family W (Palinurus)** upgrades the pure-`Decimal` hybrid ledger (`core_r7/`, `exact-zero` pre-2019 taker parity vs `core_r6/`) with strictly causal trailing `30m` signed-volume `OFI`, Parkinson `1m` range volatility, dynamic Cartea–Jaimungal skewed limit offsets $`\Delta_{\text{off},t} \in [1, 40]\text{ bp}`$, adaptive urgency horizons $`T_{\text{hor},t} \in \{5, 15, 30, 60\}\text{m}`$, and optional `2`-tranche `50%/50%` staggered splitting (`W_S1`) on net orders `> standardized notional`.

> *Does adapting post-only limit offsets, passive urgency horizons, and 2-tranche child splitting to real-time causal `30m` `OFI` and Parkinson volatility outperform both `80 bp` netted taker AND Round 6's static urgency router `O_P1` without breaking zero-optimism pass-through physics?*

## 2. Algorithm Specification

- **Strictly Causal `30m` Microstructure State (`FamilyWFrozenConfig`, `close_ts <= t_place`):** Computed over completed `1m` bars (`micro_lookback_minutes = 30`, `min_micro_obs = 10`, zero placement-bar lookahead): signed-volume bar imbalance $`\operatorname{OFI}_{30\text{m}}`$, `50/50` blend of Parkinson (1980) `1m` range volatility and `60m` adjacent close-to-close volatility, and signed adverse drift combining normalized `30m` momentum and `OFI`.
- **Dynamic Adaptive Horizon $`T_{\text{hor},t} \in \{0, 5, 15, 30, 60\}\text{m}`$:**
- `ORDER_URGENCY_PROTECTIVE_STOP`: **ALWAYS immediate `100%` taker (`T_hor = 0m`, zero splitting).**
- `ORDER_URGENCY_BREAKOUT`: `5m` when $`\text{adverse\_drift}_t \ge 1.25`$; `15m` on $`(-0.50, 1.25)`$; relaxes to `30m` when $`\le -0.50`$.
- `ORDER_URGENCY_SCHEDULED`: `15m` when $`\text{adverse\_drift}_t \ge 1.75`$; `30m` on $`[0.75, 1.75)`$; relaxes to `60m` when $`\lt 0.75`$.
- **Dynamic Cartea–Jaimungal Post-Only Offset:** $`\kappa_{\text{CJ}} = 0.25`$, $`\phi_{\text{drift}} = 2.5\text{ bp}`$, clipped to `[1.0, 40.0] bp` (`25 bp` Kraken starter maker / `16 bp` Pro40 / `40 bp` stress / `80 bp` taker fallback).
- **Two-Tranche Split (`W_S1_TWO_TRANCHE_SPLIT_4SLEEVE`):** Splits non-protective external net orders `> standardized notional` into `2 × 50%` passive child tranches at `t_0` and `t_0 + 15m` (`900s`), each with independent causal `30m` microstructure state, strict pass-through, and fallback accounting.
- **Zero-Optimism Pass-Through Physics & Stress:** Never fills on $`t_{\text{place}}`$; requires strict `low_1m < P_lim(1 - eps_queue)` (`BUY`) or `high_1m > P_lim(1 + eps_queue)` (`SELL`) across `eps_queue in {0, 5, 15, 30} bp`, maker fee `{0, 16, 25, 40} bp`, and `50%` MC passive fill-miss haircut (`seed = 20261225`).
- **Matrix Coverage (`307` pre-registered cells: `R7-W-0001..0307`):** `293` verified + `9` excluded + `5` blocked (`3` Kraken historical L2 LOB + `2` Hyperliquid; `0` failed, `0` skipped).

## 3. Mathematical Formulation

### 3.1 Causal `30m` Order-Flow Imbalance, Parkinson Range Vol & Signed Adverse Drift

```math
\operatorname{OFI}_{30\text{m}}(t_{\text{place}}) = \frac{\sum_{j \in \mathcal{W}_{30\text{m}}} \operatorname{sign}(C_j - O_j)\,V_j}{\max\!\left(\sum_{j \in \mathcal{W}_{30\text{m}}} V_j,\; 10^{-12}\right)}, \qquad \hat{\sigma}_{P,1\text{m}} = \sqrt{\frac{1}{4\ln(2)\,m}\sum_{j \in \mathcal{W}_{30\text{m}}}\left(\ln\frac{H_j}{L_j}\right)^2} \tag{1}
```

```math
\hat{\sigma}_{\text{eff},1\text{m}} = \max\!\left(0.50\,\hat{\sigma}_{P,1\text{m}} + 0.50\,\hat{\sigma}_{CC,1\text{m},60},\; 10^{-6}\right), \qquad z_{\text{mom},30\text{m}} = \operatorname{clip}\!\left(\frac{\ln(C_{\text{last}}/O_{\text{first}})}{\max(\hat{\sigma}_{\text{eff},1\text{m}}\sqrt{m}, 10^{-8})},\; -4,\; 4\right) \tag{2}
```

```math
\text{adverse\_drift}_t = s_{\text{side}}\cdot\operatorname{clip}\!\left(0.50\,z_{\text{mom},30\text{m}} + 0.50\,(2.0\,\operatorname{OFI}_{30\text{m}}),\; -3.0,\; 3.0\right) \tag{3}
```

### 3.2 Dynamic Cartea–Jaimungal Offset & `exact-zero`-Residual 4-Stage Execution Attribution

```math
\Delta_{\text{base},t} = 10^4\,\kappa_{\text{CJ}}\,\hat{\sigma}_{\text{eff},1\text{m}}\sqrt{T_{\text{hor},t}}, \qquad \Delta_{\text{off},t} = \operatorname{clip}\!\left(\Delta_{\text{base},t} - \phi_{\text{drift}}\cdot\text{adverse\_drift}_t,\; 1.0\text{ bp},\; 40.0\text{ bp}\right) \tag{4}
```

```math
\Delta\text{USD}_{\text{exec}} \equiv \text{MakerFeeSaved} + \text{PriceImprovement} - \text{AdverseSelectionDrag} \qquad (\text{max residual} = \mathrm{C}_{\mathrm{notional}}\times 10^{-13}) \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\operatorname{OFI}_{30\text{m}}, \hat{\sigma}_{P,1\text{m}}, \hat{\sigma}_{\text{eff},1\text{m}}`$ | Strictly causal `30m` signed-volume bar imbalance, Parkinson `1m` range vol, and blended `1m` vol |
| $`s_{\text{side}}, \text{adverse\_drift}_t`$ | Order direction (`+1` BUY / `-1` SELL) and signed hostile order-flow/momentum pressure score |
| $`T_{\text{hor},t}, \Delta_{\text{off},t}`$ | Dynamic passive timeout horizon (`{5, 15, 30, 60}m`; `0m` for stops) and skewed post-only offset (`[1, 40] bp`) |
| $`\varepsilon_{\text{queue}}`$ | Queue-penetration pass-through margin (`5 bp` primary; swept over `{0, 5, 15, 30} bp`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) (Obj-1 FAIL, Obj-2 FAIL, p_IUT = 1.0000 mismatch-clamped & trailed 40 bp taker, p_Holm = 1.0000, p_RW = 1.0000) — Verified Breakthrough R7_DISC_5 (Part 2): W_P1 (77,746.71) beat 80 bp netted taker by +2,928.20 (p_30d = 0.0001, 4.55e-13 4-stage residual) and survived 50% MC fill-miss (+1,282.74); standalone W_S2 BTC P150 hit standardized notional
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Cartea, Á., Donnelly, R., & Jaimungal, S. (2018).** *Enhancing Trading Strategies with Order Book Signals.* Appl. Math. Finance, 25(1), 1–35 (`CDJ-2018-OBSIGNALS`, DOI: `10.1080/1350486X.2018.1434009`).
2. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Math. Financ. Econ., 10, 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
3. **Avellaneda, M., & Stoikov, S. (2008).** *High-Frequency Trading in a Limit Order Book.* Quant. Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
4. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quant. Finance, 17(1), 21–39 (`CONT-KUKANOV-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
5. **Lehalle, C.-A., & Mounjid, O. (2017).** *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency.* Market Microstructure & Liquidity, 3(1) (`LEHALLE-MOUNJID-2017-LOB`, DOI: `10.1142/S2382626617500095`).
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* J. Portf. Manag., 40(5), 94–107 (`BLDP-2014-DSR`, DOI: `10.3905/jpm.2014.40.5.094`).
7. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* J. Comput. Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
8. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
9. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
10. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* Journal of Business, 53(1), 61–65 (`PARKINSON-1980-RANGE`, DOI: `10.1086/296071`).
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scand. J. Stat., 6(2), 65–70 (`JSTOR 4615733`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026palinurus,
  author      = {{Black Candle Research}},
  title       = {Palinurus: Round 7 Family W — Dynamic Cartea–Jaimungal Adaptive-Offset, Microstructure-Drift Horizon \& Two-Tranche Split 1m Post-Only Execution Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-127},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round7-w-dynamic-cartea-jaimungal-maker/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-126 Arges](./round7-v-hybrid-5m-har-cj-gas-evt-sizer.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-128 Aeneas →](./round7-x-flagship-6sleeve-stack-and-2500path-stress.md)
