[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Tiphys.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round6-o-urgency-hybrid-maker-router/)

# BCR-WP-119 · Tiphys

**Round 6 Family O — Signal-Urgency-Aware Hybrid 15m / 60m Post-Only Maker / Taker Execution Router**

*Tiphys — The Urgency-Aware Execution Helmsman*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-119` |
| **Designation** | **Tiphys** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Stage-0 pure-Decimal cross-sleeve netting (4h/weekly) → Stage-1 conservative 1m strict pass-through post-only maker (60m scheduled / 15m breakout) + instant 1m taker stops |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot across 4 netted sleeves (BTC, ETH) × (P150, Weekly Linear) plus standalone BTC P150 & ETH P150 validation |
| **Formal Equations** | 6 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Tiphys.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round6-o-urgency-hybrid-maker-router/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 5 Family J (`R5_DISC_2`) uncovered a crucial microstructure asymmetry: uniform `60m` passive post-only limit orders significantly enriched slow weekly rebalances (`J_S1`: `standardized notional`, `p = 0.0001`), whereas holding breakout orders passively for `60m` incurred `standardized notional` of runaway chase drag on BTC `P150` (`J_P1`), turning net delta negative — yet cutting breakout horizon to `15m` immediately flipped `P150` deeply positive.

Round 6 Family O fuses that signal-urgency discovery with Round 5 Family L's cross-sleeve netted `4-Sleeve` shared-cash pure-`Decimal` ledger (`core_r6/`):

1. **Stage-0 Internal Cross-Sleeve Netting (`exact-zero` Fee):** Opposing orders between `(BTC_P150, BTC_WKLIN)` and `(ETH_P150, ETH_WKLIN)` cancel internally with exact accounting identity $`\text{gross\_intended} \equiv \text{net\_external} + \text{eliminated}`$ (`standardized notional` eliminated on `O_P1`).
2. **Stage-1 Urgency-Tiered `1m` Post-Only Maker / Taker Dispatch:** Routes post-netting residual orders by urgency class — `60m` passive limit for scheduled rebalances, `15m` tight passive limit (or `5m`-Bipower jump-ratio taker bypass in `O_S1`) for `4h` `P150` breakouts, and `0m` immediate taker for `1m` `2 × ATR14` protective stops.

> *Does urgency-tiered `15m / 60m` conservative post-only maker routing across the netted 4-sleeve book (`O_P1`) deliver a statistically significant, `exact-zero`-residual net dollar and `CER_5` gain over `80 bp` netted taker execution — and does that edge survive an adversarial `50%` Monte Carlo random passive fill-miss shock?*

## 2. Algorithm Specification

- **Stage-0 Pure-`Decimal` Cross-Sleeve Order Netting:**
- Aggregate desired signed base-unit order deltas across all sleeves sharing asset $`a \in \{\text{BTC}, \text{ETH}\}`$ before touching the external market. Internal offset notional pays zero exchange fee and zero slippage.
- **Stage-1 Cartea–Jaimungal / Avellaneda–Stoikov Volatility-Scaled Limit Offset:**
- From strictly prior adjacent `1m` returns over the trailing `60` minutes (`min 15` valid obs), compute causal volatility $`\hat{\sigma}_{1\text{m},60}`$ and horizon-scaled offset $`\Delta_{\text{off}}(T_{\text{hor}}) = \operatorname{clip}(0.25\,\hat{\sigma}_{1\text{m},60}\sqrt{T_{\text{hor},\min}},\; 2\text{ bp},\; 40\text{ bp})`$.
- Tick-round passive post-only limit strictly behind reference price $`P_{\text{ref}}`$: $`P_{\text{lim}}^{\text{BUY}} = \operatorname{floor\_tick}(P_{\text{ref}}(1 - \Delta_{\text{off}}))`$, $`P_{\text{lim}}^{\text{SELL}} = \operatorname{ceil\_tick}(P_{\text{ref}}(1 + \Delta_{\text{off}}))`$.
- **Three-Tier Signal-Urgency Dispatch (`O_P1_URGENCY_HYBRID_4SLEEVE`):**
- `ORDER_URGENCY_SCHEDULED` (weekly / cross-sleeve drift rebalances, `5 pp` L1 band): `T_hor = 60m` passive post-only limit.
- `ORDER_URGENCY_BREAKOUT` (`4h` `P150` Donchian entries/exits): tight `T_hor = 15m` passive post-only limit.
- `ORDER_URGENCY_PROTECTIVE_STOP` (`1m` `2 × ATR14` stop): immediate `100%` taker (`T_hor = 0m`).
- **Zero-Optimism Strict Pass-Through `1m` Fill Physics (`eps_queue = 5 bp`):**
- On strictly subsequent `1m` bars ($`t_m \gt t_{\text{place}}`$ inside $`[t_{\text{place}}, t_{\text{place}} + T_{\text{hor}}]`$), a resting BUY fills **only** if $`L_{1\text{m}}(m) \lt P_{\text{lim}}^{\text{BUY}}(1 - \varepsilon_{\text{queue}})`$; a resting SELL fills **only** if $`H_{1\text{m}}(m) \gt P_{\text{lim}}^{\text{SELL}}(1 + \varepsilon_{\text{queue}})`$ (`25 bp` Kraken starter maker fee; `{0, 16, 25, 40} bp` fee sensitivity and `{0, 5, 15, 30} bp` queue-penetration sensitivity grids).
- Any unfilled residual at horizon expiry cancels and crosses immediately as a mandatory `80 bp` taker fallback at prevailing adverse market price.
- **Secondary Arms & Stress (`300` pre-registered cells: `286` verified + `9` prior-year excluded + `5` L2/HL blocked):**
- `O_S1_JUMP_BYPASS_ROUTER`: Immediately bypasses passive waiting to taker on `ORDER_URGENCY_BREAKOUT` whenever strictly causal trailing `1h` `5m`-Bipower jump ratio $`JR_{1\text{h}} = \max(RV_{1\text{h}} - BV_{1\text{h}}, 0) / \max(RV_{1\text{h}}, 10^{-12})`$ exceeds its strictly prior `90d` (`2,160h`) empirical `Q_0.90` threshold.
- `O_S2_BTC_P150_15M_MAKER` & `O_S3_ETH_P150_15M_MAKER`: Standalone `15m` breakout maker validation.
- `R6-O-0278`: Seeded (`seed = 20261224`) `50%` Monte Carlo random passive fill-miss haircut forcing half of all qualifying passive fills into `80 bp` taker fallback.

## 3. Mathematical Formulation

### 3.1 Stage-0 Cross-Sleeve Netting Conservation Identity

For asset $`a \in \{\text{BTC}, \text{ETH}\}`$ with individual sleeve signed notional deltas $`\{\Delta N_{s,a}\}_{s \in \mathcal{S}_a}`$:

```math
N_{\text{gross}, a} = \sum_{s \in \mathcal{S}_a} |\Delta N_{s,a}|, \qquad N_{\text{net}, a} = \left|\sum_{s \in \mathcal{S}_a} \Delta N_{s,a}\right|, \qquad N_{\text{elim}, a} = N_{\text{gross}, a} - N_{\text{net}, a} \ge 0 \tag{1}
```

### 3.2 Horizon-Scaled Limit Offset & Strict Pass-Through Fill Physics

```math
\Delta_{\text{off}}(T_{\text{hor}}) = \operatorname{clip}\!\left(\kappa_{\text{CJ}}\,\hat{\sigma}_{1\text{m}, 60}\sqrt{T_{\text{hor},\min}},\; 0.0002,\; 0.0040\right), \qquad \kappa_{\text{CJ}} = 0.25 \tag{2}
```

```math
\text{Fill}^{\text{BUY}}(m) \iff L_{1\text{m}}(m) < P_{\text{lim}}^{\text{BUY}}\,(1 - \varepsilon_{\text{queue}}), \qquad \text{Fill}^{\text{SELL}}(m) \iff H_{1\text{m}}(m) > P_{\text{lim}}^{\text{SELL}}\,(1 + \varepsilon_{\text{queue}}) \tag{3}
```

with $`\varepsilon_{\text{queue}} = 5\text{ bp} = 0.0005`$ (primary), $`T_{\text{hor}} = 60\text{ min}`$ (`SCHEDULED`), $`T_{\text{hor}} = 15\text{ min}`$ (`BREAKOUT`), and $`T_{\text{hor}} = 0\text{ min}`$ (`PROTECTIVE_STOP`).

### 3.3 Causal Trailing `1h` `5m`-Bipower Jump-Ratio Bypass (`O_S1`)

```math
BV_{1\text{h}} = \frac{\pi}{2}\frac{M_{\text{obs}}}{M_{\text{pairs}}} \sum_{\text{adj}} |r_{5\text{m}, j}|\,|r_{5\text{m}, j-1}|, \qquad JR_{1\text{h}} = \frac{\max(RV_{1\text{h}} - BV_{1\text{h}}, 0)}{\max(RV_{1\text{h}}, 10^{-12})} \tag{4}
```

```math
\text{BypassToTaker}(t) \iff (\text{urgency} = \text{BREAKOUT}) \;\land\; \left(JR_{1\text{h}}(t) > Q_{0.90}\!\left(\{JR_{1\text{h}}(u) : t - 2160\text{h} \le u < t\}\right)\right) \tag{5}
```

### 3.4 Exact `exact-zero`-Residual 4-Stage Telescoping Attribution

Across the four pure-`Decimal` counterfactuals ($`W_0`$ 100% taker $`\to`$ $`W_1`$ maker fee on filled orders $`\to`$ $`W_2`$ + limit price improvement $`\to`$ $`W_3`$ actual maker + fallback drift):

```math
W_3 - W_0 \equiv \underbrace{(W_1 - W_0)}_{\text{maker\_fee\_saved\_usd}} + \underbrace{(W_2 - W_1)}_{\text{price\_improvement\_usd}} - \underbrace{(W_2 - W_3)}_{\text{fallback\_adverse\_drag\_usd}} \tag{6}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`N_{\text{gross}, a}, N_{\text{net}, a}, N_{\text{elim}, a}`$ | Gross intended, net external, and internally eliminated cross-sleeve notional |
| $`\hat{\sigma}_{1\text{m}, 60}, \kappa_{\text{CJ}}`$ | Trailing 60-minute `1m` return volatility and Cartea–Jaimungal multiplier (`0.25`) |
| $`T_{\text{hor},\min}, \varepsilon_{\text{queue}}`$ | Urgency-tiered resting window (`60m` / `15m` / `0m`) and strict pass-through penetration (`5 bp`) |
| $`JR_{1\text{h}}, Q_{0.90}`$ | Trailing `1h` `5m`-Bipower jump ratio and strictly prior 90-day 90th-percentile threshold |
| $`W_0, W_1, W_2, W_3`$ | Exact 4-stage Decimal counterfactual terminal equities (`-4.55e-13` USD residual) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) on formal IUT vs frictionless 40 bp taker (p_IUT = 1.0000, p_Holm = 1.0000, 5.51% > 5.00% prior-year exposure mismatch) — Verified Breakthrough R6_DISC_3: 77,785.30 (CER_5 = +18.15%, 35.90% DD, 54.05% passive fill), beat 80 bp netted taker by +2,966.78 (p_30d = 0.0001, exact-zero residual) & survived 50% MC fill-miss; standalone 15m breakout maker beat 80 bp taker on BTC P150 & frozen ETH P150
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Avellaneda, M., & Stoikov, S. (2008).** *High-Frequency Trading in a Limit Order Book.* Quantitative Finance, 8(3), 217–224 (`AS-2008-LOB`, DOI: `10.1080/14697680701381228`).
2. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Mathematics and Financial Economics, 10(3), 339–364 (`CJ-2016-EXEC`, DOI: `10.1007/s11579-016-0162-z`).
3. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quantitative Finance, 17(1), 21–39 (`CK-2017-LOB`, DOI: `10.1080/14697688.2016.1190030`).
4. **Barndorff-Nielsen, O. E., & Shephard, N. (2004).** *Power and Bipower Variation with Stochastic Volatility and Jumps.* Journal of Financial Econometrics, 2(1), 1–37 (`BNS-2004-BPV`, DOI: `10.1093/jjfinec/nbh001`).
5. **Scaillet, O., Treccani, A., & Trevisan, C. (2018/2020).** *High-Frequency Jump Analysis of the Bitcoin Market.* Journal of Financial Econometrics, 18(2), 209–232 (`R668-0071`, DOI: `10.1093/jjfinec/nby013`).
6. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio.* Journal of Portfolio Management, 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
7. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
8. **Cartea, Á., Jaimungal, S., & Penalva, J. (2015).** *Algorithmic and High-Frequency Trading.* Cambridge University Press (Ch. 6 & 10). DOI: `10.1017/CBO9781107706712`.
9. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* Journal of the American Statistical Association, 89(428), 1303–1313. DOI: `10.1080/01621459.1994.10476870`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026tiphys,
  author      = {{Black Candle Research}},
  title       = {Tiphys: Round 6 Family O — Signal-Urgency-Aware Hybrid 15m / 60m Post-Only Maker / Taker Execution Router},
  institution = {Black Candle Research},
  number      = {BCR-WP-119},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round6-o-urgency-hybrid-maker-router/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-118 Brontes](./round6-n-own-5m-bipower-gas-evt-sizer.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-120 Zetes →](./round6-p-velocity-skorokhod-corridor-trend.md)
