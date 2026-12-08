# AI Tool Adoption Among Developers — Stack Overflow Survey 2024

> Exploratory analysis and predictive modeling of AI tool adoption using the Stack Overflow Developer Survey 2024.

---

## Project Overview

This project analyzes how technology professionals adopt AI tools based on their role, experience, age, and country. It combines an exploratory data analysis (EDA) with a classification model to answer one question:

**Can we predict whether a developer uses AI tools based on their profile?**

**Short answer:** only weakly. Profile variables carry some signal (ROC-AUC 0.64 vs 0.50 for a random guess), but most of the variation in AI adoption is not explained by age, role, experience, or country.

---

## Dataset

- **Source**: [Stack Overflow Developer Survey 2024](https://survey.stackoverflow.co/)
- **Size**: 65,437 respondents, 114 variables
- **AI variables used**: `AISelect` (current AI usage), `AISent` (sentiment), `AIBen` (expected benefits), `AIThreat` (perceived job threat), `AIAcc` (trust in accuracy)
- **Profile variables used**: `Age`, `YearsCode`, `YearsCodePro`, `DevType`, `Country`, `EdLevel`, `OrgSize`, `RemoteWork`

The raw CSV is not included in this repo because of its size (see [How to run](#how-to-run)).

---

## Analysis Structure

| Section | Description |
|---------|-------------|
| 1.1–1.5 | Data loading, structure, missing values, key variables |
| 1.6–1.7 | Univariate analysis: age, country, languages, AI variables |
| 1.8–2.0 | AI adoption, sentiment and threat perception by age group |
| 2.1 | AI adoption and trust by coding experience |
| 2.2 | AI adoption and sentiment by country (top 10) |
| 2.3 | AI adoption and sentiment by developer type |
| 3.1–3.3 | Predictive modeling: baseline, Logistic Regression, Random Forest, XGBoost |

---

## Key Findings

- **Adoption is mainstream**: 61.8% of respondents already use AI tools in their development process.
- **Less experienced developers adopt more**: 72.3% adoption among developers with 0–2 years of coding vs 49.2% among those with 20+ years.
- **Experience is associated with lower trust**: more experienced developers report less trust in AI accuracy and lower usage. This is a correlation, not a causal effect.
- **Few see AI as a job threat**: only 11–13% answer "Yes" across the main age groups.
- **Country differences are notable**: Ukraine (72.3%), India (67.9%) and Brazil (66.0%) show higher adoption than the USA (54.2%) and the UK (50.7%).
- **Front-end developers** show the highest adoption (69.1%) and positive sentiment (75.6%) among the top 10 roles.

---

## Predictive Model

**Target**: `AISelect` → 1 = currently uses AI, 0 = does not (includes "No, but I plan to soon").

**Best model**: Logistic Regression v2 (One-Hot Encoding + Pipeline), ROC-AUC **0.638**.

| Model | Accuracy | F1 | ROC-AUC |
|-------|----------|----|---------|
| Baseline (always predicts "uses AI") | 0.616 | 0.762 | 0.500 |
| Logistic Regression v1 (Label Encoding) | 0.589 | 0.667 | 0.602 |
| Random Forest v1 | 0.584 | 0.679 | 0.569 |
| **Logistic Regression v2** | 0.600 | 0.659 | **0.638** |
| Random Forest v2 | 0.589 | 0.634 | 0.628 |
| XGBoost | 0.596 | 0.644 | 0.633 |

**How to read this table**

- Because classes are imbalanced (≈62% adopters), **accuracy is not a useful metric here**: a model that always predicts "uses AI" already reaches 0.616. Models were trained with `class_weight="balanced"`, so they trade some accuracy for detecting non-adopters.
- **ROC-AUC is the main metric**. All models beat the baseline (0.50), but the gain is modest.
- Moving from Label Encoding to One-Hot Encoding was the main improvement (0.602 → 0.638). More complex models (Random Forest, XGBoost) did not outperform the linear model with the current features and default settings.

**Interpretation**: developer profile alone has limited predictive power for AI adoption. Other factors not measured in these variables (for example, team practices or tool availability at work) likely play a role, but this dataset does not allow testing that.

---

## Limitations

- **Sample bias**: respondents are Stack Overflow users who chose to answer the survey. Results may not represent all developers.
- **Correlation, not causation**: group differences (age, experience, country) are descriptive.
- **Simplifications**: only the first listed `DevType` is used, countries outside the top 15 are grouped as "Other", and text values in `YearsCode` ("Less than 1 year", "More than 50 years") are dropped during numeric conversion.
- **Validation**: results come from a single 80/20 train/test split, without hyperparameter tuning or cross-validation.

---

## Next Steps

- Add 5-fold cross-validation and basic hyperparameter tuning.
- Test attitudinal variables (`AISent`, `AIAcc`) and language stack as features.
- Keep the text values of `YearsCode` instead of dropping them.

---

## How to run

1. Download the 2024 survey results from [survey.stackoverflow.co](https://survey.stackoverflow.co/).
2. Place `survey_results_public.csv` in the root folder of this repo.
3. Install dependencies and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook ai_adoption_analysis.ipynb
```

---

## Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · XGBoost · Jupyter

---

## Author

**Diego Acosta** — BI Manager & Data Science student
[LinkedIn](https://www.linkedin.com/in/diego-omar-acosta) | [GitHub](https://github.com/dieeacosta)

*MIT License*
