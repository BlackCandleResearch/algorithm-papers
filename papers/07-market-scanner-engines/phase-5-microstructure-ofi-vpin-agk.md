[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Triton.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/phase-5-microstructure-ofi-vpin-agk/)

# BCR-WP-204 · Triton

**Phase 5 — Market Microstructure Engines (Depth OFI, Adaptive VPIN & AGK Effective Spread)**

*Triton — The Order-Flow and VPIN Tide-Caller*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-204` |
| **Designation** | **Triton** |
| **Series** | [07 · Market Scanner Engines](./README.md) |
| **Decision Clock** | Multi-clock / Scanner pipeline |
| **Universe** | Phase 3 (microstructure_ops, liquidity_tca_ops) |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Triton.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/phase-5-microstructure-ofi-vpin-agk/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

The scanner's Phase 3 microstructure pack (`microstructure_pack`, `liquidity_tca`) quantifies order-book pressure, informed-flow toxicity, and effective bid–ask spreads across both live/replayed L2 feeds (Binance, Coinbase, Kraken adapters) and guarded OHLCV fallback bars:

1. **Depth-Decayed Top-$`K`$ OFI :** Venue-agnostic pure functions computing exponentially decayed multi-level static depth imbalance and rank-level depth-delta Order Flow Imbalance (OFI) across $`K`$ book levels (default $`K = 10`$, $`\lambda = 0.35`$). Explicitly labeled as a depth-delta proxy rather than full queue-position reconstruction.
2. **Persistent No-Lookahead Adaptive VPIN :** Evaluates Volume-Synchronized Probability of Informed Trading (VPIN) against a strictly causal rolling history ledger keyed by `(market, symbol, tf, source_quality)` with file-locked atomic persistence (`fcntl.flock` + `os.replace`). Daily or coarser bars are explicitly ruled ineligible (`vpin_eligible = False`, `daily_or_coarser_bars`).
3. **Guarded AGK (JFE 2024) EDGE Effective Spread Estimator (, `_vendor/bidask/`):** Implements Ardia, Guidotti & Kroencke (2024) Efficient Discrete Generalized Estimator (**EDGE**) of effective bid–ask spreads from OHLC bars, wrapped in `proxy_market_guard` and preserving *both* the absolute point estimate (`edge_spread`) and the signed-root zero-floored aggregate contract (`edge_aggregate_spread`).
4. **Research Microstructure Alpha & Toxicity Gate :** Combines OFI and signed square-root realized-spread adverse-selection into a research-only alpha while treating VPIN strictly as a **contemporaneous risk gate** (`vpin_term = 0.0`, never directional alpha).

## 2. Algorithm Specification

### Registered Contract (`microstructure_pack`)

- **Required Inputs:** `leaderboard.csv`, `candidates.csv`.
- **Optional Inputs:** `state/*.parquet`, `extras/liquidity_tca.json`, venue REST/WebSocket depth & trade feeds (, , , ).
- **Outputs:** `extras/microstructure.{csv,json,html}`, `extras/microstructure_audit.json`, `extras/liquidity_tca.{csv,json,html}`.

## 3. Mathematical Formulation

### 3.1 Depth-Decayed Top-$`K`$ Static Imbalance & Depth-Delta OFI

For book levels $`k = 0, \dots, K-1`$ with decay $`\lambda \ge 0`$, normalized weights and per-level notional depth $`B_k = p_k^{\text{bid}} q_k^{\text{bid}}`$, $`A_k = p_k^{\text{ask}} q_k^{\text{ask}}`$ are:

```math
w_k = \frac{e^{-\lambda k}}{\sum_{j=0}^{K-1} e^{-\lambda j}}, \qquad \mathrm{Imb}_{\text{static}} = \frac{\sum_{k=0}^{K-1} w_k (B_k - A_k)}{\sum_{k=0}^{K-1} w_k (B_k + A_k)} \in [-1, 1]. \tag{1}
```

Between consecutive snapshots $`(t-1) \to t`$, let $`\Delta B_k = B_{k,t} - B_{k,t-1}`$ and $`\Delta A_k = A_{k,t} - A_{k,t-1}`$:

```math
\mathrm{OFI}_{\text{raw}} = \sum_{k=0}^{K-1} w_k (\Delta B_k - \Delta A_k), \qquad \mathrm{OFI}_{\text{norm}} = \frac{\mathrm{OFI}_{\text{raw}}}{\sum_{k=0}^{K-1} w_k (|\Delta B_k| + |\Delta A_k|)} \in [-1, 1]. \tag{2}
```

For OHLCV fallback , signed-volume OFI over window $`W = 40`$ is $`\mathrm{OFI}_{\text{proxy}} = \sum_{i=t-W+1}^t \operatorname{sgn}(\Delta C_i) V_i \big/ \sum_{i=t-W+1}^t V_i`$.

### 3.2 Adaptive No-Lookahead VPIN

Given equal-volume buckets of size $`V_b`$ over a rolling window of $`M`$ buckets ($`M = 20`$), bucket toxicity is $`\mathrm{VPIN}_t = \frac{1}{M V_b}\sum_{\tau=1}^M \vert V_\tau^B - V_\tau^S\vert`$ (computed via `bc_scanner.institutional.hotpath.vpin_from_signed_volume`). Using strictly prior history $`\mathcal{H}_{\lt t}`$ of length $`n \ge n_{\min} = 20`$:

```math
\hat{\mu}_{<t} = \frac{1}{n}\sum_{s \in \mathcal{H}_{<t}} \mathrm{VPIN}_s, \qquad \hat{s}_{<t} = \sqrt{\frac{1}{n-1}\sum_{s \in \mathcal{H}_{<t}} (\mathrm{VPIN}_s - \hat{\mu}_{<t})^2}, \tag{3}
```

```math
\tau_t = \operatorname{clip}\!\big(\hat{\mu}_{<t} + k_\sigma \hat{s}_{<t},\; \tau_{\min},\; \tau_{\max}\big), \qquad z_t = \frac{\mathrm{VPIN}_t - \hat{\mu}_{<t}}{\hat{s}_{<t}}, \qquad \text{toxic}_t = \mathbf{1}_{\{\mathrm{VPIN}_t > \tau_t\}}. \tag{4}
```

### 3.3 AGK (JFE 2024) EDGE Effective Bid–Ask Spread Estimator (`_vendor/bidask/`)

Let log-OHLC prices be $`o_t = \ln O_t`$, $`h_t = \ln H_t`$, $`l_t = \ln L_t`$, $`c_t = \ln C_t`$, mid-range $`m_t = \frac{h_t + l_t}{2}`$, and five log-return differences for $`t = 2, \dots, N`$:

```math
r_{1,t} = m_t - o_t, \quad r_{2,t} = o_t - m_{t-1}, \quad r_{3,t} = m_t - c_{t-1}, \quad r_{4,t} = c_{t-1} - m_{t-1}, \quad r_{5,t} = o_t - c_{t-1}. \tag{5}
```

Define non-degenerate bar indicator $`\tau_t = \mathbf{1}_{\{(h_t \neq l_t) \lor (l_t \neq c_{t-1})\}}`$, probabilities $`p_\tau = \bar{\tau}`$, $`p_o = \overline{\tau_t \mathbf{1}_{\{o_t \neq h_t\}}} + \overline{\tau_t \mathbf{1}_{\{o_t \neq l_t\}}}`$, $`p_c = \overline{\tau_t \mathbf{1}_{\{c_{t-1} \neq h_{t-1}\}}} + \overline{\tau_t \mathbf{1}_{\{c_{t-1} \neq l_{t-1}\}}}`$, and demeaned returns $`d_{j,t} = r_{j,t} - (\bar{r}_j / p_\tau)\tau_t`$ for $`j \in \{1, 3, 5\}`$. Form two unbiased squared-spread moment vectors:

```math
X_{1,t} = -\frac{4}{p_o} d_{1,t} r_{2,t} - \frac{4}{p_c} d_{3,t} r_{4,t}, \qquad X_{2,t} = -\frac{4}{p_o} d_{1,t} r_{5,t} - \frac{4}{p_c} d_{5,t} r_{4,t}. \tag{6}
```

With sample means $`e_1 = \overline{X}_1`$, $`e_2 = \overline{X}_2`$ and variances $`v_1 = \operatorname{Var}(X_1)`$, $`v_2 = \operatorname{Var}(X_2)`$, the inverse-variance-weighted squared spread and dual point/aggregate roots are:

```math
\hat{S}^2 = \begin{cases} \dfrac{v_2 e_1 + v_1 e_2}{v_1 + v_2}, & v_1 + v_2 > 0, \\[6pt] \dfrac{e_1 + e_2}{2}, & \text{otherwise,} \end{cases} \qquad \hat{S}_{\text{signed}} = \operatorname{sgn}(\hat{S}^2)\sqrt{|\hat{S}^2|}, \tag{7}
```

```math
\hat{S}_{\text{point}} = |\hat{S}_{\text{signed}}| \quad (\text{point estimate}), \qquad \hat{S}_{\text{agg}} = \max(\hat{S}_{\text{signed}}, 0) \quad (\text{cross-sectional averages/regressions}). \tag{8}
```

### 3.4 Combined Microstructure Alpha & Toxicity Score

With signed square-root adverse-selection scaling $`a_{\text{norm}} = \text{realized\_spread\_bps} / 100`$:

```math
\alpha_{\text{micro}} = b_1\,\mathrm{OFI} + b_2\,\operatorname{sgn}(a_{\text{norm}})\sqrt{|a_{\text{norm}}|}, \qquad \text{candidate} = \mathbf{1}_{\{|\alpha_{\text{micro}}| > \theta \;\land\; \neg\text{toxic}\}}, \tag{9}
```

while OHLCV proxy toxicity blends $`\mathrm{Tox} = \operatorname{clip}\!\big(0.45\,\mathrm{VPIN} + 0.25\,\min(\text{spr}_{\text{bps}}/250, 1) + 0.20\,\min(\text{adv}_{\text{bps}}/150, 1) + 0.10\,\vert \mathrm{OFI}\vert ,\; 0,\; 1\big)`$.

## 5. Governance & Research Firewall

- **Status:** Production Extension (strict proxy-vs-true provenance labeling; micro_alpha_execution_enabled = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Ardia, D., Guidotti, E., & Kroencke, T. A. (2024). *Efficient estimation of bid–ask spreads from open, high, low, and close prices* (EDGE). Journal of Financial Economics 161, 103916. DOI: `10.1016/j.jfineco.2024.103916`. Local PDF: `ardia-guidotti-kroencke-edge-ohlc-spread-2024.pdf`.
2. Cont, R., Kukanov, A., & Stoikov, S. (2014). *The Price Impact of Order Book Events* (OFI). Local PDF: `price-impact-order-book-events-arxiv-1011.6402v3.pdf`.
3. Xu, K., Gould, M. D., & Howison, S. D. (2019). *Multi-Level Order-Flow Imbalance in a Limit Order Book* (`arXiv:1907.06230`). Local PDF: `xu-gould-howison-multi-level-ofi-limit-order-book-2019.pdf`.
4. Cont, R., Cucuringu, M., & Zhang, C. (2023). *Cross-Impact of Order Flow Imbalance in Equity Markets*. Local PDF: `ledger-005-cross-impact-of-order-flow-imbalance-in-equity-markets.pdf`.
5. Andersen, T. G., & Bondarenko, O. (2014). *VPIN and the Flash Crash*. Local PDF: `andersen-bondarenko-vpin-flash-crash-2011.pdf`.
6. Cartea, Á., Donnelly, R., & Jaimungal, S. (2018). *Enhancing Trading Strategies with Order Book Signals*. Local PDF: `cartea-donnelly-jaimungal-order-book-signals-2018.pdf`.
7. Lee, C. M. C., & Ready, M. J. (1991). *Inferring Trade Direction from Intraday Data*. Local PDF: `ledger-012-inferring-trade-direction-from-intraday-data.pdf`.
8. Easley, D., López de Prado, M. M., & O'Hara, M. (2012). *Flow Toxicity and Liquidity in a High-Frequency World* (VPIN). Review of Financial Studies 25(5), 1457–1493. DOI: `10.1093/rfs/hhs053`.
9. Corwin, S. A., & Schultz, P. (2012). *A Simple Way to Estimate Bid-Ask Spreads from Daily High and Low Prices*. Journal of Finance 67(2), 719–760. DOI: `10.1111/j.1540-6261.2012.01729.x`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026triton,
  author      = {{Black Candle Research}},
  title       = {Triton: Phase 5 — Market Microstructure Engines (Depth OFI, Adaptive VPIN \& AGK Effective Spread)},
  institution = {Black Candle Research},
  number      = {BCR-WP-204},
  series      = {Quantitative Algorithm White Paper Series (07 · Market Scanner Engines)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/phase-5-microstructure-ofi-vpin-agk/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-203 Nyx](./phase-4-regime-hmm-har-harq.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-205 Palamedes →](./phase-6-risk-kelly-vaw-frank-wolfe.md)
