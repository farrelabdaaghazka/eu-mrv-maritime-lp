# EU-MRV Maritime Emission Calibration & Multi-Commodity Fleet Optimization

End-to-end data sanitation, statistical diagnostics, ISO 14083 Tank-to-Wake emission factor calibration, and multi-commodity Linear Programming (HiGHS) built on five years of official EU THETIS-MRV maritime reporting data (2021–2025).

---

## Overview & Regulatory Context

With the full 100% phase-in of **EU ETS** obligations for covered maritime emissions in 2026—and the upcoming 2027 expansion of **EU-MRV** reporting to smaller general cargo vessels (400–5,000 GT)—carbon intensity has shifted from an annual ESG disclosure into a direct voyage operating liability.

Benchmarking fleet performance using unweighted arithmetic averages across raw regulatory logs distorts operational reality due to short-sea partial loads and reporting rounding artifacts. This repository provides a reproducible CRISP-DM pipeline that:

1. **Sanitizes & Validates Regulatory Logs:** Consolidates 70,498 raw EMSA records (2021–2025) down to **45,016 verified vessel reports** across five major cargo segments (>5,000 GT) with schema standardization and local CSV caching (`eu_mrv_maritime_2021_2025.csv`).
2. **Enforces Physical Sanity Bounds:** Filters out non-operational reporting artifacts (`sea_time_hours >= 24` and `co2_intensity_g_ton_nm >= 0.5`) alongside segment-aware 98th-percentile (`P98`) upper-tail trimming per `ship_type`.
3. **Tests Six Operational Hypotheses ($H_1$–$H_6$):** Evaluates fleet efficiency gaps, distribution skewness (`9.08`), fuel-to-$\text{CO}_2$ stoichiometry (`3.10 t CO₂/t fuel`, $R^2 = 0.9974$), operational IQR volatility, post-2023 IMO EEXI/CII regulatory impact (`-13.17%` weighted intensity reduction in container ships), and vessel scale decoupling (Spearman $\rho = 0.040$ for total fuel vs. intensity; $\rho = -0.245$ for fuel/nm vs. intensity).
4. **Calibrates Post-2023 ISO 14083 Coefficients ($c_i$):** Computes Tank-to-Wake transport-work weighted emission factors ($\sum \text{CO}_2 / \sum \text{ton}\cdot\text{nm}$) across the post-IMO CII regime (2023–2025).
5. **Solves Multi-Commodity Fleet Allocation (HiGHS LP):** Optimizes compatible cargo allocation under physical hull constraints, commodity segregation, and shallow-port service floors to quantify zero-CAPEX carbon and EU ETS compliance savings.

---

## Calibrated Emission Factors & Multi-Commodity Optimization (Post-2023 Baseline)

Using post-IMO EEXI/CII (2023–2025) verified records calibrated via **ISO 14083 Tank-to-Wake transport-work weighting**, bulk carriers (`6.96 g CO₂/ton·nm`) and oil tankers (`7.21`) outperform general cargo vessels (`18.49`) by **2.66×**.

### Vessel Segment Calibration & Optimization Summary (+15% Fleet Headroom)

| Vessel Segment | Cargo Commodity Group | Post-2023 ISO 14083 $c_i$ ($\text{g CO}_2 / \text{ton}\cdot\text{nm}$) | Annualized Baseline Emissions ($\text{Mt CO}_2$) | Optimized Emissions ($\text{Mt CO}_2$) | Net Abatement ($\text{Mt CO}_2 / \text{yr}$) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Bulk carrier** | Dry Bulk | 6.96 | 33.43 | 34.48 | +1.05 |
| **General cargo ship** | Dry Bulk *(35% short-sea floor)* | 18.49 | 6.66 | 2.33 | -4.33 |
| **Container ship** | Unitized / Container *(isolated)* | 11.29 | 26.81 | 26.81 | 0.00 |
| **Oil tanker** | Liquid Bulk | 7.21 | 11.88 | 12.97 | +1.08 |
| **Chemical tanker** | Liquid Bulk | 15.20 | 6.79 | 5.70 | -1.09 |
| **Total Fleet** | **All 5 Cargo Segments** | — | **85.57** | **82.28** | **-3.29 (-3.84%)** |

### Key Financial & Shadow-Price Takeaways (€80 / ton EU ETS Pricing)
* **Base Scenario (+15% Capacity Headroom):** Reallocating compatible dry bulk and liquid cargo cuts **3.29 million tons of $\text{CO}_2$/year (-3.84%)**, saving **€263.05 million annually** without new vessel CAPEX.
* **Extended Headroom Scenario (+25% Capacity Headroom):** Expanding dual-certified liquid tanker capacity headroom reduces marginal liquid abatement costs by **52.6%** (from `15.20` down to `7.21 t CO₂/M ton·nm`) and unlocks **€379.62 million/year** in compliance savings.

---

## Methodology & Modeling Guardrails

* **System Boundary Transparency:** Follows ISO 14083 transport-work weighting at the Transport Operation Category (TOC) level strictly within the **Tank-to-Wake (TtW)** operational boundary reported by EU-MRV.
* **Multi-Commodity Physical Segregation:** Dry bulk (`Bulk carrier` $\leftrightarrow$ `General cargo ship`), liquid bulk (`Oil tanker` $\leftrightarrow$ `Chemical tanker`), and unitized freight (`Container ship`) are strictly separated so the solver cannot execute physically impossible cargo swaps.
* **Shallow-Port Commercial Floor:** Enforces a minimum **35% operational workload floor** for general cargo vessels to preserve service coverage across shallow coastal and feeder ports inaccessible to deep-draft bulk carriers.

---

## Repository Structure

```text
├── eu_mrv_maritime_2021_2025.csv   # Cleaned & validated 45,016 vessel-year dataset (cached)
├── *.ipynb                         # Full CRISP-DM pipeline: ingestion, EDA (H1–H6), ISO 14083 calibration & HiGHS LP
├── assets/                         # High-resolution (300 DPI) diagnostic & optimization charts
├── README.md                       # Project documentation, methodology & results summary
└── .gitignore                      # Excludes raw EMSA .xlsx files & local environment artifacts
