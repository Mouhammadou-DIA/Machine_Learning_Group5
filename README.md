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

The tested environment uses **Python 3.13**. On Windows, Python and the required build tools must be available through the Microsoft Store, `py`, or your Python installation.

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

Run all commands from the project root directory, which contains `requirements.txt`, `exploration_donnees.ipynb`, and the `bank_marketing` folder.

### Option 1: Jupyter Notebook

```bash
python -m ipykernel install --user --name bank-marketing --display-name "Python (bank-marketing)"
python -m jupyter notebook
```

Open [exploration_donnees.ipynb](exploration_donnees.ipynb), select the **Python (bank-marketing)** kernel, and choose **Run > Run All Cells**. Use the same project root as the notebook working directory so `bank_marketing/bank-additional-full.csv` is found.

### Option 2: VS Code

1. Open the project folder in VS Code.
2. Install the Microsoft Python and Jupyter extensions.
3. Open [exploration_donnees.ipynb](exploration_donnees.ipynb).
4. Select the `.venv` Python interpreter as the notebook kernel.
5. Choose **Run All** or run the cells from top to bottom.

The notebook reads the dataset from `bank_marketing/bank-additional-full.csv` and does not require downloading additional data.

## Reproducibility

The notebook uses a fixed random seed for reproducible data splits and cross-validation:

- `RANDOM_STATE = 42`
- Training/test split: **80% / 20%**
- Split type: stratified by the `y` target
- Cross-validation: **5-fold stratified cross-validation**
- Cross-validation splitting: shuffled with `RANDOM_STATE = 42`

Use the pinned dependencies below to reproduce the tested environment:

| Package | Tested version |
|---|---:|
| NumPy | 2.2.6 |
| pandas | 2.3.0 |
| Matplotlib | 3.10.3 |
| seaborn | 0.13.2 |
| SciPy | 1.14.1 |
| statsmodels | 0.14.4 |
| scikit-learn | 1.8.0 |
| Jupyter | 1.1.1 |
| ipykernel | 6.29.5 |

Install the exact versions with:

```bash
python -m pip install -r requirements.txt
```

Generated plots and numerical results may vary slightly with different operating systems or dependency versions.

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

- NumPy 2.2.6
- pandas 2.3.0
- Matplotlib 3.10.3
- seaborn 0.13.2
- SciPy 1.14.1
- statsmodels 0.14.4
- scikit-learn 1.8.0
- Jupyter 1.1.1
- ipykernel 6.29.5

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