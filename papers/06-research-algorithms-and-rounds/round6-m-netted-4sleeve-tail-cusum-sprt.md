[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Ajax.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round6-m-netted-4sleeve-tail-cusum-sprt/)

# BCR-WP-117 · Ajax

**Round 6 Family M — Netted 4-Sleeve Core + Asymmetric Tail-Calibrated Page–CUSUM & Vol-Normalized SPRT Crisis Guard**

*Ajax — The Bulwark of Drawdown-Gated Defense*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-117` |
| **Designation** | **Ajax** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily 20:00 UTC causal tail-guard state update over 4h (P150) + weekly (Weekly Linear) netted sleeves on a single standardized notional shared-cash Decimal ledger (1m protective stop evaluation) |
| **Universe** | Joint XBTUSD + ETHUSD Kraken spot across 4 productive sleeves 25% × (BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN) (long-or-cash only) |
| **Formal Equations** | 7 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Ajax.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round6-m-netted-4sleeve-tail-cusum-sprt/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Round 5 Family L revealed a stark crisis-protection dilemma: its `Static 4-Sleeve Netted` core (`(BTC, ETH) × (P150, Weekly Linear)`) compounded strongly in pre-2025 history (`standardized notional`, `CER_5 = +17.49%`), yet suffered severe ruin in adversarial multi-year crisis stress. Conversely, Round 5's unconditioned symmetric Page–CUSUM kill-switch (`L_S1`) achieved near-total crisis survival but fired **`1,187` alarm days** during the 2019–2024 bull market, sacrificing over `standardized notional` in bull-market compounding and risking recursive weight decay if applied naively to already-throttled weights.

Round 6 Family M resolves both flaws through three architectural mechanisms built directly over the equal-weight `4-Sleeve Netted` core:

1. **Strict Base-vs-Executed Weight Separation (Zero $`0.5^k`$ Geometric Decay):** Unthrottled base target weights $`w_{\text{base}}(t)`$ are tracked independently of executed weights $`w_{\text{exec}}(t) = m_t \cdot w_{\text{base}}(t)`$ with graduated multiplier $`m_t \in \{1.00, 0.50, 0.25\}`$.
2. **Joint Downside-Only Page–CUSUM + Portfolio Drawdown Gate (`M_P1`):** Ignores upside volatility spikes via $`z_t^- = \min(0, \ell_t / \hat{\sigma}_{60\text{d}, t-1})`$, calibrates $`k_{\text{asym}} = 0.75`$ strictly on pre-2019 (`< 2019-01-01Z`) data (`5.76% <= 15%` pre-2019 bull alarm rate), and throttles only on joint statistic + drawdown breaches (`12%` / `22%`), stepping back smoothly after `10` consecutive healthy recovery days.
3. **Drawdown-Conditioned Volatility-Normalized Page–SPRT (`M_S1`):** Replaces the one-sided CUSUM allowance with a reflected Wald/Page log-likelihood ratio testing healthy drift $`H_0: \mu_z = 0.0`$ against crisis drift $`H_1: \mu_z = -0.50`$ under the same joint drawdown gate.

> *Can conditioning asymmetric downside Page–CUSUM (`M_P1`) or Volatility-Normalized SPRT (`M_S1`) on joint portfolio drawdown preserve `> 90%` survival across 2,000 adversarial crisis paths while eliminating Round 5 symmetric CUSUM's bull-market false-alarm drag on the netted 4-sleeve portfolio?*

## 2. Algorithm Specification

- **Base 4-Sleeve Netted Core:** Equal `25%` budget allocation to `(BTC_P150, ETH_P150, BTC_WKLIN, ETH_WKLIN)` inside a single `standardized notional` shared-cash pure-`Decimal` spot ledger with internal cross-sleeve netting prior to external order execution.
- **Strictly $`\mathcal{F}_{t-1}`$-Measurable Volatility & Drawdown Tracking:**
- Before observing day-$`t`$ return $`r_t`$, compute trailing `60`-day sample standard deviation $`\hat{\sigma}_{60\text{d}, t-1}`$ of prior daily log returns (floored at $`\sigma_{\text{floor}} = 0.005`$, initialized at `0.02` when $`\lt 2`$ prior days).
- Clamp $`r_t \ge -0.999999`$, compute log-return $`\ell_t = \ln(1 + r_t)`$, update running equity index $`E_t`$ and peak $`P_t = \max_{s \le t} E_s`$, and compute causal drawdown $`DD_t = 1 - E_t / P_t \in [0, 1]`$.
- **Primary Guard (`M_P1_4SLEEVE_TAIL_CUSUM` — `TailGuardConfig`):**
- Standardized log-return $`z_t = \ell_t / \hat{\sigma}_{60\text{d}, t-1}`$; downside-only component $`z_t^- = \min(0, z_t)`$.
- Asymmetric CUSUM update: $`C_t = \max(0, C_{t-1} + (-z_t^- - k_{\text{asym}}))`$ with $`k_{\text{asym}} = 0.75`$, thresholds $`(h_1, h_2) = (4.5, 7.0)`$, drawdown gates $`(dd_1, dd_2) = (0.12, 0.22)`$, and multipliers $`(m_1, m_2) = (0.50, 0.25)`$.
- Escalates to State 2 (`0.25x`) on $`C_t \ge h_2 \land DD_t \ge dd_2`$; to State 1 (`0.50x`) on $`C_t \ge h_1 \land DD_t \ge dd_1`$.
- **Stepwise Smooth Recovery (`recovery_days = 10`):** When throttled (`state_level > 0`) and no active fresh downside impulse holds the breach, increments `recovery_streak` whenever $`C_t \lt 0.50\,h_1`$ OR the `10`-day volatility-normalized trend $`\bar{z}_{10, t} = \frac{1}{\sqrt{10}}\sum_{j=0}^{9} z_{t-j} \gt 0`$. Upon `10` consecutive healthy days, steps up exactly one tier (`0.25 -> 0.50` damping $`C_t \leftarrow \min(C_t, 0.50\,h_1)`$, or `0.50 -> 1.00` resetting $`C_t \leftarrow 0`$).
- **Secondary Guards & Ablations (`306` pre-registered cells: `289` verified + `15` prior-year excluded + `2` Hyperliquid blocked):**
- `M_S1_4SLEEVE_VOL_SPRT`: Wald/Page reflected LLR testing $`H_0:\mu_{0,z}=0.0`$ vs $`H_1:\mu_{1,z}=-0.50`$ with bounds $`B_1 = \ln((1 - \beta_1)/\alpha_1)`$ ($`\alpha_1=0.05, \beta_1=0.10 \Rightarrow B_1 \approx 2.8904`$) and $`B_2 = \ln((1 - \beta_2)/\alpha_2)`$ ($`\alpha_2=0.01, \beta_2=0.05 \Rightarrow B_2 \approx 4.5539`$), jointly gated by $`(dd_1, dd_2) = (0.12, 0.22)`$.
- `M_S2_TAIL_CUSUM_NO_DD_GATE`: Ablation disabling the drawdown gate ($`dd_1 = dd_2 = 0`$) to isolate exact dollar value of drawdown conditioning.
- Controls: `M_CTRL_UNGUARDED_4SLEEVE_NETTED`, `M_CTRL_R5_SYM_CUSUM`, `M_CTRL_RISK_MATCHED_4SLEEVE_CASH` (Objective-2).

## 3. Mathematical Formulation

### 3.1 Anti-Decay Base-vs-Executed Weight Projection

```math
w_{\text{exec}}(t) = m_t \cdot w_{\text{base}}(t), \qquad m_t \in \{1.00,\; 0.50,\; 0.25\}, \qquad w_{\text{base}}(t) \in \mathbb{R}_{\ge 0}^{4} \tag{1}
```

Because $`m_t`$ multiplies $`w_{\text{base}}(t)`$ directly rather than $`w_{\text{exec}}(t-1)`$, staying in State 1 or State 2 for $`k`$ consecutive days never induces $`0.5^k`$ geometric decay.

### 3.2 Strictly Causal Volatility, Drawdown & Asymmetric Downside Page–CUSUM (`M_P1`)

```math
\hat{\sigma}_{60\text{d}, t-1} = \max\!\left(\sigma_{\text{floor}},\; \operatorname{std}_{\text{ddof}=1}\!\left(\{\ell_{t-60}, \dots, \ell_{t-1}\}\right)\right), \qquad \ell_t = \ln(1 + r_t) \tag{2}
```

```math
z_t = \frac{\ell_t}{\hat{\sigma}_{60\text{d}, t-1}}, \qquad z_t^- = \min(0, z_t), \qquad C_t = \max\!\left(0,\; C_{t-1} + (-z_t^- - k_{\text{asym}})\right) \tag{3}
```

```math
DD_t = 1 - \frac{E_t}{\max_{s \le t} E_s}, \qquad \bar{z}_{10,t} = \frac{1}{\sqrt{10}}\sum_{j=0}^{9} z_{t-j} \tag{4}
```

```math
\text{State}(t) = \begin{cases} 2\; (m_t = 0.25), & \text{if } C_t \ge h_2 \;\land\; DD_t \ge dd_2, \\ 1\; (m_t = 0.50), & \text{else if } C_t \ge h_1 \;\land\; DD_t \ge dd_1, \\ \text{step-up } (-1 \text{ tier}), & \text{after } 10 \text{ consecutive days with } (C_t < 0.50\,h_1 \;\lor\; \bar{z}_{10,t} > 0) \text{ and no active breach impulse.} \end{cases} \tag{5}
```

### 3.3 Drawdown-Conditioned Volatility-Normalized Page–SPRT (`M_S1`)

Testing $`H_0: \mathbb{E}[z_t] = \mu_{0,z} = 0.0`$ against $`H_1: \mathbb{E}[z_t] = \mu_{1,z} = -0.50`$:

```math
\Delta L_t = (\mu_{1,z} - \mu_{0,z})\left(z_t - \frac{\mu_{0,z} + \mu_{1,z}}{2}\right), \qquad L_t = \max\!\left(0,\; L_{t-1} + \Delta L_t\right) \tag{6}
```

```math
B_1 = \ln\!\left(\frac{1 - \beta_1}{\alpha_1}\right) \approx 2.8904, \qquad B_2 = \ln\!\left(\frac{1 - \beta_2}{\alpha_2}\right) \approx 4.5539 \tag{7}
```

State 1 (`0.50x`) triggers iff $`L_t \ge B_1 \land DD_t \ge dd_1`$; State 2 (`0.25x`) triggers iff $`L_t \ge B_2 \land DD_t \ge dd_2`$, with the identical 10-day stepwise recovery rule (`L_t < 0.50 B_1` or $`\bar{z}_{10,t} \gt 0`$).

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`w_{\text{base}}(t), w_{\text{exec}}(t)`$ | Unthrottled 4-sleeve base target weights and executed weights scaled by $`m_t`$ |
| $`\hat{\sigma}_{60\text{d}, t-1}, \sigma_{\text{floor}}`$ | Strictly $`\mathcal{F}_{t-1}`$ 60-day sample log-return volatility (`ddof=1`), floored at `0.005` |
| $`z_t, z_t^-`$ | Volatility-standardized daily log-return and downside-only component $`\min(0, z_t)`$ |
| $`C_t, k_{\text{asym}}, h_1, h_2`$ | Asymmetric Page–CUSUM statistic, pre-2019 allowance (`0.75`), and tier thresholds (`4.5`, `7.0`) |
| $`DD_t, dd_1, dd_2`$ | Causal peak-to-trough portfolio drawdown and joint tier gates (`0.12`, `0.22`) |
| $`L_t, B_1, B_2`$ | Reflected Page–SPRT log-likelihood ratio and Wald sequential bounds (`2.8904`, `4.5539`) |
| $`\bar{z}_{10,t}`$ | 10-day volatility-normalized recovery trend statistic |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) on primary promotion (p_IUT = 0.6219, p_Holm = 1.0000, p_RW = 1.0000, Obj-1 FAIL / Obj-2 FAIL) — Verified Breakthrough R6_DISC_4: cut bull-market false alarms by -87.6% (1,187 -> 147 days vs R5 symmetric CUSUM), recovered substantial performance; secondary M_S1 SPRT reached standardized notional (+17.36%, 31.60% DD) with 96.45% survival across the 2,000-path 8-regime stress suite
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Tartakovsky, A. G., Pollak, M., & Polunchenko, A. S. (2011/2012).** *Third-Order Asymptotic Optimality of the Generalized Shiryaev–Roberts Changepoint Detection Procedures.* Theory of Probability and Its Applications, 56(3), 457–484 (`R668-0195`, DOI: `10.1137/s0040585x97985534`).
2. **Ramdas, A., Grünwald, P., Vovk, V., & Shafer, G. (2023).** *Game-Theoretic Statistics and Safe Anytime-Valid Inference.* Statistical Science, 38(4), 576–601 (`RGVS-2023-SEQ`, DOI: `10.1214/23-STS894`).
3. **Zhang, H., Leung, T., & Hadjiliadis, O. (2013).** *Stochastic Modeling and Fair Valuation of Drawdown Insurance.* Insurance: Mathematics and Economics, 53(3), 840–850 (`ZLH-2013-DDSTOP`, DOI: `10.1016/j.insmatheco.2013.10.006`).
4. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality.* Journal of Portfolio Management, 40(5), 94–107 (DOI: `10.3905/jpm.2014.40.5.094`).
5. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015/2017).** *The Probability of Backtest Overfitting.* Journal of Computational Finance, 20(4), 39–69 (`R668-0002`, DOI: `10.21314/JCF.2016.322`).
6. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to "Automatic Block-Length Selection for the Dependent Bootstrap".* Econometric Reviews, 28(4), 372–375 (`R668-0029`, DOI: `10.1080/07474930802459016`).
7. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* Econometrica, 73(4), 1237–1282 (`R668-0032`, DOI: `10.1111/j.1468-0262.2005.00615.x`).
8. **Page, E. S. (1954).** *Continuous Inspection Schemes.* Biometrika, 41(1/2), 100–115. DOI: `10.1093/biomet/41.1-2.100`.
9. **Wald, A. (1945).** *Sequential Tests of Statistical Hypotheses.* Annals of Mathematical Statistics, 16(2), 117–186. DOI: `10.1214/aoms/1177731118`.
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* Journal of the American Statistical Association, 89(428), 1303–1313. DOI: `10.1080/01621459.1994.10476870`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026ajax,
  author      = {{Black Candle Research}},
  title       = {Ajax: Round 6 Family M — Netted 4-Sleeve Core + Asymmetric Tail-Calibrated Page–CUSUM \& Vol-Normalized SPRT Crisis Guard},
  institution = {Black Candle Research},
  number      = {BCR-WP-117},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round6-m-netted-4sleeve-tail-cusum-sprt/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-116 Styx](./round5-l-convex-meta-alloc-and-stress.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-118 Brontes →](./round6-n-own-5m-bipower-gas-evt-sizer.md)
