# Video Games as a Predictor of School Grades

An OLS regression analysis of how gaming, study, sleep, and stress habits relate to academic performance, using a dataset of 8,000 student observations.

**Course:** EC 3322 – Economic Statistics, Cal Poly Pomona
**Authors:** Kyle Lam, Xiyang Li, Oliver Peake
**Date:** May 2026

## Live Report
[View the rendered analysis](https://olip1998.github.io/gaming-grades-regression/)

## Source Code
[View the R/Quarto source (.qmd)](https://github.com/OliP1998/gaming-grades-regression/blob/main/econ_stats_final.qmd)

## Summary
This project models student grades (0–100) as a function of daily gaming, study, and sleep hours and self-reported stress, using a public Kaggle dataset of 8,000 students.

- **Variable selection:** Screened predictors with a correlation matrix. Dropped `addiction_score` because it was highly collinear with `gaming_hours` (r = 0.91).
- **Model 1** (gaming, study, stress): R² = 0.835, residual standard error 9.09 points.
- **Model 2** (adds sleep): R² = 0.891, residual standard error 7.39 points. This is the final model.

## Key Findings (Model 2)
All predictors are statistically significant at the 5% level. Holding the other variables constant:
- Each additional daily hour of gaming → **−4.98** grade points
- Each additional daily hour of studying → **+6.13** grade points
- Each additional nightly hour of sleep → **+3.95** grade points
- The sign on stress flips from negative to positive once sleep is controlled for, likely because of its correlation with sleep (r ≈ −0.27). It should be interpreted with caution.

## My Contribution
This was a collaborative group project. My primary focus was the regression modeling: specifying the models, diagnosing and resolving multicollinearity, and selecting the final specification. I also wrote and formatted the report.

## Tools
R, Quarto, dplyr, ggplot2, corrplot, janitor
