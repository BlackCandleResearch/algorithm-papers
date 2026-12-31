[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Lynceus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bc-668-five-portfolios/)

# BCR-WP-040 · Lynceus

**Black Candle #668 Five-Portfolio Derivatives-Conditioned Sizing Suite**

*Lynceus — The Five-Factor Derivatives Lookout*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-040` |
| **Designation** | **Lynceus** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 4h UTC Kraken spot entries (+6m decision, +7m expiry) + 8h UTC Binance BTCUSDT spot/USD-M context |
| **Universe** | BTC/USD Kraken spot execution conditioned on public Binance BTCUSDT spot + USD-M perp features |
| **Formal Equations** | 5 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Lynceus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bc-668-five-portfolios/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

The Black Candle #668 suite runs five independent `standardized notional` simulated BTC/USD spot portfolios sharing an identical 4-hour P150 Donchian breakout backbone (`150`-high entry, `75`-low exit, `2×` Wilder `ATR14` stop) while testing whether public Binance BTCUSDT spot/perpetual derivatives features improve entry sizing relative to the `RV60` reference. Each challenger halves the `RV60` proposed entry budget when its crowding/overheating trigger fires, and skips entry (`abstain`) if its required 8h context is unavailable — while **exits and protective stops never depend on derivatives data**.

## 2. Algorithm Specification

- **Shared 4h Kraken Backbone :**
- **Entry trigger:** Completed 4h close $`\gt \max(\text{prior } 150 \text{ highs})`$ (requires `181`–`500` contiguous post-`2026-10-01` 4h bars). Entry fills on first valid quote `>= 6 min` and `<= 7 min` after boundary with spread `<= 8 bps`.
- **Ordinary exit:** Completed 4h close $`\lt \min(\text{prior } 75 \text{ lows})`$ (`pending_exit_ts` persists across outages; fills after 6m delay).
- **Protective stop:** Observed bid $`\le P_{\text{fill}} - 2.0\cdot\text{ATR}_{14,4\text{h}}`$ (`0ms` priority over ordinary exit and entry).
- **Five Portfolios (`IDS = ("rv60", "flow", "positioning", "carry", "intelligence")`):**
- **`rv60` (Reference):** $`w_{\text{ref}} = \text{bp}(0.20 / (\operatorname{sampleSD}_{60}(r)\sqrt{2191.5}))`$.
- **`flow` (`M1`):** Halves $`w_{\text{ref}}`$ when perp taker-flow z-score minus spot taker-flow z-score $`\gt 1.0`$ (standardized over prior 21 8h intervals using population SD).
- **`positioning` (`M2`):** Halves $`w_{\text{ref}}`$ when both 8h spot close return $`\gt 0`$ AND 8h base-BTC open interest change $`\gt 0`$.
- **`carry` (`M3`):** Halves $`w_{\text{ref}}`$ when settled 8h funding rate $`\gt 0`$ AND closing mark/index basis $`\gt 0`$.
- **`intelligence`:** Halves $`w_{\text{ref}}`$ when $`\ge 2`$ of the 3 factors (`flow`, `positioning`, `carry`) vote `halve` AND all 3 inputs are non-missing.

## 3. Mathematical Formulation

**Reference `RV60` Size (Kraken 4h BTC/USD):**

```math
R_{60,t} = \sqrt{2191.5} \cdot \operatorname{sampleSD}_{60}(r), \qquad w_{\text{ref},t} = \frac{\left\lfloor 10{,}000 \cdot \operatorname{clip}\!\left(\frac{0.20}{R_{60,t}},\, 0.01,\, 1.00\right)\right\rfloor}{10{,}000} \tag{1}
```

**8h Binance Derivatives Features (`M1`, `M2`, `M3`):**

```math
f_m = \frac{\text{buy\_btc}_m - \text{sell\_btc}_m}{\text{buy\_btc}_m + \text{sell\_btc}_m} \quad (m \in \{\text{spot}, \text{perp}\}), \qquad z_m = \frac{f_{m,t} - \mu_{21}(f_m)}{\operatorname{pSD}_{21}(f_m)} \tag{2}
```

```math
V_{\text{flow}} = \mathbf{1}\{z_{\text{perp}} - z_{\text{spot}} > 1\}, \qquad V_{\text{pos}} = \mathbf{1}\!\left\{\frac{C_{\text{spot},t}}{C_{\text{spot},t-1}} - 1 > 0 \;\land\; \text{OI}_t - \text{OI}_{t-1} > 0\right\} \tag{3}
```

```math
V_{\text{carry}} = \mathbf{1}\!\left\{\text{funding}_t > 0 \;\land\; \frac{P_{\text{mark},t}}{P_{\text{index},t}} - 1 > 0\right\}, \qquad V_{\text{intel}} = \mathbf{1}\{V_{\text{flow}} + V_{\text{pos}} + V_{\text{carry}} \ge 2\} \tag{4}
```

**Portfolio Target Size:**

```math
w_{k,t} = \begin{cases} w_{\text{ref},t} & k = \text{rv60} \\ w_{\text{ref},t} \cdot \bigl(1 - 0.5\,V_{k,t}\bigr) & k \in \{\text{flow}, \text{positioning}, \text{carry}, \text{intelligence}\} \text{ (skip if required track missing)} \end{cases} \tag{5}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`f_m, z_m`$ | Aggressor-signed 8h BTC volume imbalance and 21-interval trailing z-score for spot/perp |
| $`\text{OI}_t`$ | Unsigned base-BTC perpetual open interest at the 8h boundary |
| $`\text{funding}_t, P_{\text{mark}}/P_{\text{index}} - 1`$ | Settled 8h perpetual funding rate at interval start and closing mark-index basis |
| $`V_k`$ | Binary crowding/overheating halve vote for factor $`k`$ |

## 5. Governance & Research Firewall

- **Status:** Isolated 5-account forward paper comparison (LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** He, Manela, Ross & von Wachter — *Fundamentals of Perpetual Futures*
2. **In-Repo PDF:** Ackerer, Hugonnier & Jermann (2024) — *Perpetual Futures Pricing*
3. **In-Repo PDF:** Moreira & Muir (2017) — *Volatility-Managed Portfolios*
4. **In-Repo Bot Doc / Report:** Black Candle #668 Paper Experiment Spec
5. **External Citation:** Ackerer, D., Hugonnier, J., & Jermann, U. (2024). Perpetual futures pricing. *Finance and Stochastics* / SSRN Working Paper (in-repo PDF linked above).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026lynceus,
  author      = {{Black Candle Research}},
  title       = {Lynceus: Black Candle #668 Five-Portfolio Derivatives-Conditioned Sizing Suite},
  institution = {Black Candle Research},
  number      = {BCR-WP-040},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bc-668-five-portfolios/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-039 Orpheus](../03-tailored-v2-and-bc-strategies/tan-5m-v2.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-041 Hecate →](./ds-rvt-v1-v2-v3.md)
