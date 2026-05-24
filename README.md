# Homework 2 — Regression and Classification: Error Analysis

**Student:** Yair Levin  
**Student ID:** 323964023  
**Course:** Introduction to Data Science  
**Instructor:** Dr. Uri Itai  
**TA:** Gabriella Vagner

## Main submission file
Open and review:

`HW2_Ames_Error_Analysis_Yair_Levin_FINAL_executed.ipynb`

This notebook is already executed and includes all outputs, tables, plots, interpretations, and final reflections.

## Dataset
The notebook expects the dataset file:

`iowa.csv`

in the same folder as the notebook.

## Supporting files
- `HW2_Ames_Error_Analysis_Yair_Levin_FINAL_report.html` — static rendered report for convenient viewing.
- `figures/` — all generated plots saved as PNG files.
- `outputs/` — exported CSV tables used in the analysis.

## How to run
Install the Python packages listed in `requirements.txt`, then run all notebook cells from top to bottom. The notebook uses 5-fold cross-validation and may take a few minutes to run because it trains several models.

## Notes
The work follows the assignment requirement that all model analyses use k-fold cross-validation. Detailed error analysis is based on out-of-fold predictions, so every prediction analyzed was made on data that was not used to fit that fold's model.
