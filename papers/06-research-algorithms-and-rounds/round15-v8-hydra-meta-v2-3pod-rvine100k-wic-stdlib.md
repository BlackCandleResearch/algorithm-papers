[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round15-v8-hydra-meta-v2-3pod-rvine100k-wic-stdlib.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round15-v8-hydra-meta-v2-3pod-rvine100k-wic-stdlib/)

# BCR-WP-176 · Minerva

**Round 15 Family V8 — HYDRA-META v2 (M6) Bounded 3-Pod Ensemble (V7+V4+V5), 100,000-Path R-Vine Stress, Multi-Scale AUM, 0–60m Delay, Placebo & Pure-Stdlib Reference Engine**

*Minerva — The Sovereign Strategist of Three-Pod Meta-Allocation and Hundred-Thousand-Path Verification*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-176` |
| **Designation** | **Minerva** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Weekly causal 60d rolling M6 [15%, 60%] meta-allocation over 3 orthogonal pods (V7, V4, V5; strictly <= t-1 completed returns, G4 delta = 0.0) + pure-stdlib wic_candidate_r15/ shadow-paper engine |
| **Universe** | 3 orthogonal multi-asset pods (V7 TITAN-HYDRA 12-coin fusion + V4 APEX v2 BTC/ETH/SOL convexity + V5 Charon v2 zero-beta carry/stat-arb) across 4 fee schedules, 100k R-Vine crisis paths, and 9 AUM tiers (multi-scale institutional notional) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round15-v8-hydra-meta-v2-3pod-rvine100k-wic-stdlib.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round15-v8-hydra-meta-v2-3pod-rvine100k-wic-stdlib/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

**Round 15 Family V8 (`HYDRA-META v2`, Minerva)** is the institutional flagship and complete verification capstone of Phase 15. It allocates capital causally across three genuinely orthogonal pods — **Pod 1 `V7 TITAN-HYDRA`** (`30.56%` mean weight), **Pod 2 `V4 APEX v2`** (`25.97%` mean weight), and **Pod 3 `V5 Charon v2 + Kalman Stat-Arb`** (`43.47%` mean weight, rising to `49.36%` during the quarantined 2025–2026 crash) — via the **M6 Bounded `[15%, 60%]` Risk-Adjusted Softmax Meta-Allocator** (`compute_hydra_meta_weights_v2`), then subjects the ensemble to the full Round 15 institutional crucible: `100,000`-path `R-Vine` stress, `multi-scale institutional notional` AUM capacity curve, `0m–60m` real-1m execution delay ladder, `200`-permutation block placebo null audit, Purged CPCV/PBO, 5-tier DSR, and pure-stdlib `wic_candidate_r15/` `exact-zero` parity & `10/10` chaos certification.

> *Can a bounded `[15%, 60%]` online meta-allocator fusing directional fusion (`V7`), unclipped convexity (`V4`), and zero-beta carry/stat-arb (`V5`) achieve `100.00%` survival across `100,000` `R-Vine` crisis paths, scale profitably to `standardized notional` AUM without latency fragility, beat a `200`-perm block placebo (`p = 0.0050`), and match a pure-stdlib WIC controller to `exact-zero`?*

## 2. Algorithm Specification

- **M6 Bounded Online Meta-Allocator (`[15%, 60%]`):** Every 7 days (`t >= 15`), computes each pod's trailing 60-day cumulative PnL (%) and realized drawdown (%) strictly from history `<= t-1`, scores $S_k = (\text{PnL}_k - 0.5 \cdot \text{DD}_k) / \tau$ (`tau = 4.0` in V8 weekly loop; `1.5` default), applies numerically stabilized softmax, and iteratively projects onto $[0.15, 0.60]^3 \cap \Delta_3$ (8 iterations, tolerance `1e-7`).
- **Full Institutional Verification Suite:** Purged CPCV (`10` splits, `5` test groups, `252` paths, `5`-bar purge/embargo) yields **`PBO = 0.1627`** (`P(OOS < 0) = 0.1071`, median OOS `CER_5 = +18.78%`); **`100,000`-path `R-Vine` stress** yields **`100.00%` survival across all `10/10` multi-hazard regimes**; **Multi-Scale AUM ladder** stays positive through `standardized notional` (`+8.03% CER_5`, `0.90` Sharpe, `19.24 bp` total HL exec); **`0m–60m` delay ladder** shows zero decay (`+13.30% -> +13.45%`); **`200`-perm block placebo** clears at **`p = 0.0050`**.
- **Pure-Stdlib `wic_candidate_r15/` Drop-In (`0` Third-Party Imports):** Verified by `tests/`: AST-audited **0** forbidden imports (`numpy`/`scipy`/`pandas`/`requests`/`urllib`/`socket`/`http`), **exact `0.00000` math parity** (`stdlib_local_hurst`, `stdlib_skorokhod_halfwidth`, `stdlib_skorokhod_reflect`, `stdlib_hydra_meta_weights`), **`exact-zero` Decimal ledger conservation**, hard paper lock (`LIVE_ENABLED = False`, `ORDER_ROUTING_MODE = "SHADOW_PAPER_ONLY"`), and **10/10 Chaos Suite PASS**.

## 3. Mathematical Formulation

### 3.1 M6 Bounded `[15%, 60%]` Risk-Adjusted Softmax Meta-Allocator & R-Vine Survival Objective

$$
S_{k,t} = \frac{\text{PnL}_{k,[t-60,t-1]}(\%) - 0.5\,\text{DD}_{k,t-1}(\%)}{\tau}, \qquad \tilde{w}_{k,t} = \frac{\exp\!\left(\operatorname{clip}(S_{k,t} - \max_j S_{j,t}, -8, 8)\right)}{\sum_{j} \exp\!\left(\operatorname{clip}(S_{j,t} - \max_m S_{m,t}, -8, 8)\right)} \tag{1}
$$

$$
\mathbf{w}_t^{\text{M6}} = \Pi_{\Delta_3 \cap [0.15, 0.60]^3}(\tilde{\mathbf{w}}_t), \qquad r_t^{\text{V8}} = w_{\text{V7},t}^{\text{M6}} r_t^{\text{V7}} + w_{\text{V4},t}^{\text{M6}} r_t^{\text{V4}} + w_{\text{V5},t}^{\text{M6}} r_t^{\text{V5}} \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $\mathbf{w}_t^{\text{M6}} \in [0.15, 0.60]^3$ | Bounded 3-pod simplex weights (mean pre-2025: `V7 = 30.56%`, `V4 = 25.97%`, `V5 = 43.47%`; retro: `25.43% / 25.21% / 49.36%`) |
| $\tau = 4.0$ | Softmax temperature parameter inside `build_family_v8_from_pods` & `TitanHydraV2StdlibAlgo` |
| $\Pi_{\Delta_3 \cap [0.15, 0.60]^3}$ | Iterative bounded-simplex projection preserving exact `exact-zero` parity between `core_r15.math_v2` and pure-stdlib `wic_candidate_r15/` |

## 5. Governance & Research Firewall

- **Status:** EXPLORATORY RESEARCH — FULL INSTITUTIONAL AUDIT & PURE-STDLIB WIC PARITY PASS (LIVE_ENABLED = False, DEPLOYMENT_AUTHORITY = False, ORDER_ROUTING_MODE = "SHADOW_PAPER_ONLY") — p_boot = 0.0250, Romano–Wolf p_adj = 0.0270, Holm (M=8) p_Holm = 0.0810, DSR_T1 = 0.9183 (T1b = 0.9508, T2 = 0.5070, T3 = 0.1239, T4 = 0.0784). Delivered standardized notional, CER_5 = +11.59%, Sharpe = 1.0645, 21.35% MaxDD (quarantined 2025–2026 12.61% MaxDD), Purged CPCV PBO = 0.1627 (median OOS CER_5 = +18.78%), 100.00% survival across 100,000 R-Vine crisis paths (10/10 regimes), positive net CER_5 from standardized notional (+13.27%) through standardized notional (+8.03%), zero 0m -> 60m latency decay, 200-perm block placebo p = 0.0050, and pure-stdlib wic_candidate_r15/ 0 forbidden imports + exact-zero Decimal parity + 10/10 chaos PASS.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Dißmann, J., Brechmann, E. C., Czado, C., & Kurowicka, D. (2013).** *Selecting and Estimating Regular Vine Copulae and Application to Financial Returns.* (DOI: `10.1016/j.csda.2012.08.010`)
2. **Herbster, M., & Warmuth, M. K. (1998).** *Tracking the Best Expert.* Machine Learning, 32(2), 151–178 (DOI: `10.1023/a:1007424614876`)
3. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* (DOI: `10.1214/23-STS894`)
4. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017).** *The Probability of Backtest Overfitting (CPCV / PBO).* (DOI: `10.21314/JCF.2016.322`)
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
7. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
8. **Kato, T. (2014).** *Non-linearity of Market Impact Functions: Empirical and Simulation-Based Studies.* (DOI: `10.11540/jsiamt.24.3_203`)
9. **Lehalle, C.-A., & Mounjid, O. (2017).** *Limit Order Strategic Placement with Adverse Selection Risk and the Role of Latency.*
10. **Gârleanu, N., & Pedersen, L. H. (2013).** *Dynamic Trading with Predictable Returns and Transaction Costs.* Journal of Finance, 68(6), 2309–2340 (DOI: `10.1111/jofi.12080`).
11. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
12. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
13. **Almgren, R., & Chriss, N. (2001).** *Optimal Execution of Portfolio Transactions.* Journal of Risk, 3(2), 5–39.
14. **Grossman, S. J., & Zhou, Z. (1993).** *Optimal Investment Strategies for Controlling Drawdowns.* Mathematical Finance, 3(3), 241–276.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026minerva,
  author      = {{Black Candle Research}},
  title       = {Minerva: Round 15 Family V8 — HYDRA-META v2 (M6) Bounded 3-Pod Ensemble (V7+V4+V5), 100,000-Path R-Vine Stress, Multi-Scale AUM, 0–60m Delay, Placebo \& Pure-Stdlib Reference Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-176},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round15-v8-hydra-meta-v2-3pod-rvine100k-wic-stdlib/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-175 Crius](./round15-v7-titan-hydra-grand-fusion-loo-ablation.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-177 Calchas →](./round16-p1-v1-multilag-hurst-v3-velocity.md)
