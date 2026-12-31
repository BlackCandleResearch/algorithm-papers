[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Sisyphus.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/bcr-644-erva-excursion-recovery/)

# BCR-WP-089 · Sisyphus

**BCR #644 ERVA: Causal Excursion-Recovery Velocity Asymmetry (WS6 / Exp 3)**

*Sisyphus — The Excursion-and-Recovery Slope Measurer*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-089` |
| **Designation** | **Sisyphus** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Native 4-hour UTC bars (4h, N=180 = 30d window, 60 = 10d vol & exit channel) and equal-elapsed-horizon daily UTC bars (1d, N=30, 10 vol & exit channel); 1-minute UTC bars for fills (+60s release) & standing protective stops |
| **Universe** | Primary Kraken spot BTC/USD & ETH/USD; 6 untouched Kraken altcoins (LTC, XRP, ADA, LINK, DOT, SOL); genuine pre-2025 Hyperliquid perpetuals (BTC-PERP, ETH-PERP, 2023–2024, 1d/4h + hourly funding) |
| **Formal Equations** | 9 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Sisyphus.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/bcr-644-erva-excursion-recovery/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Experiments 1 and 2 of the `#644` campaign demonstrated that high-turnover intraday/daily trading rules bleed out under Kraken's `80 bp/side + 4 bp` spot friction. **Experiment 3 (`ERVA`)** derived an original slower 4-hour / 1-day mathematical signal grounded in drawdown-excursion theory (Zhang, Leung & Hadjiliadis 2013; Chekhlov, Uryasev & Zabarankin 2005):

> **Research Question:** Does weighting a trailing 30-day trend signal by the **causal, right-censored asymmetry between downside excursion velocity and recovery velocity** ($`\mathcal{R}_t^{\text{exc}}`$) outperform simpler 4h/1d log-SMA trend, plain TSMOM ($`\gamma = 0`$), Donchian breakout, and exposure-matched passive holding after Kraken spot transaction costs?

Unfinished underwater excursions at decision time $`t`$ are strictly right-censored so zero future prices enter any feature; streaming and batch outputs are bit-for-bit identical.

**Strict Holdout Seal:** Strictly `< 2025-01-01T00:00:00Z` (`holdout_rows_parsed = 0`, `deployment_authority = false`). Verified independently by WS7 clean-room replay (`226/226` predicates exact, `1,622` fills replayed to `0` satoshi and `exact-zero.000000000` diff).

## 2. Algorithm Specification

### 2.1 Inputs & Equal-Horizon Clock Design

- **Contiguous Window:** Trailing $`N+1`$ valid log closes $`x_{t,0}, \dots, x_{t,N}`$ over horizon $`H = 30\text{ days}`$ (`4h`: $`N=180`$; `1d`: $`N=30`$). Missing bars, invalid OHLCV, or degenerate sample variance ($`\sigma_{\text{bar}} \le 10^{-12}`$) emit `state = "UNKNOWN"` (forbidding new entries while preserving existing inventory and standing stops).
- **Frozen Primary Parameters (`WS6-EXP3-PRIMARY-4H` & `PRIMARY-1D`):**
- Horizon $`H = 30\text{d}`$, volatility window $`H_\sigma = 10\text{d}`$ (`60` 4h bars / `10` 1d bars), exit channel $`H_{\text{exit}} = 10\text{d}`$, $`\lambda_{\text{dd}} = 0.5`$, $`\gamma_{\text{asym}} = 1.0`$, $`\varepsilon_\sigma = 0.05`$, $`\varepsilon_0 = 10^{-12}`$, entry threshold $`\theta_{\text{entry}} = 0.75`$, `require_positive_trend = True`.
- **Entry, Allocation & Exits:**
- **Entry Predicate:** Flat, cooldown elapsed (`post_stop_cooldown_bars = 1`), $`Z_{\text{trend}} \gt 0`$, and $`S_t^{\text{ERVA}} \gt \theta_{\text{entry}} = 0.75`$.
- **Allocation:** `fixed_half` ($`w = 0.50`$) on primary arms (with `rv60_20pct_vol_target` tested in P150 harness variant).
- **Ordinary Exit:** Close strictly below the trailing 10-day low (`common_channel_low_10d`).
- **Protective Stop:** Fill-anchored exponential volatility stop $`p_{\text{stop}} = p_{\text{fill}} \cdot \exp(-2\sigma_{24\text{h}})`$ (floored to exchange tick when configured).

### 2.2 Registered Controls, Ablations & Falsifiers (`21` Trials)

- **Simple Controls:** `WS6-EXP3-CTRL-SMA-4H` / `1D` (simple 30d log-SMA trend), `simple_breakout` (30d/10d Donchian channel), `P150/RV60` verified research benchmark (`4320e593`), costed passive hold, causal & retrospective exposure-matched holds.
- **F2 Ablation Controls:** $`\gamma_{\text{asym}} = 0`$ (removes excursion-velocity asymmetry term) and plain TSMOM parent ($`\lambda_{\text{dd}} = 0, \gamma_{\text{asym}} = 0`$).
- **F3 Reversed-Sign Falsifier:** $`\gamma_{\text{asym}} = -1.0`$ (inverts the sign of $`\mathcal{R}_t^{\text{exc}}`$; if $`\gamma = -1`$ beats $`\gamma = +1`$, the economic sign hypothesis is falsified).

## 3. Mathematical Formulation

Given $`N+1`$ contiguous log closes $`x_k = \ln C_{t - N + k}`$ ($`k = 0, \dots, N`$) on native bar width $`\Delta_h \in \{4, 24\}`$ hours and trailing log returns $`r_k = x_k - x_{k-1}`$:

### 3.1 Trend Signal, Volatility & Average Drawdown

Let $`\sigma_{\text{bar}} = \operatorname{SD}_{\text{ddof}=1}\!\left(r_{N - N_\sigma + 1 \dots N}\right) \gt 10^{-12}`$, $`\sigma_H = \sigma_{\text{bar}}\sqrt{N}`$, and $`\sigma_{24\text{h}} = \sigma_{\text{bar}}\sqrt{24/\Delta_h}`$. Define the causal running maximum and underwater log-drawdown process:

```math
M_k = \max_{0 \le j \le k} x_j, \qquad D_k = \begin{cases} 0 & \text{if } M_k - x_k \le \varepsilon_0, \\ M_k - x_k & \text{otherwise}, \end{cases} \tag{1}
```

```math
Z_{\text{trend}} = \frac{x_N - x_0}{\sigma_H}, \qquad \text{AvDD} = \frac{1}{N}\sum_{k=1}^{N} D_k, \qquad \widetilde{\text{AvDD}} = \frac{\text{AvDD}}{\sigma_H}. \tag{2}
```

### 3.2 Causal Right-Censored Excursion Decomposition & Velocity Asymmetry

Partition $`\{k : D_k \gt 0\}`$ between consecutive zeros $`\{a_e, b_e\}`$ into completed excursions ($`D_{a_e} = D_{b_e} = 0`$, $`b_e - a_e \ge 2`$) plus at most one **right-censored unfinished excursion** $`(a_u, N]`$ whenever $`D_N \gt 0`$. For each excursion $`e = (a, b]`$:

1. **Depth, Area & First-Passage Trough:**

```math
U_e = \sum_{k=a+1}^{b} D_k, \qquad \delta_e = \max_{a < k \le b} D_k, \qquad k_e^* = \min\!\left\{k \in (a, b] : D_k \ge \delta_e - \varepsilon_0\right\}, \tag{3}
```

```math
n_{\downarrow,e} = k_e^* - a \ge 1, \qquad n_{\uparrow,e} = b - k_e^* \ge 0. \tag{4}
```

1. **Causal Recovery Completion Ratio ($`\rho_e \in [0, 1]`$):** Equals standardized notional $ for completed excursions ($`D_b = 0`$) and $`\frac{\delta_e - D_N}{\delta_e}`$ for an unfinished excursion:

```math
\rho_e = \operatorname{clip}\!\left(\frac{\delta_e - D_b}{\delta_e},\; 0,\; 1\right). \tag{5}
```

1. **Downside & Right-Censored Recovery Velocities and Asymmetry Index $`A_e \in [-1, +1]`$:**

```math
v_{\downarrow,e} = \frac{\delta_e}{n_{\downarrow,e}\Delta_h}, \qquad v_{\uparrow,e}^{\text{cens}} = \begin{cases} 0 & n_{\uparrow,e} = 0, \\ \dfrac{\rho_e^2\,\delta_e}{n_{\uparrow,e}\Delta_h} & n_{\uparrow,e} > 0, \end{cases} \tag{6}
```

```math
A_e = \frac{v_{\uparrow,e}^{\text{cens}} - v_{\downarrow,e}}{v_{\uparrow,e}^{\text{cens}} + v_{\downarrow,e}} = \begin{cases} -1 & n_{\uparrow,e} = 0, \\[6pt] \dfrac{\rho_e^2\, n_{\downarrow,e} - n_{\uparrow,e}}{\rho_e^2\, n_{\downarrow,e} + n_{\uparrow,e}} & n_{\uparrow,e} > 0. \end{cases} \tag{7}
```

Fast recoveries relative to slow selloffs yield $`A_e \gt 0`$; sharp crashes or unfinished dips yield $`A_e \lt 0`$.

### 3.3 Area-Weighted Composite Score & Protective Stop

Shrink the area-weighted excursion asymmetry toward zero when total underwater area is small relative to volatility scale $`\varepsilon_\sigma N \sigma_H`$:

```math
\mathcal{R}_t^{\text{exc}} = \frac{\sum_{e} U_e\, A_e}{\sum_{e} U_e + \varepsilon_\sigma N \sigma_H}, \qquad S_t^{\text{ERVA}} = Z_{\text{trend}} - \lambda_{\text{dd}}\,\widetilde{\text{AvDD}} + \gamma_{\text{asym}}\,\mathcal{R}_t^{\text{exc}}, \tag{8}
```

```math
p_{\text{stop}} = p_{\text{fill}}\,\exp\!\left(-2\,\sigma_{24\text{h}}\right). \tag{9}
```

## 4. Symbol Glossary

| Symbol |
| --- |
| $`x_k, D_k`$ |
| $`N, N_\sigma, \Delta_h`$ |
| $`\sigma_{\text{bar}}, \sigma_H, \sigma_{24\text{h}}`$ |
| $`Z_{\text{trend}}, \widetilde{\text{AvDD}}`$ |
| $`U_e, \delta_e, k_e^*`$ |
| $`n_{\downarrow,e}, n_{\uparrow,e}, \rho_e`$ |
| $`A_e, \mathcal{R}_t^{\text{exc}}`$ |
| $`\lambda_{\text{dd}}, \gamma_{\text{asym}}, \varepsilon_\sigma`$ |

## 5. Governance & Research Firewall

- **Status:** REJECTED (Tier D) — failed 0 / 16 Holm contrasts (p_Holm = 1.0000), underperformed to simpler SMA-4H at 0 bp gross, failed F2 ablation (gamma = 0), triggered F3 reversed-sign falsifier (gamma = -1 on ETH), and trailed SMA-4H on 5/6 untouched altcoins.
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* *Insurance: Mathematics and Economics*, DOI `10.1016/j.insmatheco.2013.10.006`.
2. **Chekhlov, A., Uryasev, S., & Zabarankin, M. (2005).** *Drawdown Measure in Portfolio Optimization.* *IJTAF*, 8(1), 13–58, DOI `10.1142/S0219024905002767`.
3. **Bruder, B., Dao, T.-L., Richard, J.-C., & Roncalli, T. (2011).** *Trend Filtering Methods for Momentum Strategies.*
4. **Politis, D. N., & White, H. (2004)** & **Romano, J. P., & Wolf, M. (2005).** Dependent bootstrap and stepwise multiple testing. —
5. **Hurst, B., Ooi, Y. H., & Pedersen, L. H. (2017).** *A Century of Evidence on Trend-Following Investing.* *Journal of Portfolio Management*, 44(1), 15–29. DOI `10.3905/jpm.2017.44.1.015`.
6. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* *Scandinavian Journal of Statistics*, 6(2), 65–70.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026sisyphus,
  author      = {{Black Candle Research}},
  title       = {Sisyphus: BCR #644 ERVA: Causal Excursion-Recovery Velocity Asymmetry (WS6 / Exp 3)},
  institution = {Black Candle Research},
  number      = {BCR-WP-089},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/bcr-644-erva-excursion-recovery/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-088 Kairos](./bcr-644-e115-shock-timing.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-090 Prometheus →](./issue-642-fifteen-model-suite.md)
