# SWYNEX – Google Play Store Data Cleaning & Preparation

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

## Overview
This project cleans and prepares the Google Play Store Apps dataset so it is reliable for analysis and visualization. It was completed as **Task 1** of my data analytics internship with **SWYNEX Technologies**.

The workflow covers data inspection, deduplication, removal of corrupted records, missing-value treatment, type conversion, unit standardization, and final validation.

## Dataset
| Attribute | Details |
|---|---|
| **Source** | [Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps) |
| **Original Records** | 10,841 |
| **Final Records** | 10,357 |
| **Columns** | 13 |

## Tools & Technologies
- **Python**
- **Pandas**
- **NumPy**
- **Jupyter Notebook**

## Data Cleaning Methodology
1. **Data Inspection:** Reviewed dataset structure, columns, and data types.
2. **Deduplication:** Identified and removed 483 duplicate records.
3. **Corrupted Record Removal:** Identified and removed one malformed record.
4. **Missing Value Treatment:**
   - **Rating:** Imputed with the median.
   - **Type, Content Rating:** Imputed with the mode.
   - **Current Ver, Android Ver:** Filled with `"Unknown"`.
   - **Size:** Unavailable values were intentionally left as missing rather than estimated.
5. **Type Conversion:** Converted `Reviews`, `Installs`, and `Price` to numeric formats.
6. **Unit Standardization:** Normalized app size values to megabytes (MB).
7. **Date Parsing:** Converted `Last Updated` to datetime format.
8. **Validation:** Verified the integrity and consistency of the cleaned dataset.

## Before & After Summary
| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Records | 10,841 | 10,357 |
| Columns | 13 | 13 |
| Duplicate Rows | 483 | 0 |
| Corrupted Records | 1 | 0 |

## Final Validation Results
| Check | Result |
|---|---|
| Final dataset shape | 10,357 rows × 13 columns |
| Duplicate rows | 0 |
| Invalid ratings | 0 |
| Negative reviews | 0 |
| Negative installs | 0 |
| Negative prices | 0 |
| Invalid categories | 0 |
| Invalid types | 0 |
| Remaining missing values | 1,526 (all in `Size`) |

> **Note:** The remaining missing values in `Size` are apps listed as "Varies with device" in the source data. They were kept as missing to avoid inaccurate assumptions.

## Project Structure
```text
SWYNEX-Data-Cleaning-Preparation/
├── data_cleaning.ipynb
├── googleplaystore.csv
├── cleaned/
│   └── googleplaystore_cleaned.csv
├── screenshots/
└── README.md
```

## Deliverables
- Jupyter Notebook documenting the complete cleaning workflow
- Cleaned dataset (`googleplaystore_cleaned.csv`)
- Final validation results

## How to Run
1. Clone the repository.
2. Download `googleplaystore.csv` from Kaggle and place it in the project folder, next to the notebook.
3. Open `data_cleaning.ipynb` in Jupyter Notebook and run all cells.
4. The cleaned dataset is saved to `cleaned/googleplaystore_cleaned.csv`.

## Author
**Sabbir Hossain**
Aspiring Data Analyst | Python | SQL | Power BI
