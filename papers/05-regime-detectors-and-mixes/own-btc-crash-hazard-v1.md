[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Cassandra.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/own-btc-crash-hazard-v1/)

# BCR-WP-081 · Cassandra

**Own-BTC Purged Logistic Crash-Warning Hazard**

*Cassandra — The Purged BTC Crash-Hazard Prophetess*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-081` |
| **Designation** | **Cassandra** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h (mode = "fourhour_A", embargo 1 bar) or 1h (mode = "hourly_A", embargo 4 bars) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 3 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Cassandra.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/own-btc-crash-hazard-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`OwnBTCCrashHazard4h1h` implements Black Candle's empirically validated **purged own-BTC logistic crash hazard** (`fourhour_A` / `hourly_A`), which delivered `-13.20 pp` MaxDD reduction on `P150 RV60`. It scores BTC's own 1h, 4h, and 24h log returns plus 24h realized volatility standardized strictly on **embargoed prior history**, and fires a high-specificity crash alert when $`p_{\text{drop},t}`$ breaches its purged prior 99th percentile (`Q99`) during negative 4h momentum. It **hard-blocks noisy altcoin breadth inputs** (`R-37` falsified guardrail).

## 2. Algorithm Specification

### 2.1 Inputs

- Completed BTC `RegimeBar` (`close_ts`, `open`, `close`, `contiguous_prev`).
- Optional `r_1h`: 1-hour log return when running in `fourhour_A` mode (falls back to intrabar $`\ln(C_t / O_t)`$ if absent).
- **Hard-rejected kwarg**: Passing `altcoin_breadth_frac_falling` or `use_altcoin_breadth_on_btc=True` raises `ValueError` (enforcing `R-37 / btc-breadth-644`).

### 2.2 State Variables & Config Defaults (`OwnBTCCrashHazardConfig`)

- `_embargo_feat_queue` and `_embargo_prob_queue` (length `1` on `4h`, `4` on `1h`) feeding `_purged_feats` and `_purged_probs` (`maxlen = 720`).
- **Fixed logistic coefficients**: `beta_intercept = -3.20`, `beta_r1h = -0.95`, `beta_r4h = -1.15`, `beta_r24h = -0.65`, `beta_rv24h = +0.90`.
- **Cutoff**: `p_quantile_cutoff = 0.99`, `min_prior_probs = 30`.
- Gap (`contiguous_prev = False`) clears contiguous return and embargo queues.

### 2.3 Regime Outputs & Protective-Exit Priority

- **`CRASH` (`btc_hazard_fire_p99`)**: $`p_{\text{drop}} \ge \tau_{99}^{\text{prior}} \land r_{4\text{h}} \lt 0`$ $`\Rightarrow`$ `p = (0.04, 0.26, 0.06, 0.64)`, `exposure_cap = 0.50`.
- **`BEAR` (`btc_elevated_downside_warn`)**: Non-fire with $`p_{\text{drop}} \ge 0.75\tau_{99}^{\text{prior}} \land r_{24\text{h}} \lt 0`$ $`\Rightarrow`$ `p = (0.10, 0.52, 0.20, 0.18)`.
- **Calm**: `BULL` if $`r_{24\text{h}} \ge 0`$, else `RANGE`.
- **Protective-exit priority**: Directly triggers 50% shock trim in `MIX-01` / `MIX-07`, cash shield in `MIX-05`, and `1.75x` ATR stop tightening.

## 3. Mathematical Formulation

Feature vector $`x_t = (r_{1\text{h},t},\; r_{4\text{h},t},\; r_{24\text{h},t},\; \text{RV}_{24\text{h},t})`$, where $`\text{RV}_{24\text{h},t} = \sqrt{\sum_{j=0}^{L_{24}-1} r_{\text{step},t-j}^2}`$ .

Using strictly embargo-purged prior history $`\mathcal{P}_t = \{x_s : s \le t - E\}`$ :

```math
z_{k,t} = \text{clip}\!\left(\frac{x_{k,t} - \hat{\mu}_k(\mathcal{P}_t)}{\sqrt{\hat{\sigma}_k^2(\mathcal{P}_t) + 10^{-8}}},\; -6,\; +6\right), \tag{1}
```

```math
\eta_t = -3.20 - 0.95 z_{1\text{h},t} - 1.15 z_{4\text{h},t} - 0.65 z_{24\text{h},t} + 0.90 z_{\text{RV24},t}, \qquad p_{\text{drop},t} = \frac{1}{1 + e^{-\text{clip}(\eta_t, -15, 15)}}. \tag{2}
```

Alert threshold and fire condition:

```math
\tau_{99,t} = Q_{0.99}^{\text{Type-7}}\!\big(\{p_{\text{drop},s} : s \le t - E\}\big), \qquad \text{fire}_t = \mathbf{1}\!\left(p_{\text{drop},t} \ge \tau_{99,t} \;\land\; r_{4\text{h},t} < 0\right). \tag{3}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`x_t`$ | `raw_x` | Own-BTC 4-feature vector `(r_1h, r_4h, r_24h, rv_24h)` |
| $`E`$ | `self._embargo` | Purge embargo gap (`1` bar on `4h`, `4` bars on `1h`) |
| $`p_{\text{drop},t}`$ | `p_drop` | Purged logistic crash hazard score |
| $`\tau_{99,t}`$ | `tau_cutoff` | Embargoed prior 99th-percentile firing threshold |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Dakos et al. (2012) — *Methods for Detecting Early Warnings of Critical Transitions in Time Series* (`PLoS ONE`, DOI: `10.1371/journal.pone.0041010`)
2. Daniel & Moskowitz (2016) — *Momentum Crashes*
3. Cheng, Deng, Wang & Yu (2021) — *Liquidation, Leverage and Optimal Margin in Bitcoin Futures Markets* (`Applied Economics`, DOI: `10.1080/00036846.2021.1922597`)
4. López de Prado, M. (2018). *Advances in Financial Machine Learning*. Wiley (Purged & embargoed cross-validation / feature standardization).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026cassandra,
  author      = {{Black Candle Research}},
  title       = {Cassandra: Own-BTC Purged Logistic Crash-Warning Hazard},
  institution = {Black Candle Research},
  number      = {BCR-WP-081},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/own-btc-crash-hazard-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-080 Amphitrite](./mix-08-liquidity-microstructure.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-082 Charybdis →](./quantile-tail-q05-v1.md)
