# Predicting Hourly Building Electricity Consumption Using Historical Readings

**Course:** ISE-291: Introduction to Data Science (Term 261)
**Team:** The Triple Phase

## Overview
This project studies hourly electricity use for 20 buildings across five BDG2 sites and builds models that predict the next hour's consumption (`electricity_kwh`) from past readings, weather, and building/schedule information.

## What's inside
| File | Description |
|---|---|
| `ISE291_Final_Report.ipynb` | Full report: data quality checks, exploratory analysis, modeling, and evaluation |
| `electricity.csv` | Dataset (43,680 hourly rows) |
| `requirements.txt` | Python packages needed to run the notebook |

## Methods
- Data audit: missing values, invalid weather values, duplicates, and outliers
- Feature construction: 1-hour, 24-hour, and 168-hour lag readings plus a building-hour category
- Models: OLS, Ridge, and LASSO regression
- Calibration by primary building use, with training, calibration, validation, and test periods

## How to run
1. Clone this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Keep `electricity.csv` in the same folder as the notebook.
4. Open the notebook in Jupyter and run all cells (`Kernel > Restart & Run All`).

The notebook saves its outputs in a `results/` folder.

## Team
See the cover page inside the notebook for team members and their contributions.
