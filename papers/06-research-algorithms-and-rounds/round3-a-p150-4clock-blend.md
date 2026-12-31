[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Chronos.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round3-a-p150-4clock-blend/)

# BCR-WP-103 · Chronos

**Round 3 Family A — P150 Four-Clock Phase Blend**

*Chronos — The Four-Offset Clock-Blending Engine*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-103` |
| **Designation** | **Chronos** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | 4 shifted 4-hour UTC candle grids: phase k \in \0, 1, 2, 3\ closing at (k, k+4, k+8, k+12, k+16, k+20) UTC |
| **Universe** | BTC/USD (primary exploratory) and ETH/USD (frozen replication), spot long-only |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Chronos.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round3-a-p150-4clock-blend/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Standard 4-hour cryptocurrency bars close at `00, 04, 08, 12, 16, 20 UTC` strictly by exchange convention. Because the retained flagship strategy `p150_rv60_canonical` triggers breakouts when a 4-hour close exceeds the prior 150-bar high (`prior_hi`), shifting candle boundaries by `+1h`, `+2h`, or `+3h` produces four distinct bar grids over the exact same underlying 1-minute tape.

Round 3 Family A asked two questions:

1. **Timing-Luck Audit:** How wide is the terminal-wealth dispersion of `p150_rv60_canonical` across the four shifted 4-hour clocks (`+0h`, `+1h`, `+2h`, `+3h`), and why does the reconstructed `+0h` clock (`Recon 0`) differ from the exchange-native 4h feed (`Native 0`)?
2. **Ensemble Test (`A_BLEND_4X2500`):** Does splitting `standardized notional` equally across four independent `standardized notional` phase books ($`W = W_0 + W_1 + W_2 + W_3`$) materially raise `CER_5` and compress 1-minute max drawdown relative to Native P150 after `80 bp/side` and stress costs?

*(A single-wallet hourly variant consulting each completed 4h phase every hour was subsequently tested in the Round 4 Pilot as `hourly` — see round4-pilot-14-weekly-intraday-rules.)*

## 2. Algorithm Specification

- **Shifted 4-Hour Clock Construction :**
- Aggregate strictly causal 1-minute OHLCV candles into four 4-hour grids indexed by hour offset $`k \in \{0, 1, 2, 3\}`$: bar $`b`$ on phase $`k`$ covers `[t_close - 14400s, t_close)` where `(t_close // 3600) % 4 == k`.
- Apply the exact `p150_rv60_canonical` indicator pipeline (`compute_p150_ready_mask`, 150-bar prior high/low channel, `RV60` annualized volatility sizing, `ATR14` stop rules) independently on each phase grid $`k`$.
- **Independent 4-Book Portfolio (`A_BLEND_4X2500`):**
- Allocate `standardized notional` initial capital to each phase $`k \in \{0, 1, 2, 3\}`$ with **zero cross-book rebalancing** (preventing the winner-dilution effect discovered in Round 2 Family E).
- Total portfolio equity at every timestamp $`t`$ is the exact sum of the four books' liquidation values.
- **Comparators & Controls:**
- `Native 0`: Standard exchange-native 4h candle feed (`00/04/08/12/16/20 UTC`).
- `Recon 0`: `+0h` phase reconstructed cleanly from 1-minute candles (differs from `Native 0` solely because exchange-native 4h candles contain `12` partial-bar exchange-maintenance resets that reset `tail_len` in `Native 0`).
- Individual shifted phases `+1h`, `+2h`, `+3h`.
- **Execution & Cost Model:**
- Causal `4h/1m` spot simulator (`COST_80_BPS`, `COST_PAPER_80_2_2`, `COST_STRESS`), `standardized notional` aggregate starting equity (`4 × standardized notional`), strictly `< 2025-01-01T00:00:00Z`.

## 3. Mathematical Formulation

### 3.1 Phase-Shifted 4-Hour OHLCV Aggregation

For phase offset $`k \in \{0, 1, 2, 3\}`$ and bar close timestamp $`t_c \equiv 3600k \pmod{14{,}400}`$, let $`\mathcal{M}_k(t_c)`$ be the 240 one-minute bars in $`[t_c - 14{,}400,\; t_c)`$:

```math
O_k(t_c) = O_{1\text{m}}(\min \mathcal{M}_k), \quad H_k(t_c) = \max_{m \in \mathcal{M}_k} H_{1\text{m}}(m), \quad L_k(t_c) = \min_{m \in \mathcal{M}_k} L_{1\text{m}}(m), \quad C_k(t_c) = C_{1\text{m}}(\max \mathcal{M}_k) \tag{1}
```

### 3.2 Four-Book Wealth & Return Composition

Let $`W_k(t)`$ be the liquidation equity of independent `standardized notional` book $`k`$ at timestamp $`t`$ ($`W_k(t_{\text{start}}) = \`$2{,}500$). The composite blend equity is:

```math
W(t) = W_0(t) + W_1(t) + W_2(t) + W_3(t) \tag{2}
```

with daily liquidation return $`R_d = W(t_d) / W(t_{d-1}) - 1`$ and certainty-equivalent return:

```math
\text{CER}_5 = 365.25 \left(\bar{R} - \frac{5}{2} s_R^2\right) \tag{3}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`k \in \{0, 1, 2, 3\}`$ | UTC hourly offset defining the 4-hour candle phase grid |
| $`\mathcal{M}_k(t_c)`$ | Set of 1-minute bars belonging to phase-$`k`$ 4-hour bar closing at $`t_c`$ |
| $`W_k(t)`$ | Liquidation equity (USD) of phase-$`k`$ independent `standardized notional` book at time $`t`$ |
| $`W(t)`$ | Aggregate 4-clock blend portfolio equity (USD) |
| $`\text{CER}_5`$ | Annualized daily certainty-equivalent return at $`\gamma = 5`$ |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — BTC ΔCER_5 = +0.901 pp was insignificant (p_30d = 0.3597, p_Holm = 0.6000), reversed to -0.091 pp under COST_STRESS, trailed reconstructed +0h (Recon 0) by standardized notional, and lost on ETH
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015).** *The Probability of Backtest Overfitting.* Journal of Computational Finance, 20(4), 39–69 (`R668-0002`).
2. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107.
3. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* Econometric Reviews, 23(1), 53–70 (`R668-0006`).
4. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`).
5. **Hoffstein, C., Sibears, J., & Faber, N. (2019).** *Rebalance Timing Luck: The (Dumb) Luck of Smart Beta.* Newfound Research Whitepaper.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026chronos,
  author      = {{Black Candle Research}},
  title       = {Chronos: Round 3 Family A — P150 Four-Clock Phase Blend},
  institution = {Black Candle Research},
  number      = {BCR-WP-103},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round3-a-p150-4clock-blend/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-102 Phaethon](./round2-f-kronos-latency-path-variation.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-104 Morpheus →](./round4-a-weekly-bocpd.md)
