[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Cerberus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/kronos-downside-gate/)

# BCR-WP-042 · Cerberus

**Kronos Downside Gate (Buy-Only Probabilistic Entry Veto / Half-Size Overlay)**

*Cerberus — The Entry-Only Downside Gatekeeper*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-042` |
| **Designation** | **Cerberus** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 4h UTC completed BTC/USD candles (128, 256, or 512 bar context; +300s ingress release deadline) |
| **Universe** | BTC/USD 4h context (applied as buy-only gate across BTC strategies and 6-asset Bellman BTC risk signal) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Cerberus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/kronos-downside-gate/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

The Kronos Downside Gate is a buy-only probabilistic risk filter consuming 10 sampled 6-bar (`24h`) forward price trajectories from a frozen local Kronos time-series foundation model (`model_identity = bab362a2...`, context length `128`, `256`, or `512` 4h candles). Whenever a parent strategy proposes opening or increasing a long position, the gate counts how many of the 10 sampled 6th-step terminal closes fall at least `-2.0%` below the current close $`C_t`$. If $`k \ge 2`$, the gate issues either a full `veto` (`0×`) or `half`-size (`0.5×`) reduction on the proposed buy. **Crucially, Kronos never suppresses ordinary exits, trims, or protective stops, and has no path into the live broker.**

## 2. Algorithm Specification

- **Context & Timing Contract (`paper/`):**
- Strict contiguous 4h completed Kraken BTC/USD candles (`128` bars in `wic.kronos.native-55-20.entry-v1`; `128`, `256`, or `512` across the 16 Strategy Lab variants in `kronos-variants.json`).
- Request published at bar close `origin`; forecast verdict must arrive within `RELEASE_SECONDS = 300s` (`+10s` receipt commit grace). Missing or invalid forecasts fail-closed (`kronos_forecast_missing` / `kronos_forecast_invalid`) on matched arms.
- Shared immutable coverage record (`kronos_entry_coverage`) freezes one verdict per origin across paired `gated` vs `passthrough` sessions (`PAIRS`), ensuring zero lookahead and exact restart reproducibility.
- **Trigger Rule:** Across $`J = 10`$ sampled trajectories, count $`k = \sum_{j=1}^{10} \mathbf{1}\{\hat{C}_j(t+6) \le 0.98\,C_t\}`$. Trigger fires iff $`k \ge 2`$.
- `veto` policy (`14` of `16` Lab variants + `wic.kronos.native-55-20.entry-v1`): block proposed buy (`0×`).
- `half` policy (`Bellman Wedge Multi-Asset (BTC leg) -Kronos`, `DS-RVT V2 -Kronos`): halve proposed buy size (`0.5×`).
- **Exit Immunity:** `release_buy` applies strictly to `disposition == "entry"` while `btc_units == 0` (or buy increases in Lab); ordinary sells and protective stops execute unconditionally.

## 3. Mathematical Formulation

Given the trailing $`L \in \{128, 256, 512\}`$ contiguous completed `4h` OHLCV candles ending at close $`C_t`$, draw $`J = 10`$ stochastic 6-step (`24h`) forecast paths $`\{\hat{C}_j(t+6)\}_{j=1}^{10}`$ from the frozen Kronos checkpoint:

**Downside Hit Count & Trigger Indicator:**

```math
k_t = \sum_{j=1}^{10} \mathbf{1}\!\left\{\hat{C}_j(t+6) \le 0.98\,C_t\right\}, \qquad \text{Trigger}_t = \mathbf{1}\{k_t \ge 2\} \tag{1}
```

**Buy-Only Size Multiplier $`m_{\text{Kronos},t}`$ (never applied to sells/stops):**

```math
m_{\text{Kronos},t} = \begin{cases} 0 & \text{if } \text{Trigger}_t = 1 \text{ and policy} = \text{veto} \\ 0.5 & \text{if } \text{Trigger}_t = 1 \text{ and policy} = \text{half} \\ 1 & \text{otherwise} \end{cases} \tag{2}
```

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`L`$ | Input context window length in completed `4h` candles (`128`, `256`, or `512`) |
| $`\hat{C}_j(t+6)`$ | Terminal close of sampled forecast path $`j \in \{1,\dots,10\}`$ at horizon `+6` bars (`24h`) |
| $`k_t`$ | Number of sampled paths predicting a $`\ge 2\%`$ 24h drop (veto/half threshold $`k_t \ge 2`$) |
| $`m_{\text{Kronos},t}`$ | Buy-only multiplier applied strictly to proposed exposure increases |

## 5. Governance & Research Firewall

- **Status:** Falsified for production promotion (AUC ~ 0.50, 0/20 fold survival in PR #662; hurt 3/3 BTC-only presets in kronos667); kept strictly isolated in Strategy Lab / matched-pair paper observation (LIVE_ENABLED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Goutte & Le (2023) — *Deep Learning and Technical Analysis in Cryptocurrency Market*
2. **In-Repo PDF:** Sullivan, Timmermann & White (1999) — *Data-Snooping, Technical Trading Rule Performance, and the Bootstrap*
3. **In-Repo Bot Doc / Report:** Kronos #667 Paired Preset Evaluation (`research/rotation-trials/kronos667/`)
4. **In-Repo Bot Doc / Report:** Kronos Lab & WIC Handoff
5. **External Citation:** Shi, Y., et al. (2025). Kronos: A Foundation Model for the Language of Financial Markets (local offline GPU checkpoint evaluated solely as a buy-only risk filter; weights are never committed to git).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026cerberus,
  author      = {{Black Candle Research}},
  title       = {Cerberus: Kronos Downside Gate (Buy-Only Probabilistic Entry Veto / Half-Size Overlay)},
  institution = {Black Candle Research},
  number      = {BCR-WP-042},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/kronos-downside-gate/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-041 Hecate](./ds-rvt-v1-v2-v3.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-043 Iris →](./rot-bollinger-1h.md)
