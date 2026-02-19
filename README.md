# Monte Carlo Simulation - Diabetes Prediction

A machine learning project that applies Monte Carlo simulation techniques to predict diabetes outcomes using the Pima Indians Diabetes dataset.

## Overview

This project uses repeated random sampling (Monte Carlo method) combined with a Logistic Regression classifier to evaluate model performance and estimate prediction uncertainty on a diabetes dataset.

## Files

| File | Description |
|------|-------------|
| `monte carlo.ipynb` | Main Jupyter Notebook with the full simulation and model pipeline |
| `diabetes.csv` | Dataset containing medical diagnostic measurements for 768 patients |

## Dataset

The `diabetes.csv` file contains the following features:

- **Pregnancies** - Number of pregnancies
- **Glucose** - Plasma glucose concentration
- **BloodPressure** - Diastolic blood pressure (mm Hg)
- **SkinThickness** - Triceps skin fold thickness (mm)
- **Insulin** - 2-Hour serum insulin (mu U/ml)
- **BMI** - Body mass index
- **DiabetesPedigreeFunction** - Diabetes pedigree function score
- **Age** - Age in years
- **Outcome** - Target variable (1 = diabetic, 0 = non-diabetic)

## Tech Stack

- **Python 3**
- **NumPy** - Numerical computing
- **Pandas** - Data manipulation
- **Scikit-learn** - Machine learning (Logistic Regression, StandardScaler, Pipeline, train_test_split)

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/Boussettaboi/montecarlo-code.git
```

2. Install dependencies:
```bash
pip install numpy pandas scikit-learn jupyter
```

3. Launch the notebook:
```bash
jupyter notebook "monte carlo.ipynb"
```

## Author

**Adam Boussetta** - [Boussettaboi](https://github.com/Boussettaboi)
