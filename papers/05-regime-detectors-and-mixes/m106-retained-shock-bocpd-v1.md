[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Typhon.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/m106-retained-shock-bocpd-v1/)

# BCR-WP-067 · Typhon

**Black Candle M106 Retained-vs-Isolated-Shock Student-t BOCPD**

*Typhon — The Retained-Shock Changepoint Detector*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-067` |
| **Designation** | **Typhon** |
| **Series** | [05 · Regime Detectors & Creative Mixes](./README.md) |
| **Decision Clock** | 4h / 1d streaming (max_run_length = 80, hazard_rate = 0.03, scale_window = 40) |
| **Universe** | BTC/USD spot |
| **Formal Equations** | 8 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Typhon.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/m106-retained-shock-bocpd-v1/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

`M106RetainedShockBOCPD` extends Adams & MacKay (2007) Bayesian Online Changepoint Detection with an online **Normal-Inverse-Gamma (NIG) conjugate Student-$`t`$ retention mixture** over $`\theta \in \{0.0, 0.5, 1.0\}`$. Standard BOCPD reacts identically to a single-bar liquidation flash wick and a genuine structural regime shift. By comparing the prequential predictive log-likelihood of three parallel run-length branches — $`\theta = 0.0`$ (discards shock $`x_t`$ at reset, winning on 1-bar flash wicks) vs. $`\theta = 1.0`$ (retains full shock $`x_t`$ in the newborn regime sufficient statistics, winning on sustained structural step breaks) — `M106` cleanly decomposes changepoint mass into `retained_cp_prob` and `isolated_spike_prob`.

## 2. Algorithm Specification

### 2.1 Inputs

- Completed `RegimeBar` (`close_ts`, `close`, `contiguous_prev`).

### 2.2 State Variables & Config Defaults (`M106BOCPDConfig`)

- `_prior_rets` (`deque(maxlen=40)`) for outlier-immune prior median + MAD standardization.
- Three parallel NIG run-length branches ($`\theta \in \{0.0, 0.5, 1.0\}`$), each storing `log_r`, `mu`, `kappa`, `alpha`, `beta` up to `max_run_length = 80` (with moment-matched tail merging into bin `80` so probability mass conservation holds to `< 1e-12`).
- `_log_mix_weights`: Forgotten log marginal likelihood weights (`mixture_forgetting = 0.94`).
- **Prior hyperparameters**: `hazard_rate = 0.03`, `mu0 = 0.0`, `kappa0 = 0.25`, `alpha0 = 2.5`, `beta0 = 2.5`, `warmup_bars = 12`.
- On `contiguous_prev = False`: restarts run-length posterior $`q_0 = 1`$ across all 3 branches (`m106-registration.md:18`) and emits `UNKNOWN`.

### 2.3 Regime Outputs & Protective-Exit Priority

- Computes `retained_cp_prob = cp_total * (w_1 + 0.5 * w_0.5)` and `isolated_spike_prob = cp_total * (w_0 + 0.5 * w_0.5)` where `cp_total` is $`\sum_{\ell=0}^{3} P(\ell_t = \ell)`$.
- Flags `retained_structural_break` (`retained_cp_prob > 0.35 and w_1 > w_0`) and `isolated_flash_wick` (`cp_total > 0.30 and w_0 > w_1`).
- **Protective-exit priority**: Inside `OrthogonalRegimeEnsemble`, `retained_cp_prob >= 0.45` **fast-tracks `M19` hysteresis confirmation from 3 bars down to 1 bar** (and bypasses 5-bar dwell), whereas `isolated_spike_prob > 0.45` preserves wide calm trailing breathing room (`MIX-06`).

## 3. Mathematical Formulation

### 3.1 Outlier-Immune Robust Standardization

Using strictly prior returns $`r_{t-40:t-1}`$ (when $`\ge 6`$ samples exist):

```math
m_t = \text{median}(r_{\text{prior}}), \qquad s_t = \max\!\big(1.4826\,\text{median}|r_{\text{prior}} - m_t|,\; 10^{-3}\big), \qquad x_t = \frac{r_t - m_t}{s_t}. \tag{1}
```

### 3.2 Exact Pure-Stdlib Student-$`t`$ Predictive Density & Run-Length Recursion

For branch $`\theta \in \{0.0, 0.5, 1.0\}`$ and run length $`\ell`$ with NIG parameters $`(\mu_\ell, \kappa_\ell, \alpha_\ell, \beta_\ell)`$:

```math
\pi_{t,\ell}^{(\theta)}(x_t) = \text{Student-}t\!\left(x_t;\; \nu = 2\alpha_\ell,\; \text{loc} = \mu_\ell,\; \sigma^2 = \frac{\beta_\ell(\kappa_\ell + 1)}{\alpha_\ell \kappa_\ell}\right), \tag{2}
```

```math
\ln Z_t(\theta) = \ln \sum_{\ell} r_{t-1}^{(\theta)}(\ell)\Big((1 - H)\,\pi_{t,\ell}^{(\theta)}(x_t) + H\,\pi_{t,\text{prior}}(x_t)\Big), \tag{3}
```

```math
\ln \tilde{w}_t(\theta) = \gamma\,\ln \tilde{w}_{t-1}(\theta) + \ln Z_t(\theta), \qquad w_t(\theta) = \frac{\tilde{w}_t(\theta)}{\sum_{\theta'} \tilde{w}_t(\theta')}, \quad \gamma = 0.94. \tag{4}
```

### 3.3 `M106` Fractional-Retention Newborn Reset ($`\ell = 0`$)

```math
\kappa_0(\theta) = \kappa_0 + \theta, \qquad \mu_0(\theta) = \frac{\kappa_0 \mu_0 + \theta x_t}{\kappa_0 + \theta}, \tag{5}
```

```math
\alpha_0(\theta) = \alpha_0 + \frac{\theta}{2}, \qquad \beta_0(\theta) = \beta_0 + \frac{\theta \kappa_0 (x_t - \mu_0)^2}{2(\kappa_0 + \theta)}. \tag{6}
```

Continuing runs ($`\ell \to \ell + 1`$) use the standard $`\theta = 1`$ conjugate NIG update; bins exceeding $`\ell_{\max} = 80`$ are merged by exact moment matching into bin standardized notional $.

### 3.4 Retained vs. Isolated Changepoint Decomposition

```math
p_{\text{cp},t} = \sum_{\theta} w_t(\theta) \sum_{\ell=0}^{3} P_t^{(\theta)}(\ell_t = \ell), \tag{7}
```

```math
p_{\text{cp,ret},t} = p_{\text{cp},t}\big(w_t(1) + \tfrac{1}{2}w_t(0.5)\big), \qquad p_{\text{iso},t} = p_{\text{cp},t}\big(w_t(0) + \tfrac{1}{2}w_t(0.5)\big). \tag{8}
```

## 4. Symbol Glossary

| Symbol | Python Identifier | Meaning |
| --- | --- | --- |
| $`\theta \in \{0, 0.5, 1\}`$ | `cfg.thetas` | Fractional shock retention seeded into newborn run $`\ell = 0`$ |
| $`H`$ | `cfg.hazard_rate` | Constant BOCPD changepoint hazard (`0.03`) |
| $`w_t(\theta)`$ | `mix_w` | Prequential marginal-likelihood posterior over retention hypotheses |
| $`p_{\text{cp,ret},t}, p_{\text{iso},t}`$ | `retained_cp_prob`, `isolated_spike_prob` | Retained structural-break vs. isolated 1-bar flash-wick probability |

## 5. Governance & Research Firewall

- **Status:** Active (Paper / Shadow Only — LIVE_ENABLED = False, Pure Python Stdlib)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. Adams & MacKay (2007) — *Bayesian Online Changepoint Detection* (`arXiv:0710.3742`)
2. Killick, Fearnhead & Eckley (2012) — *Optimal Detection of Changepoints with a Linear Computational Cost* (`JASA`, DOI: `10.1080/01621459.2012.737745`)
3. Wood, Roberts & Zohren (2021) — *Slow Momentum with Fast Reversion: Deep Learning and Changepoint Detection* (`arXiv:2105.13727`)
4. Tsaknaki, Lillo & Mazzarisi (2023) — *Online Learning of Order Flow and Market Impact with Bayesian Change-Point Detection* (`arXiv:2307.02375`)
5. Tartakovsky, Pollak & Polunchenko (2011) — *Third-Order Asymptotic Optimality of the Generalized Shiryaev-Roberts Changepoint Detection Procedures* (`DOI: 10.1137/s0040585x97985534`)
6. Knoblauch, J., Jewson, J. E., & Damoulas, T. (2018). "Doubly robust Bayesian inference for non-stationary streaming data with $`\beta`$-divergences." *NeurIPS 2018* (outlier-robust BOCPD).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026typhon,
  author      = {{Black Candle Research}},
  title       = {Typhon: Black Candle M106 Retained-vs-Isolated-Shock Student-t BOCPD},
  institution = {Black Candle Research},
  number      = {BCR-WP-067},
  series      = {Quantitative Algorithm White Paper Series (05 · Regime Detectors & Creative Mixes)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/m106-retained-shock-bocpd-v1/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-066 Clotho](./m1-ordered-integrals-v1.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-068 Urania →](./m111-chord-orientation-v1.md)
