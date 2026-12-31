[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Mnemosyne.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/v1-legacy-shortlist-baselines/)

# BCR-WP-051 · Mnemosyne

**V1 Legacy Shortlist, Daily Research & Multi-Venue Control Baselines (Immutable R40 Live Controls)**

*Mnemosyne — The Immutable Archive of V1 Baselines*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-051` |
| **Designation** | **Mnemosyne** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | Native clocks: 5m (tan), 15m (hudson), 4h (obv, corbet, donat, family controls), 1d 00:00->04:00 UTC (ar, sma100, fixed-allocation, net-pnl, lazybear) |
| **Universe** | BTC/USD and ETH/USD spot across Primary + 3 comparison venues (65 historical V1 paper accounts = 14 passive controls + 51 active V1 accounts) |
| **Formal Equations** | 1 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Mnemosyne.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/v1-legacy-shortlist-baselines/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

This dossier documents and preserves the exact **immutable V1 control baseline implementations** running across the recorded R40 WIC control accounts (`65` accounts = `14` Primary + `51` Multi-Venue Comparison). Under Black Candle's V1 Immutability Mandate, none of these V1 strategies may ever be modified in place; they serve as the uncontaminated historical and forward benchmark against which every Phase 3 `<slug>_v2` upgrade (Category 03) is measured.

## 2. Algorithm Specification

- **Three V1 Implementation Modules:**
- **`paper/` (3 PDF Shortlist Rules):**
- `hudson` (`15m`): 5 consecutive closes `> 1.01 × max_200(C)` entry, `< 0.99 × min_200(C)` exit (`hudson_step`, `hudson_checkpoint`, `hudson_recover`).
- `tan` (`5m`): 4 consecutive drops `<= -0.5%` (`target=1`), 4 consecutive rises `>= +0.5%` (`target=0`), neutral otherwise.
- `obv` (`4h`): `30 * sum(OBV[-5:]) > sum(OBV[-150:])` binary target.
- **`paper/` + `daily_research_model.json` (4 Frozen `RU-CN` Daily Rules, SHA-256 `02ee9748...`):**
- `ar`: 10-step AR(1) projection (`a=0.00090813`, `b=-0.08505538`), enter `> log((1+f)/(1-f))`, exit `< 0`.
- `sma100`: `C > 1.02×SMA100` enter, `C < 0.98×SMA100` exit (`100%` binary).
- `fixed-allocation`: Constant target `w = 0.9141952670761717` (`0%` deadband, no `0%` exit).
- `net-pnl`: 5-feature lagged `sigmoid(3*tanh((3.206568 + β^T z)/3))` trapped in `[86.69%, 93.46%]` (`0%` deadband, no `0%` exit).
- ** (Multi-Venue Native Challengers):**
- `corbet-fma-10-50-band1-hold20` (`4h`): `SMA10 > 1.01×SMA50` pulse with 20-bar hold (allowed same-bar rollover).
- `donat-vpt200` (`4h`): 200-bar rolling `VPT` zero-cross (poisoned by `volume == 0`).
- `lazybear-sqzmom-3-2` (`1d`): Own-authored Python `["red","maroon","maroon","maroon"]` -> `["lime","green","green"]`.
- Family controls (`btc-range-reversion`, `eth-range-reversion`, `eth-mama-pullback`) with `daily_filter=False`.
- **Passive Controls (`14` accounts, Zero Exits Ever):** `control_cash_flat_v1` / `cash` (`100%` USD) and `control_costed_buy_and_hold_v1` / `hold` (single opening buy; never cloned to `_v2`).

## 3. Mathematical Formulation

**Frozen Daily Research Model (`daily_research_model.json`, SHA-256 `02ee9748...`):**

- **V1 `ar`:** $`u_0 = \ln(C_t / C_{t-1})`$, $`u_j = 0.00090813165 - 0.08505537911\,u_{j-1}`$, $`P_t = \sum_{j=1}^{10} u_j`$; binary target $`\mathbf{1}\{P_t \ge 0\}`$ when invested, $`\mathbf{1}\{P_t \gt \ln\frac{1+0.008}{1-0.008}\}`$ when flat.
- **V1 `sma100`:** binary target standardized notional $ if $`C_t \gt 1.02\,\text{SMA}_{100}`$, exact-zero$ if $`C_t \lt 0.98\,\text{SMA}_{100}`$, hold inside band.
- **V1 `fixed-allocation`:** $`w^*_t \equiv 0.9141952670761717`$.
- **V1 `net-pnl`:** $`w^*_t = \bigl(1 + \exp(-3\tanh((3.20656838 + \beta^\top \tilde{x}_{t-1})/3))\bigr)^{-1} \in [0.866941,\, 0.934581]`$.

**Post-Fee Spot Rebalance Quantity Solver (`PaperTargetSizing.size`):** For target fraction $`w`$, mark $`M`$, adverse fill price $`P`$, and taker fee $`f`$:

```math
q_{\text{buy}} = \min\!\left(\frac{\text{cash}}{P},\; \frac{w(\text{cash} + q M) - q M}{(1 - w)(1 - f)M + w P}\right), \qquad q_{\text{sell}} = \min\!\left(q,\; \frac{q M - w(\text{cash} + q M)}{(1 - w)M + w(1 - f)P}\right) \tag{1}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`P_t`$ | 10-step cumulative AR(1) log-return forecast |
| $`w^*_t`$ | Target BTC spot portfolio fraction (`0` or `1` for binary rules; continuous in `[0,1]` for fractional rules) |
| $`q_{\text{buy}}, q_{\text{sell}}`$ | Exact post-fee BTC order quantities accounting for Kraken buy-in-BTC / sell-in-USD fee assets |

## 5. Governance & Research Firewall

- **Status:** IMMUTABLE V1 CONTROL BASELINE (anchor.json SHA-256 7bcfff6d...; NEVER mutated in place — all upgrades live side-by-side in Category 03 as <slug>_v2; LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Hudson & Urquhart (2021) — *Technical Trading and Cryptocurrencies*
2. **In-Repo PDF:** Tan (2025) — *Optimal Bitcoin Trading Strategy Development Using Quantitative Methods*
3. **In-Repo PDF:** Donat (2017) — *Development and Examination of Trading Strategies Using Technical Analysis*
4. **In-Repo PDF:** Profitability of Technical Trading Rules in the Bitcoin Market (`reading-B03`)
5. **In-Repo PDF:** Gerritsen et al. (2020) — *Are Simple Technical Trading Rules Profitable in Bitcoin Markets?*
6. **In-Repo Bot Doc / Report:** V1 vs. V2 Tailored Exit Matrix (§0–§D)
7. **In-Repo Bot Doc / Report:** Target Replay #644
8. **In-Repo Bot Doc / Report:** Hudson Replay #644
9. **External Citation:** Corbet, S., Eraslan, V., Lucey, B., & Sensoy, A. (2019). The effectiveness of technical trading rules in cryptocurrency markets. *Finance Research Letters*, 31, 32–37.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026mnemosyne,
  author      = {{Black Candle Research}},
  title       = {Mnemosyne: V1 Legacy Shortlist, Daily Research \& Multi-Venue Control Baselines (Immutable R40 Live Controls)},
  institution = {Black Candle Research},
  number      = {BCR-WP-051},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/v1-legacy-shortlist-baselines/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-050 Cadmus](./study-552-composed-families.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-052 Argus →](../05-regime-detectors-and-mixes/00-orthogonal-regime-ensemble.md)
