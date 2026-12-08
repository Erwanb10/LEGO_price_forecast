# LEGO Set Price Prediction

## Project Overview

This project aims to predict the original retail price (USD_MSRP) of LEGO sets using machine learning techniques.

The objective is to understand which characteristics influence LEGO set prices and to build a predictive model that can estimate the original price of a set based on its features.

The project focuses on comparing different regression models, improving their performance through automated model selection, and evaluating their ability to predict prices on unseen data.

## Dataset

The dataset contains information about LEGO sets, including:

- **Year:** Release year of the set.
- **Theme and Subtheme:** LEGO product categories.
- **Pieces:** Number of pieces in the set.
- **Minifigures:** Number of minifigures.
- **Packaging:** Type of packaging.
- **Rating:** User rating.
- **USD_MSRP:** Original retail price in US dollars (target variable).

The original dataset contains 14,936 rows and 17 columns.

After removing observations with missing target values and preparing the features, 5,837 sets are available for the modelling process.

## Methodology

The project follows several steps:

1. **Data Cleaning:** Analysis of missing values, removal of unsuitable features and preparation of numerical and categorical variables.
2. **Exploratory Data Analysis:** Study of price distributions, correlations and differences between LEGO themes.
3. **Data Preprocessing:** Imputation of missing values, feature scaling and One-Hot Encoding for categorical variables.
4. **Model Development:** Training and comparison of several regression models.
5. **Automated Model Selection:** Testing different algorithms and hyperparameters using cross-validation.
6. **Final Evaluation:** Comparing the selected model with baseline models on an independent test set.

The dataset is divided into:
- 70% training set
- 15% validation set
- 15% test set

A five-fold cross-validation strategy is also used during model selection.

## Models

Several models are evaluated throughout the project:

- Dummy Regressor
- Linear Regression
- Ridge and Lasso Regression
- Polynomial Regression
- Decision Tree
- K-Nearest Neighbors
- Support Vector Regression
- Random Forest
- Gradient Boosting
- TabPFN v2

Different AutoML versions progressively improve the model selection process:

| Version | Main approach |
|---|---|
| AutoML v0.1 | Linear models and Decision Trees |
| AutoML v0.2 | Extended model search and feature selection |
| AutoML v0.3 | Tree ensembles and target transformation |
| AutoML v0.4 | TabPFN v2 with raw and log-transformed targets |

## Results

The best model selected during validation is **TabPFN v2 trained on the log-transformed target**.

Its main validation results are:

| Metric | TabPFN v2 |
|---|---:|
| MAE | 6.74 USD |
| RMSE | 18.58 USD |
| R² | 0.813 |
| Cross-validation RMSE | 17.73 |

Compared with AutoML v0.3, TabPFN improves the validation MAE from 7.35 to 6.74 USD.

The analysis also shows that predictions are more accurate for cheaper LEGO sets. Expensive sets remain more difficult to predict, mainly because they are less represented in the dataset.

**Note:** These values are validation results, not final test results. The independent test evaluation is reported separately in the final project report.

## Repository Structure

```text
LEGO_price_forecast/
│
├── ai_governance/       # AI governance documentation
├── notebooks/           # Project notebooks
├── report/              # Project report
│
├── sets.csv             # Original dataset
├── lego_cleaned.csv     # Cleaned dataset
├── val_predictions.csv # Validation predictions
│
├── week2.ipynb           # Main machine learning notebook
├── requirements.txt     # Python dependencies
└── README.md
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/Erwanb10/LEGO_price_forecast.git
cd LEGO_price_forecast
```

### 2. Install dependencies

It is recommended to use a virtual environment.

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

Open the project notebook using Jupyter:

```bash
jupyter notebook
```

Then open `week2.ipynb` and execute the cells in order.

**Computational requirements:** TabPFN v2 can require a GPU for efficient execution. Running it on CPU with several thousand observations may be significantly slower.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TabPFN
- Jupyter Notebook

## References

- Hollmann et al. (2025). *Accurate predictions on small data with a tabular foundation model*. Nature. https://doi.org/10.1038/s41586-024-08328-6
- Pedregosa et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research.
- Friedman (2001). *Greedy Function Approximation: A Gradient Boosting Machine*.

## Authors

Machine Learning Course Project.

GitHub repository: https://github.com/Erwanb10/LEGO_price_forecast