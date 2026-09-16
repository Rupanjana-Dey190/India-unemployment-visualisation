# 📊 India State/UT Unemployment Rate Analysis (2019–2024)

An end-to-end Python data processing, reshape, and exploratory data analysis (EDA) project analyzing unemployment trends across Indian States and Union Territories (UTs) over a 5-year period (2019–20 to 2023–24).

---

## 📌 Project Overview

This repository processes official macroeconomic dataset (`RS_Session_266_AU_155_C_to_D_ii.csv`)

### Key Objectives:
- **Data Cleaning & Normalization**: Format string attributes, handle missing state observations, and eliminate leading/trailing whitespace.
- **Aggregations & Isolation**: Separate the `All India` aggregate benchmarking row from state and UT records to avoid statistical skew.
- **Tidy Data Transformation**: Reshape multi-column financial year features into a long-format structure using Pandas `pd.melt()`.
- **Data Visualization**: Generate insights on regional unemployment distribution and time-series national trajectories using `matplotlib` and `seaborn`.

---

## Structure

```text
.
├── RS_Session_266_AU_155_C_to_D_ii.csv   # Raw input dataset
├── Python_project(Github).ipynb          # Data processing & visualization script
└── README.md                             # Documentation
