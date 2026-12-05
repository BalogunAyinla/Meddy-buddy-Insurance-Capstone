# MediBuddy Insurance Capstone

**Author:** Balogun Abdulateef Ayinla

**Date:** 3rd December 2026


## MeddiBuddy Project Demonstration

Watch the video demonstration of my MeddiBuddy project below.

[▶ Watch MeddiBuddy Project Demo](https://drive.google.com/file/d/1Ae7svgHlKmOtKMq2oYNgYjb8nQBwnHgM/view?usp=sharing)

Analysis of MediBuddy health insurance policy data to find what drives the amount spent per policy, plus a machine learning model that predicts it.

**Result:** a tuned Gradient Boosting model explains about 88% of the variation in charges on unseen policies (R² ≈ 0.88, MAE ≈ ₹2,470).

## Dataset

Two Excel files, merged on `Policy no.` (1,338 policies, no missing values or duplicates):

| File | Columns |
|---|---|
| Price data | Policy no., age, sex, bmi, charges in INR |
| Personal details | Policy no., children, smoker, region |
###  Python Jupyter Notebook
Explore the Python code, data analysis, and implementation of the MeddiBuddy project.

[📓 View MeddiBuddy Jupyter Notebook](https://drive.google.com/file/d/1EmL3k5GUbou5zuR2GAc68NpnT9FBhubH/view?usp=sharing)

Before you commit
Check that both Google Drive files have sharing permission set to Anyone with the link → Viewer.

Your README will now give reviewers access to both your project demonstration and notebook.

You're building a good project portfolio!
## Business questions and findings

| # | Question | Finding |
|---|---|---|
| 1 | Does gender matter? | Males average ₹13,957 vs ₹12,570 for females (p = 0.036), but the gap is small and mostly explained by more male smokers (23.5% vs 17.4%). Gender should not be a constraint. |
| 2 | Average spend per policy | ₹13,270 on average (median ₹9,382). A few very large claims pull the mean up. |
| 3 | Separate policies by region? | Southeast is highest (₹14,735), southwest lowest (₹12,347), p = 0.031. The southeast also has the most smokers (25.0%) and highest BMI (33.4), so separate regional policies are not needed. |
| 4 | Do dependents matter? | Charges rise modestly from 0 to 3 children (p = 0.0035). Groups with 4–5 children are too small to trust. A minor pricing factor only. |
| 5 | Does BMI help estimate claims? | Weak-to-moderate link (r = 0.198). The effect is concentrated among smokers: obese smokers average ₹41,693, about double other smokers. |
| 6 | Does smoking status matter? | Yes. Smokers average ₹32,050 vs ₹8,434 for non-smokers (about 3.8x, p ≈ 0). The strongest cost driver. |
| 7 | Does age create a barrier? | Charges rise steadily with age, from ₹9,087 (18–25) to ₹18,796 (56–65). Use age-banded premiums rather than refusing cover. |
| 8 | Can BMI justify discounts? | Among non-smokers BMI has little effect (₹7,735 normal vs ₹8,853 obese), so only small discounts apply. BMI pricing matters mainly for smokers. |

## Machine learning model

Data prep: one-hot encoding of sex, smoker and region; 80/20 train/test split (1,070 / 268), `random_state=42`.

| Model | R² | MAE (₹) | RMSE (₹) |
|---|---|---|---|
| Linear Regression (baseline) | 0.784 | 4,181 | 5,796 |
| Random Forest | 0.865 | 2,550 | 4,576 |
| Gradient Boosting | 0.879 | 2,443 | 4,330 |
| **Gradient Boosting (tuned)** | **0.880** | **2,470** | **4,323** |

- **Validation:** 5-fold cross-validation, mean R² of 0.747 (Linear Regression), 0.836 (Random Forest) and 0.855 (Gradient Boosting). Gradient Boosting was best in every fold.
- **Tuning:** GridSearchCV (5-fold) chose `learning_rate=0.05`, `max_depth=3`, `min_samples_leaf=20`, `n_estimators=100`. Accuracy was almost unchanged, so the default model was already near-optimal, but the tuned version is more regularized.
- **Feature importance (most to least):** smoker, BMI, age, children, then region and sex, which contribute very little.

## Recommendations

1. Price policies mainly on smoking status, age and BMI.
2. Do not restrict or separate policies by gender or region.
3. Offer non-smoker discounts and consider smoking-cessation programmes.
4. Apply BMI-based loadings or discounts mainly within the smoker group.
5. Use the model to estimate expected claims for new applicants, and treat very expensive cases with caution, since the model is less accurate there.

## Limitations

- Only 1,338 policies, and some groups are small (4–5 children, underweight BMI).
- The model is less accurate for the very highest claims.
- The analysis shows association, not proof of cause.

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Upload both Excel files so the file names match those used in the notebook.
3. Run all cells (Colab: Runtime → Run all).

## Tools

Python, pandas, numpy, matplotlib, seaborn, scipy, scikit-learn, Google Colab.
