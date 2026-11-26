# brfss2023-stroke-pattern-recognition
Applied Pattern Recognition Project: Decision Boundary Sensitivity &amp; Algorithmic Bias on BRFSS 2023 Stroke Data

# Evaluating Decision Boundary Sensitivity & Algorithmic Bias in Stroke Prediction (BRFSS 2023)

Applied Pattern Recognition final project evaluating Cost-Sensitive $L_2$ Logistic Regression, Asymmetric Soft-Margin Linear/RBF SVM, and Mixed Naive Bayes on the 2023 CDC BRFSS dataset ($N = 431,849$; 95.75% No Stroke : 4.25% Stroke).

## Repository Contents
- `full_code.ipynb` — Complete Jupyter Notebook (preprocessing, 5-fold stratified CV, PCA, custom cost-sensitive models, threshold sweeps, and EOD fairness audit)
- `PR_Project_report.pdf` — Final 4-page IEEE conference report
- `presentation_slides.pdf` — presentation slide deck
- `brfss2023_clean.csv.zip` — Cleaned 31-predictor cohort ($N = 431,849$)

## Raw Data Access
- **Hosted in this repository:** Download `LLCP2023XPT.zip` from the [**Releases (`v1.0-data`)**](../../releases) tab and unzip it into the notebook folder to run Phase 1 from scratch.
- **Official CDC Source:** [CDC BRFSS 2023 Annual Survey Data](https://www.cdc.gov/brfss/annual_data/annual_2023.html)

## How to Run
```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn jupyter
jupyter notebook Stroke_PR_Fairness_2023.ipynb
