# Estimating MLB Team Winning Percentage Through Statistical Modeling

## Overview

This project explores the relationship between Major League Baseball team statistics and season-level winning percentage using statistical analysis and machine learning.

## Research Objective

Develop a linear regression model to estimate MLB team winning percentage from season-level statistical indicators and compare its performance against the traditional Pythagorean expectation model.

The project focuses on:
- Identifying statistical features associated with team success
- Engineering rate-based features to improve comparability across teams and seasons
- Evaluating model performance using chronological data splits
- Comparing machine learning estimates with an established statistical benchmark
- Interpreting results and examining the limitations of the modeling approach

## Dataset

**Source:** Lahman Baseball Database  
**File:** `Teams.csv`

The dataset contains historical MLB team statistics across multiple seasons.

Data processing included:
- Excluding the COVID-shortened 2020 season
- Excluding postseason outcomes and direct win-based statistics
- Removing benchmark-derived variables to avoid data leakage
- Engineering rate-based statistics to normalize team performance across differences in playing opportunities

## Methodology

The project follows a structured data science workflow:

1. **Data Preparation:** Clean and organize historical team-level statistics.
2. **Feature Engineering:** Develop additional rate-based indicators to improve statistical comparability.
3. **Feature Selection:** Identify a subset of variables for the final regression model.
4. **Model Development:** Train a linear regression model using scikit-learn.
5. **Evaluation:** Use chronological training, validation, and test splits rather than random sampling to evaluate performance on later seasons, and on data it has never seen.
6. **Benchmark Comparison:** Compare model estimates against the traditional Pythagorean expectation model.
7. **Interpretation:** Examine model performance, feature relationships, and limitations.

## Results

The final linear regression model achieved a test-set R² of approximately **0.899** and an average absolute error of approximately **3.3 wins per 162-game season**.

The model performed similarly to the traditional Pythagorean expectation benchmark, which achieved an average absolute error of approximately **3.2 wins per 162-game season**.

These results suggest that the selected statistical indicators can explain a substantial portion of variation in team winning percentage, while also illustrating the effectiveness of established statistical approaches.

## Limitations

The model estimates winning percentage using statistics observed over the same season. It is therefore an explanatory and season-level estimation model rather than a preseason forecasting system.

Its results should be interpreted in the context of the selected features, historical dataset, and evaluation methodology.

## Project Structure

- `Codebase.ipynb` — Data preprocessing, feature engineering, model development, evaluation, and visualizations
- `Project_Report.pdf` — Written report detailing the research question, methodology, results, and interpretation
- `Teams.csv` — Historical MLB team statistics from the Lahman Baseball Database

## Tech Stack

- **Language:** Python
- **Data Analysis:** pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** scikit-learn
- **Environment:** Jupyter Notebook / Google Colab

## Viewing the Project

For the best review experience, follow this order:

1. **Project Report** — Begin with the research question, methodology, and findings.
2. **Codebase** — Examine the implementation, preprocessing, feature engineering, and evaluation.
3. **Dataset** — Refer to `Teams.csv` for the underlying historical statistics.


