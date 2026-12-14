# Context-Aware Hematological Intelligence I: Utility and Discordance of Iron Biomarkers in Anemia

Analysis code for Paper I of the *Context-Aware Hematological Intelligence* (CAHI) series.

**Notebook:** `ferritin_R.ipynb`

## Overview
This notebook measures how often three iron biomarkers disagree, and how useful each one is for classifying anemia, in US adults. The data come from three NHANES cycles (2013–2018). The biomarkers are serum ferritin, transferrin saturation (TSAT) and soluble transferrin receptor (sTfR).

## Data
- **Source:** National Health and Nutrition Examination Survey (NHANES), 2013–2014, 2015–2016 and 2017–2018, from the CDC National Center for Health Statistics: https://wwwn.cdc.gov/nchs/nhanes/
- NHANES data are public and de-identified. The notebook downloads them directly, so no data files are included in this repository.
- **Analytic sample:** 5,066 non-pregnant adults (age ≥ 18 years) with complete ferritin, TSAT and sTfR measurements.

## Workflow
| Step | Description | Language |
|---|---|---|
| 1 | Download and merge NHANES XPT files (demographics, CBC, iron panel, CRP, glycaemic markers, BMI). Exclude pregnant participants. Writes `NHANES_iron_no_pregnant.csv` and a missingness report. | Python |
| 2 | Apply the adult filter (≥ 18 y) and biomarker completeness checks. Writes `NHANES_iron_adult.csv`. | Python |
| 3 | Classify anemia with logistic regression, random forest, SVM and XGBoost on demographic and iron-biomarker feature sets (stratified 10-fold CV, F1). | Python |
| 4 | Compute the change in AUC for each biomarker within strata of CRP (≤ 3 / > 3 mg/L), diabetes (HbA1c ≥ 6.5% or glucose ≥ 126 mg/dL) and BMI (< 30 / ≥ 30). | Python |
| 5 | Run SHAP analysis on the logistic regression model. | Python |
| 6 | Estimate survey-weighted anemia prevalence and pairwise biomarker discordance with 95% CIs, using MEC weights pooled across three cycles (weight / 3), PSU and strata. | R |
| 7 | Test differences across strata with design-based Wald tests and adjust for multiple comparisons. | R |
| 8 | Compute survey-weighted incremental R² for hemoglobin, plot feature importance and draw the participant flow diagram. | R |

**Definitions**
- Anemia (WHO): Hb < 13 g/dL in men and < 12 g/dL in women.
- Biomarker cut-offs: ferritin < 30 ng/mL, TSAT < 20%, sTfR > 4.4 mg/L.

## Requirements
- **Python ≥ 3.9:** `pandas`, `numpy`, `requests`, `scikit-learn`, `xgboost`, `shap`, `matplotlib`, `seaborn`
- **R ≥ 4.2:** `survey`, `dplyr`, `ggplot2`, `pROC`, `grid`

## Usage
1. The notebook was developed in Google Colab and contains both Python and R cells.
2. Run the Python cells in a Python runtime and the R cells in an R runtime (or through `rpy2`).
3. Run the cells in order. Steps 1–2 create the CSV files that every later step reads.
4. File paths default to `/content/`. Change them if you run the notebook locally.

## Outputs
- Intermediate datasets: `NHANES_iron_no_pregnant.csv`, `NHANES_iron_adult.csv`
- Results tables: prevalence, discordance and model performance
- Figures: F1 and AUC plots, SHAP summary, `hgb_variance_weighted.pdf`, `feature_importance_weighted.pdf`, participant flowchart

## Citation
If you use this code, please cite:
Adhya A, Banerjee N, Chatterjee P. Context-Aware Hematological Intelligence: I. Utility and Discordance of Iron Biomarkers in Anemia. *ACS Digital Medical Engineering* (submitted).

## Contact
Prathit Chatterjee (corresponding author): prathit.chatterjee@ihub-data.iiit.ac.in
