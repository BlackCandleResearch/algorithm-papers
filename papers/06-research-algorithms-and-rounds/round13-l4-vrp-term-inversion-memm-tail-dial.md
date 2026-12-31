[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/round13-l4-vrp-term-inversion-memm-tail-dial.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/round13-l4-vrp-term-inversion-memm-tail-dial/)

# BCR-WP-164 · Priam

**Round 13 Family L4 — Causal HAR-RV VRP, 7d/30d Term-Structure Inversion & MEMM Relative-Entropy Tail-Precursor Dial**

*Priam — The Watchtower Elder of Inverted Volatility Skies*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-164` |
| **Designation** | **Priam** |
| **Series** | [06 · Research Algorithms & Rounds 1–18](./README.md) |
| **Decision Clock** | Daily causal HAR-RV (1d/7d/30d) + Parkinson range-vol + damped Newton–Raphson MEMM Esscher tilt across wf_2019_2024 7-schedule mean |
| **Universe** | Pre-2025 Kraken vaults (< 2025-01-01T00:00:00Z, holdout_rows_parsed == 0) + prospective 1-shot public Deribit snapshot (qualifying_eligible = False) |
| **Formal Equations** | 2 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/round13-l4-vrp-term-inversion-memm-tail-dial.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/round13-l4-vrp-term-inversion-memm-tail-dial/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

Options markets signal imminent tail stress through volatility term-structure backwardation (`7d > 30d`) and elevated risk-neutral vs physical entropy divergence ($D_{\text{KL}}(Q^* \| P)$). Because complete historical pre-2025 options surfaces are absent from sealed local vaults, **Round 13 Family L4 (Priam)** enforces an explicit honesty contract: qualifying `2019–2024` runs use strictly causal `HAR-RV` + Parkinson range-vol proxies and exact empirical Minimal Entropy Martingale Measure (`MEMM`) Esscher tilts (`holdout_rows_parsed = 0`), while real public Deribit DVOL/skew data is audited strictly as a non-qualifying prospective snapshot.

> *Can a strictly causal pre-2025 `7d/30d` term-structure inversion and `MEMM` relative-entropy tail-precursor dial pre-empt crypto crash drawdowns without touching post-2024 options data?*

## 2. Algorithm Specification

- **Frozen New Parameters (`3 <= 3`):** `term_inv_thresh = 0.25`, `memm_kl_thresh = 0.08`, `max_risk_cut = 0.55`.
- **Exact `MEMM` Esscher Solver:** On each causal trailing window, solves $\mathbb{E}_P[e^{\theta^* r}(e^r - 1)] = 0$ via damped Newton–Raphson to obtain the Minimal Entropy Martingale Measure $Q^*$ and KL divergence $D_{\text{KL}}(Q^* \| P)$.
- **Prospective Deribit Snapshot (`qualifying_eligible = False`):** Captured `2026-12-26T11:58:51Z` via public unauthenticated Deribit API (`BTC DVOL 60.98`, `952` BTC options, Put-Call skew `+13.61` vol pts; `ETH DVOL 66.69`, skew `+13.63`).
- **Unpruned Matrix Coverage (`85` cells):** `82 VERIFIED` (`77` pre-2025 + `5` retro) + `3 BLOCKED` (`0` failed, `holdout_rows_parsed == 0`).

## 3. Mathematical Formulation

### 3.1 `7d/30d` Backwardation Slope & Exact `MEMM` Esscher KL Relative Entropy

$$
s_{\text{TS},t} = \frac{\text{RV}_{7\text{d},t}}{\text{RV}_{30\text{d},t}} - 1, \qquad \mathbb{E}_P\!\left[e^{\theta^* r}(e^r - 1)\right] = 0 \tag{1}
$$

$$
D_{\text{KL}}(Q^* \| P) = \theta^* \mathbb{E}_{Q^*}[r] - \ln \mathbb{E}_P\!\left[e^{\theta^* r}\right], \qquad m_{\text{dial},t} = 1 - c_{\max} \cdot \mathbf{1}\!\left(s_{\text{TS},t} > \tau_{\text{TS}} \;\lor\; D_{\text{KL},t} > \tau_{\text{KL}}\right) \tag{2}
$$

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $s_{\text{TS},t}, \tau_{\text{TS}}$ | Causal `7d/30d` volatility term-structure backwardation slope and frozen threshold (`0.25`) |
| $\theta^*, Q^*$ | Exact damped Newton–Raphson Esscher tilting parameter and Minimal Entropy Martingale Measure |
| $D_{\text{KL}}(Q^* \ | P), \tau_{\text{KL}}$ |
| $c_{\max}$ | Maximum precursor risk-dial exposure cut (`0.55`) |

## 5. Governance & Research Firewall

- **Status:** REJECT (Tier D) — Objective-1 FAIL (p_IUT (30d) = 0.9843, p_Holm (M_R13=8) = 1.0000, p_RW (30d) = 0.9925); Objective-2 NOT_QUALIFIED (1/5). Strict Pre-2025 Provenance & Empirical Result: Enforced holdout_rows_parsed == 0 via causal PROVENANCE_CAUSAL_PRE2025_HAR_MEMM_PROXY (42 precursor steps, mean_memm_kl = 0.0171, mean_risk_dial = 0.9599, Brier 0.01483) plus quarantined prospective Deribit public snapshot (BTC DVOL 60.98, ETH DVOL 66.69, OTM Put-Call skew +13.61/+13.63 vol pts); proxy dial did not reduce MaxDD_1m (42.38% vs 41.00% no-dial).
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Holdout Discipline:** Subject to the Black Candle Research pre-2025 holdout firewall and purged walk-forward validation protocol.
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **Akyıldırım, E., Corbet, S., Lucey, B. M., & Şensoy, A. (2019).** *The Relationship Between Implied Volatility and Cryptocurrency Returns.* (DOI: `10.1016/j.frl.2019.06.010`)
2. **Baillie, R. T., Calonaci, F., Cho, D., & Rho, S. (2019).** *Long Memory, Realized Volatility and HAR Models.*
3. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.* (DOI: `10.3905/jpm.2014.40.5.094`)
4. **Romano, J. P., & Wolf, M. (2005).** *Stepwise Multiple Testing as Formalized Data Snooping.* (DOI: `10.1111/j.1468-0262.2005.00615.x`)
5. **Politis, D. N., & White, H. (2004).** *Automatic Block-Length Selection for the Dependent Bootstrap.* (DOI: `10.1081/ETC-120028836`)
6. **Patton, A., Politis, D. N., & White, H. (2009).** *Correction to 'Automatic Block-Length Selection for the Dependent Bootstrap'.* (DOI: `10.1080/07474930802459016`)
7. **Frittelli, M. (2000).** *The Minimal Entropy Martingale Measure and the Valuation Problem in Incomplete Markets.* Mathematical Finance, 10(1), 39–52 (DOI: `10.1111/1467-9965.00079`).
8. **Corsi, F. (2009).** *A Simple Approximate Long-Memory Model of Realized Volatility.* Journal of Financial Econometrics, 7(2), 174–196 (DOI: `10.1093/jjfinec/nbp001`).
9. **Parkinson, M. (1980).** *The Extreme Value Method for Estimating the Variance of the Rate of Return.* Journal of Business, 53(1), 61–65 (DOI: `10.1086/296071`).
10. **Politis, D. N., & Romano, J. P. (1994).** *The Stationary Bootstrap.* J. Am. Stat. Assoc., 89(428), 1303–1313 (DOI: `10.1080/01621459.1994.10476870`).
11. **Holm, S. (1979).** *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics, 6(2), 65–70.
12. **Berger, R. L. (1982).** *Multiparameter Hypothesis Testing and Acceptance Sampling.* Technometrics, 24(4), 295–300 (DOI: `10.1080/00401706.1982.10487790`).

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026priam,
  author      = {{Black Candle Research}},
  title       = {Priam: Round 13 Family L4 — Causal HAR-RV VRP, 7d/30d Term-Structure Inversion \& MEMM Relative-Entropy Tail-Precursor Dial},
  institution = {Black Candle Research},
  number      = {BCR-WP-164},
  series      = {Quantitative Algorithm White Paper Series (06 · Research Algorithms & Rounds 1–18)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/round13-l4-vrp-term-inversion-memm-tail-dial/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-163 Patroclus](./round13-l3-moving-band-kalman-statarb-pod.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-165 Phorcys →](./round13-l5-fdr-pelt-vpoc-avwap-confluence.md)
