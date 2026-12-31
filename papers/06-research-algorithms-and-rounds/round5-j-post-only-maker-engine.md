[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Glaucus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round5-j-post-only-maker-engine/)

# BCR-WP-114 · Glaucus

**Round 5 Family J — Conservative 1m Post-Only Maker Execution Engine**

*Glaucus — The Patient Post-Only Maker Fisherman*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-114` |
| **Designation** | **Glaucus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4-hour P150 signals executed via conservative 1-minute post-only passive limit window + mandatory taker fallback |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), 1-minute OHLCV execution tape |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Glaucus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round5-j-post-only-maker-engine/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Across Rounds 1–4, crossing Kraken's order book as a retail starter taker (`80 bp` one-way = `160 bp` round-trip under `COST_80_BPS`) was the single largest structural drag on strategy compounding. Naive backtests that simply swap `80 bp` for `25 bp` maker fees suffer severe optimism bias because passive limit orders placed on breakout signals get filled disproportionately when breakouts **fail** (adverse selection) and get left behind when strong breakouts **run away** (missed-fill chase cost).

Round 5 Family J built a **strictly conservative, zero-optimism 1-minute post-only maker simulator** with strict pass-through fill physics (touching the limit price does **not** fill; the 1m bar must strictly trade through $`P_{\text{lim}}`$) and a mandatory taker fallback at horizon expiry, coupled with an exact **`exact-zero`-residual 4-stage telescoping dollar attribution**:

> *Does replacing `80 bp` taker market orders with Cartea–Jaimungal volatility-scaled `25 bp` post-only limit orders (plus mandatory `80 bp` taker fallback on unfilled orders) improve Native P150's net `CER_5` and terminal wealth — and how does adverse selection on momentum breakouts (`J_P1`) compare with passive rebalances on smooth weekly allocation (`J_S1`)?*

## 2. Algorithm Specification

- **Causal Placement Clock & Cartea–Jaimungal Volatility-Scaled Limit Offset:**
- At decision release $`t_{\text{rel}}`$, compute causal 60-minute realized 1m return volatility $`\hat{\sigma}_{1\text{m},60}`$ from strictly prior adjacent 1m returns.
- Set passive offset $`\Delta_{\text{off}} = \operatorname{clip}(\kappa_{\text{CJ}}\,\hat{\sigma}_{1\text{m},60}\sqrt{T_{\text{hor},\min}},\; 2.0\text{ bp},\; 40.0\text{ bp})`$.
- Place passive post-only limit price strictly behind reference price $`P_{\text{ref}}`$: $`P_{\text{lim}}^{\text{BUY}} = \operatorname{floor\_tick}(P_{\text{ref}}(1 - \Delta_{\text{off}}))`$ and $`P_{\text{lim}}^{\text{SELL}} = \operatorname{ceil\_tick}(P_{\text{ref}}(1 + \Delta_{\text{off}}))`$.
- **Conservative 1-Minute Strict Pass-Through Fill Physics:**
- During the resting window $`[t_{\text{rel}}, t_{\text{rel}} + T_{\text{hor}}]`$, a resting BUY fills **only** if a subsequent 1m candle trades strictly below $`P_{\text{lim}}^{\text{BUY}}`$ (`low_1m < P_lim`); a resting SELL fills **only** if `high_1m > P_lim`.
- Resting fills execute strictly at $`P_{\text{lim}}`$ (zero price improvement beyond $`P_{\text{lim}}`$) paying Kraken starter maker fee (`25 bp` primary; `{0, 16, 25, 40} bp` fee-tier sensitivity grid).
- Any order still unfilled at $`t_{\text{rel}} + T_{\text{hor}}`$ is canceled and executed immediately as a **mandatory `80 bp` taker fallback** at the then-prevailing adverse price.
- Continuous 1m `2 × ATR14` protective stops remain 100% urgent taker orders (never risked on passive resting limits).
- **Exact 4-Stage Telescoping Attribution (`exact-zero` Residual):**
- Runs 4 full Decimal simulations ($`S_0`$: 100% Taker; $`S_1`$: Maker fee only on passively filled decisions at taker price; $`S_2`$: Maker fee + limit price improvement without fallback drift; $`S_3`$: Actual Maker + Adverse Fallback) to decompose total dollar delta exactly.
- **Comparators & Diagnostic Sleeve (`314` cells):**
- Primary claim (`R5-J-0021`): `J_P1_MAKER_P150` vs `J_CTRL_TAKER_P150_80BP`.
- Secondary diagnostic: `J_S1` applying the exact same conservative maker engine to the non-urgent weekly linear drift rule (`#45` `tangent`).

## 3. Mathematical Formulation

### 3.1 Cartea–Jaimungal Volatility-Scaled Post-Only Limit Price

```math
\hat{\sigma}_{1\text{m},60} = \operatorname{std}\!\left(r_{1\text{m},\text{adj}},\; \text{ddof}=1\right), \qquad \Delta_{\text{off}} = \operatorname{clip}\!\left(\kappa_{\text{CJ}}\,\hat{\sigma}_{1\text{m},60}\sqrt{T_{\text{hor},\min}},\; 0.0002,\; 0.0040\right) \tag{1}
```

```math
P_{\text{lim}}^{\text{BUY}} = \operatorname{floor\_tick}\!\left(P_{\text{ref}}(1 - \Delta_{\text{off}})\right) < P_{\text{ref}}, \qquad P_{\text{lim}}^{\text{SELL}} = \operatorname{ceil\_tick}\!\left(P_{\text{ref}}(1 + \Delta_{\text{off}})\right) > P_{\text{ref}} \tag{2}
```

### 3.2 Strict Pass-Through Execution Rule

```math
\text{PassiveFill}^{\text{BUY}}(m) \iff L_{1\text{m}}(m) < P_{\text{lim}}^{\text{BUY}}, \qquad \text{PassiveFill}^{\text{SELL}}(m) \iff H_{1\text{m}}(m) > P_{\text{lim}}^{\text{SELL}} \tag{3}
```

### 3.3 Exact 4-Stage Telescoping Dollar Attribution Identity

Let $`W_0, W_1, W_2, W_3`$ denote terminal liquidation equity of the four exact Decimal counterfactuals ($`S_0 \to S_3`$):

```math
W_3 - W_0 \equiv \underbrace{(W_1 - W_0)}_{\text{maker\_fee\_saved\_usd}} + \underbrace{(W_2 - W_1)}_{\text{price\_improvement\_usd}} - \underbrace{(W_2 - W_3)}_{\text{adverse\_selection\_missed\_fill\_usd}} \tag{4}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`\hat{\sigma}_{1\text{m},60}`$ | Causal 60-minute 1-minute return volatility at order release |
| $`T_{\text{hor},\min}, \kappa_{\text{CJ}}`$ | Passive limit resting horizon (minutes) and Cartea–Jaimungal offset multiplier |
| $`\Delta_{\text{off}} \in [2\text{ bp}, 40\text{ bp}]`$ | Fractional passive limit offset behind reference price $`P_{\text{ref}}`$ |
| $`P_{\text{lim}}^{\text{BUY}}, P_{\text{lim}}^{\text{SELL}}`$ | Tick-rounded post-only resting limit price |
| $`W_0, W_1, W_2, W_3`$ | Exact 4-stage counterfactual terminal equities (`exact-zero` residual identity) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) on primary 60m breakout claim — 87,895.12 (CER_5 = +15.27%, 1m DD 38.22%, COST_STRESS81,105.84 / +13.94%, 78.57% passive fill rate) underperformed vs 80 bp Taker P150 (standardized notional, p_IUT (30d/60d/90d) = 0.5379 / 0.5315 / 0.5256, p_Holm (M=6) = 1.0000, p_RW = 0.4185 / 0.4051 stud; Obj-1/Obj-2 = FAIL/FAIL): standardized notional fee saved + standardized notional price improvement wiped out by -15,852.96 adverse-selection chase drag; verified discovery R5_DISC_2: 15m breakout fallback reached98,254.49 (+9,717.76), scheduled weekly J_S1 won +3,512.60 (p_30d = 0.0001), frozen ETH P150 won standardized notional
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Avellaneda, M., & Stoikov, S. (2008).** *High-Frequency Trading in a Limit Order Book.* Quantitative Finance, 8(3), 217–224.
2. **Cartea, Á., & Jaimungal, S. (2016).** *Incorporating Order-Flow into Optimal Execution.* Mathematics and Financial Economics, 10(3), 339–364.
3. **Cont, R., & Kukanov, A. (2017).** *Optimal Order Placement in Limit Order Markets.* Quantitative Finance, 17(1), 21–39.
4. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
5. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107.
6. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
7. **Cartea, Á., Jaimungal, S., & Penalva, J. (2015).** *Algorithmic and High-Frequency Trading.* Cambridge University Press (explicitly logged `MISSING_LOCAL_FILE` in Round 5). DOI: `10.1017/CBO9781107706712`.
8. **Glosten, L. R., & Milgrom, P. R. (1985).** *Bid, Ask and Transaction Prices in a Specialist Market with Heterogeneously Informed Traders.* Journal of Financial Economics, 14(1), 71–100. DOI: `10.1016/0304-405X(85)90044-3`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026glaucus,
  author      = {{Black Candle Research}},
  title       = {Glaucus: Round 5 Family J — Conservative 1m Post-Only Maker Execution Engine},
  institution = {Black Candle Research},
  number      = {BCR-WP-114},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round5-j-post-only-maker-engine/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-113 Tisiphone](./round5-i-bivariate-hawkes-crash-throttle.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-115 Terpsichore →](./round5-k-multi-asset-btc-eth-rotation.md)
