[← Series Index](./README.md) · [Master Index](../../INDEX.md) · [About Black Candle](../../README.md) · [Download C3 PDF](./pdf/BCR_Hecate.pdf) · [Web Reader](https://blackcandle.xyz/algorithm-papers/ds-rvt-v1-v2-v3/)

# BCR-WP-041 · Hecate

**DS-RVT v1 / v2 / v3 (Daily Parkinson Range Volatility-Target Series)**

*Hecate — The Triple-Horizon Volatility-Target Watcher*

| Field | Value |
| --- | --- |
| **Paper ID** | `BCR-WP-041` |
| **Designation** | **Hecate** |
| **Series** | [04 · Standalone Series & Rotation Rules](./README.md) |
| **Decision Clock** | 1d completed UTC days, evaluated at 04:00 UTC (DECISION_OFFSET = 14400s), quote window 04:01–08:00 UTC |
| **Universe** | BTC/USD Kraken spot |
| **Formal Equations** | 4 |
| **Governance** | Spot-Only · Paper / Shadow Only (`LIVE_ENABLED = False`) |
| **Release** | `2026-12-30-r1` (Institutional Public Edition) |
| **Formats** | [Download C3 PDF](./pdf/BCR_Hecate.pdf) · [Read on blackcandle.xyz](https://blackcandle.xyz/algorithm-papers/ds-rvt-v1-v2-v3/) |

> **Public Edition Scope:** This monograph is published under Black Candle Research’s Institutional White Paper Policy. Complete mathematical formulations, symbol definitions, deterministic specifications, governance invariants, and academic citations are disclosed in full; proprietary execution source code, frozen live parameter defaults, and private capital/replay figures are redacted. Research publication only—not investment advice or brokerage authority.

## 1. Overview

DS-RVT (Daily Volatility-Band Trend with Parkinson Range Volatility Targeting) is a three-generation standalone daily BTC/USD paper strategy series (`v1`, `v2`, `v3`). `v1` implements the `#675` baseline with a 100-day volatility-band hysteresis trend and `25%` annual volatility target (`±20 pp` rebalance deadband, permanent `20%` drawdown buy-halt). `v2` mitigates premature halt-latching by lowering target vol to `20%`, capping target weight at `50%`, tightening the rebalance deadband to `8 pp`, adopting a fast/slow volatility envelope (`max(slow_60d, short_20d_range, realized_20d)`), and applying a linear drawdown taper from `6%` to `15%` DD. `v3` keeps `v2` sizing and replaces the single 100-day trend with a majority vote across three independent volatility-band horizons (`100d`, `125d`, `150d`) reconstructed from a 200-day contiguous history.

## 2. Algorithm Specification

- **Inputs & Warmup:** Consecutive completed UTC daily bars `(ts, H, L, C)` ending at midnight UTC (`100` days for `v1`/`v2`, `200` contiguous days for `v3`, starting no earlier than `2026-10-01 UTC`).
- **Direction Signal (Hysteresis Volatility-Band Crossing):**
- `v1` & `v2`: Single `MA = 100` day SMA with `±1.0 × σ_Parkinson,60` band. Long when $`C \gt \text{SMA}_{100}(1 + \sigma_{60})`$, flat when $`C \lt \text{SMA}_{100}(1 - \sigma_{60})`$, unchanged inside the band.
- `v3`: Independent reconstruction of three horizons $`m \in \{100, 125, 150\}`$ inside the 200-day window. If any horizon is unknown, emit no decision; otherwise `signal_long = (sum(votes) >= 2)`.
- **Position Sizing & Rebalance Deadband:**
- `v1`: `target_vol = 0.25`, `cap = 1.00`, `min_exposure = 0.01`, `band = 0.20`, slow 60d Parkinson vol only, no drawdown taper.
- `v2` & `v3`: `target_vol = 0.20`, `cap = 0.50`, `min_exposure = 0.01`, `band = 0.08`, fast volatility envelope $`\sigma_{\text{fast}} = \max(\sigma_{60,\text{Park}},\; \sigma_{20,\text{Park}},\; \sigma_{20,\text{close}})`$, plus drawdown taper `clip((0.18 - DD)/0.12, 0.25, 1.00)` (full through `6%` DD, linear to `25%` at `15%+` DD).
- **Execution, Permanent Halt & Exit Rules:** Fresh quote `>= 60s` after `04:00 UTC` and `< 08:00 UTC`, quote age `<= 15s`, spread `<= 8 bps`. Ordinary exit when `signal_long` flips `False` (`target_weight = 0.0`, bypasses rebalance band). Account drawdown $`\ge 20\%`$ **permanently blocks new buys** (sells remain unconditionally available).

## 3. Mathematical Formulation

**Parkinson Daily Range Volatility ($`n \in \{20, 60\}`$):**

```math
h_n^2 = \frac{1}{n}\sum_{j=0}^{n-1} \frac{\ln^2(H_{t-j} / L_{t-j})}{4 \ln 2}, \qquad \sigma_n = \sqrt{h_n^2}, \qquad \sigma^{\text{ann}}_n = \sigma_n \sqrt{365} \tag{1}
```

**Volatility-Band Trend Hysteresis State ($`m \in \{100\}`$ for v1/v2; $`m \in \{100, 125, 150\}`$ for v3):**

```math
s_t^{(m)} = \begin{cases} 1 & \text{if } C_t > \text{SMA}_{m,t}(1 + \sigma_{60,t}) \\ 0 & \text{if } C_t < \text{SMA}_{m,t}(1 - \sigma_{60,t}) \\ s_{t-1}^{(m)} & \text{otherwise} \end{cases}, \qquad S_t^{\text{v3}} = \mathbf{1}\!\left\{\sum_{m \in \{100,125,150\}} s_t^{(m)} \ge 2\right\} \tag{2}
```

**Fast Volatility Envelope, Drawdown Taper & Target Weight (v2/v3):**

```math
\sigma^{\text{fast}}_t = \max\!\left(\sigma^{\text{ann}}_{60,t},\; \sigma^{\text{ann}}_{20,t},\; \operatorname{sd}_{20}(r)\sqrt{365}\right), \qquad \text{taper}_t = \operatorname{clip}\!\left(\frac{0.18 - \text{DD}_t}{0.12},\; 0.25,\; 1.00\right) \tag{3}
```

```math
w^*_t = \begin{cases} 0 & \text{if } S_t = 0 \\ \operatorname{clip}\!\left(\frac{0.20}{\sigma^{\text{fast}}_t},\; 0.01,\; 0.50\right) \cdot \text{taper}_t & \text{if } S_t = 1 \end{cases} \tag{4}
```

Rebalance triggers if $`w^*_t = 0 \lt u_t`$, $`u_t = 0 \lt w^*_t`$, or $`\vert w^*_t - u_t\vert \gt 0.08`$ (`0.20` for v1).

## 4. Symbol Glossary

| Symbol | Meaning |
| --- | --- |
| $`h_n^2, \sigma_n`$ | Parkinson $`n`$-day high-low range variance and daily standard deviation |
| $`s_t^{(m)}`$ | Binary hysteresis trend state for SMA horizon $`m \in \{100, 125, 150\}`$ |
| $`\sigma^{\text{fast}}_t`$ | Conservative annualized volatility envelope combining 60d Parkinson, 20d Parkinson, and 20d close log-return SD |
| $`\text{DD}_t`$ | Prior-peak account drawdown standardized notional - W_t / W_{\max,t}$ (`>= 0.20` permanently latches buy-pause) |
| $`w^*_t, u_t`$ | Target BTC weight and current pre-fill BTC weight |

## 5. Governance & Research Firewall

- **Status:** Isolated forward paper observation (v3 observed separately; LIVE_ENABLED = False, RELEASE_APPROVED = False)
- **Execution Boundary:** Strictly spot-only and paper/shadow-only (`LIVE_ENABLED = False`, `RELEASE_APPROVED = False`).
- **Public Edition Redaction:** Raw execution code, frozen live parameter constants, private repository paths, and internal replay dollar figures are excluded from public white papers.
- **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International ([CC BY-NC-ND 4.0](../../LICENSE)).

## 6. Academic References

1. **In-Repo PDF:** Moreira & Muir (2017) — *Volatility-Managed Portfolios*
2. **In-Repo PDF:** Cederburg et al. (2020) — *On the Performance of Volatility-Managed Portfolios*
3. **In-Repo PDF:** Moskowitz, Ooi & Pedersen (2012) — *Time Series Momentum*
4. **In-Repo Bot Doc / Report:** DS-RVT v3 Paper Observation Contract
5. **In-Repo Bot Doc / Report:** DS-RVT Multi-Horizon Experiment Report (`research/quant-v3/ds/`)
6. **External Citation:** Parkinson, M. (1980). The extreme value method for estimating the variance of the rate of return. *Journal of Business*, 53(1), 61–65. DOI: `10.1086/296071`.

## 7. Citation (BibTeX)

```bibtex
@techreport{blackcandle2026hecate,
  author      = {{Black Candle Research}},
  title       = {Hecate: DS-RVT v1 / v2 / v3 (Daily Parkinson Range Volatility-Target Series)},
  institution = {Black Candle Research},
  number      = {BCR-WP-041},
  series      = {Quantitative Algorithm White Paper Series (04 · Standalone Series & Rotation Rules)},
  year        = {2026},
  month       = {December},
  url         = {https://blackcandle.xyz/algorithm-papers/ds-rvt-v1-v2-v3/},
  note        = {Public Archive: https://github.com/BlackCandleResearch/algorithm-papers}
}
```

---

[← BCR-WP-040 Lynceus](./bc-668-five-portfolios.md) · [Series Index](./README.md) · [Master Index](../../INDEX.md) · [BCR-WP-042 Cerberus →](./kronos-downside-gate.md)
