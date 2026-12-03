# Bank Marketing Machine Learning Project

## Overview

This project explores and models data from the **Bank Marketing** dataset, which describes direct marketing campaigns by a Portuguese banking institution. The primary objective is to predict whether a client will subscribe to a term deposit, while also studying the factors associated with subscription and call duration.

The complete analysis is implemented in [exploration_donnees.ipynb](exploration_donnees.ipynb). It covers exploratory data analysis, data preparation, statistical analysis, binary classification, regularization, probability calibration, and multiclass and ordinal models.

## Dataset

The source data contains **41,188 observations** and **21 variables**, including client attributes, campaign information, and social and economic indicators. The target variable is `y`:

- `yes`: the client subscribed to a term deposit.
- `no`: the client did not subscribe.

The dataset is stored in [bank_marketing/bank-additional-full.csv](bank_marketing/bank-additional-full.csv).

### Notable variables

- Client attributes: age, job, marital status, education, credit default, housing loan, and personal loan.
- Campaign attributes: contact type, month, day of week, number of contacts, previous outcome, and previous contact information.
- Economic indicators: employment variation rate, consumer price index, consumer confidence index, Euribor 3-month rate, and number of employees.
- `duration`: call duration in seconds. It is strongly associated with the outcome, but it should not be used for a realistic prediction model because it is only known after the call has ended.

## Analysis Workflow

The notebook is organized as follows:

1. Load and inspect the dataset.
2. Analyze missing values, duplicates, distributions, and descriptive statistics.
3. Explore numerical and categorical variables.
4. Diagnose outliers and handle the `"unknown"` category.
5. Study relationships between features and the target.
6. Measure correlation and multicollinearity.
7. Prepare features and split the data into training and test sets.
8. Implement logistic regression by gradient descent.
9. Compare the implementation with scikit-learn and statsmodels.
10. Evaluate models using ROC, precision-recall, F1, and confusion matrices.
11. Study class weighting, threshold selection, and regularization.
12. Calibrate predicted probabilities with Platt scaling and isotonic regression.
13. Fit multinomial and proportional-odds models.
14. Explain selected predictions and translate findings into a policy brief.

## Modeling Approach

The project evaluates:

- Logistic regression implemented from scratch with gradient descent.
- Logistic regression using scikit-learn.
- Class-weighted logistic regression.
- L1, L2, and elastic-net regularization.
- Cost-based and F1-based classification thresholds.
- Sigmoid and isotonic probability calibration.
- Multinomial logistic regression for short, medium, and long call durations.
- A proportional-odds ordinal model for call duration bands.

Before modeling, the following decisions are applied:

- `duration`, `euribor3m`, and `emp.var.rate` are removed from the realistic predictive feature set.
- `pdays` is converted into `contacted_before` and `pdays_clean`.
- The rare `default=yes` category is merged with `default=unknown`.
- `"unknown"` values are retained as a valid category.
- Scaling, clipping, and encoding are performed inside the machine learning pipeline.

## Installation

It is recommended to use a virtual environment.

### Windows

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Running the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open [exploration_donnees.ipynb](exploration_donnees.ipynb).

The notebook can also be opened and run in VS Code with a Python and Jupyter extension installed.

## Project Structure

```text
.
|-- README.md
|-- requirements.txt
|-- exploration_donnees.ipynb
`-- bank_marketing/
    |-- bank-additional-full.csv
    `-- bank-additional-names.txt
```

## Dependencies

- NumPy
- pandas
- Matplotlib
- seaborn
- SciPy
- statsmodels
- scikit-learn
- Jupyter

## Expected Results

The notebook reports:

- Data-quality findings and the target-class balance.
- Correlation and multicollinearity diagnostics.
- Logistic-regression coefficients and odds ratios.
- Training and test classification metrics.
- ROC and precision-recall curves.
- Regularization coefficient paths and performance comparisons.
- Probability calibration and reliability curves.
- Multinomial and ordinal-model interpretations.
- Practical recommendations for bank marketing campaigns.

## Dataset Citation

Moro, S., Cortez, P., & Rita, P. (2014). *A Data-Driven Approach to Predict the Success of Bank Telemarketing*. Decision Support Systems.

Dataset source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing)