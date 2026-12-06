# EU-MRV Maritime Emission Intensity & LP Coefficient Calibration

End-to-end data cleaning, exploratory analysis, and emission coefficient calibration pipeline built on **EU-MRV maritime reporting data (2021–2025)** to establish objective-function parameters ($c_i$) for **Linear Programming (LP)** fleet allocation modeling.

## Overview & Domain Context
Maritime freight operations exhibit substantial variation in fuel burn, cargo payload, voyage distance, and reporting anomalies across vessel segments. Using unweighted averages or naive trimming can distort fleet-level emission accounting. This project structures a repeatable pipeline that:
- Consolidates multi-year EU-MRV datasets (`2021–2025`) with schema standardization and local CSV caching (`eu_mrv_maritime_2021_2025.csv`).
- Reconstructs physical distance and transport work ($\text{ton}\cdot\text{nm}$) alongside emission intensity ($\text{g CO}_2/\text{ton}\cdot\text{nm}$).
- Applies segment-level outlier handling (`groupby('ship_type')`) so high-intensity segments are not over-trimmed globally.
- Compares candidate emission coefficients ($c_i$) across vessel segments and adopts the **Transport-Work Weighted Mean (`weighted_ci`)** in alignment with **ISO 14083** logistics emissions accounting principles.

## Vessel Segment Emission Coefficients (2021–2025)
Summary of calibrated candidate coefficients across major cargo segments:

| Ship Type | Vessels / Records | Arithmetic Mean | Median ($c_i$) | Transport-Work Weighted Mean (`weighted_ci`) |
| :--- | :---: | :---: | :---: | :---: |
| General cargo ship | 2,299 | 48.59 | 26.40 | **18.92** |
| Container ship | 9,697 | 24.09 | 17.99 | **11.17** |
| Chemical tanker | 6,825 | 21.56 | 16.08 | **6.89** |
| Oil tanker | 9,041 | 12.69 | 8.32 | **6.37** |
| Bulk carrier | 17,713 | 10.33 | 8.32 | **5.96** |

## Methodology & Key Takeaways
- **Segment-Aware Cleaning:** Filtering and 99th-percentile trimming are computed per `ship_type` to respect structural differences between vessel categories.
- **Distribution vs. Macro Accounting:** While **median** values capture typical per-report central tendency under heavy right-skewness, **Transport-Work Weighted Mean (`weighted_ci`)** better reflects macro cargo transport work ($\text{ton}\cdot\text{nm}$) and mitigates small-vessel size bias when setting LP objective coefficients ($\min Z = \sum c_i x_i$).
- **LP Modeling Caveats:** Linear per-segment coefficients serve as a baseline formulation and should be paired with cargo-compatibility constraints, fleet capacity limits, and non-linear speed-fuel dynamics in downstream optimization.

## Repository Structure
- `*.ipynb` — Data ingestion, validation, segment-wise cleaning, visual diagnostics, and LP coefficient calculation.
- `.gitignore` — Excludes raw `.xlsx` spreadsheets, local environment artifacts, and temporary files.

## Status & Next Steps
- Completed multi-year data consolidation, cleaning pipeline, and baseline `weighted_ci` calibration.
- Next steps: finalize remaining diagnostic visualizations ($H_3$–$H_6$) and formulate/solve the Linear Programming optimization model with explicit operational constraints.