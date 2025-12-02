++ Begin File: /Users/kajal.parmar/Documents/projects/advertising-logistic-regression/README.md
# advertising-logistic-regression
Logistic Regression model to predict whether a user will click on an online advertisement based on demographics and browsing behavior.

---

## Project overview ✅

This repository contains a single Jupyter Notebook, `logistic_regression_advertising.ipynb`, which demonstrates a complete workflow for building and evaluating a Logistic Regression classifier using a sample advertising dataset. The goal is to predict the binary outcome `Clicked on Ad` using user features such as `Daily Time Spent on Site`, `Age`, `Area Income`, `Daily Internet Usage`, and `Male`.

## Notebook contents at a glance 🔎

- Import libraries (pandas, numpy, matplotlib, seaborn, scikit-learn)
- Load dataset: `advertising.csv` (update the notebook path if needed)
- Quick data inspection: `head()`, `describe()`, `info()`
- Exploratory data analysis (EDA): histograms, seaborn `jointplot` and `pairplot`
- Feature selection: `X = ['Daily Time Spent on Site', 'Age', 'Area Income', 'Daily Internet Usage', 'Male']`
- Target variable: `y = 'Clicked on Ad'`
- Train-test split: `train_test_split` with `test_size=0.3`
- Model: `sklearn.linear_model.LogisticRegression`
- Fit model and predict on test set
- Evaluate using `classification_report` and `confusion_matrix`

## Notebook walkthrough (cell-by-cell) 🧭

This explains what's in each notebook cell and what it does so you can quickly find relevant sections:

1. Imports: `pandas`, `numpy`, `matplotlib`, `seaborn`, and `%matplotlib inline` — sets up plotting in the notebook.
2. Load data: `pd.read_csv('/Users/kajal.parmar/Documents/advertising.csv')` — change the path to point to the dataset location in your environment or copy the CSV into the repo root.
3. Data display: `data` or `data.head()` — shows the entire table (avoid if dataset is large) and first few rows respectively.
4. Summary stats: `data.describe()` and `data.info()` — numeric statistics and dataset schema / non-null counts.
5. EDA: histogram of `Age` (`data['Age'].plot.hist(bins=30)`), `jointplot` relationships for `Age` vs `Area Income` and `Age` vs `Daily Time Spent on Site`, `Daily Time Spent on Site` vs `Daily Internet Usage`, and `pairplot` colored by `Clicked on Ad`.
6. Prepare data for modeling: feature selection `X = ['Daily Time Spent on Site', 'Age', 'Area Income', 'Daily Internet Usage', 'Male']` and target `y = 'Clicked on Ad'`.
7. Train/test split: `train_test_split(X, y, test_size=0.3, random_state=101)`.
8. Model build & fit: instantiate `LogisticRegression()` and call `logmodel.fit(X_train, y_train)`.
9. Predict & evaluate: run `logmodel.predict(X_test)` and print `classification_report` and `confusion_matrix`.

## Dataset Schema (columns) 📋
The notebook assumes the advertising dataset contains (but is not limited to) the following columns:

- `Daily Time Spent on Site` — average time on site (in minutes)
- `Age` — user age
- `Area Income` — user's area income
- `Daily Internet Usage` — daily internet minutes
- `Male` — binary feature (0 or 1)
- `Clicked on Ad` — binary target (0=no, 1=yes)
- Other columns that often appear: `Ad Topic Line`, `City`, `Country`, `Timestamp` (not used in this demo)

If your CSV has different column names, change the feature selection and target accordingly.

## Dataset 📊

Add the `advertising.csv` dataset to your local machine (or the notebook path), and ensure the file path in the notebook matches where you store it. The notebook expects:

```
/Users/kajal.parmar/Documents/advertising.csv
```

If you prefer a portable setup, place `advertising.csv` in the repo root and update the cell that loads the CSV accordingly (e.g., `pd.read_csv('advertising.csv')`).

## Installation & Setup 🔧

Recommended steps for macOS (zsh):

```bash
# create a virtual environment
python3 -m venv venv
source venv/bin/activate

# install dependencies
pip install -U pip
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Optionally create a `requirements.txt` file with the required dependencies for easy installation:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

## Running the Notebook ▶️

1. Activate your virtual environment:

```bash
source venv/bin/activate
```

2. Launch Jupyter Notebook (or Jupyter Lab):

```bash
jupyter notebook
# or
jupyter lab
```

3. Open `logistic_regression_advertising.ipynb` and run the cells in order.

### Reproducible CLI (optional)
If you wish to run the model outside Jupyter, create a Python script that mirrors the notebook steps: load dataset, select features, split, train, predict, and print evaluation metrics. This is useful for CI/testing and reproducible evaluation.

Example snippet to add to `train_and_eval.py`:

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix

data = pd.read_csv('advertising.csv')
X = data[['Daily Time Spent on Site','Age', 'Area Income','Daily Internet Usage','Male']]
y = data['Clicked on Ad']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=101)
model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)
predictions = model.predict(X_test)
print(classification_report(y_test, predictions))
print(confusion_matrix(y_test, predictions))
```

## Notes & Tips 💡

- The notebook currently uses a hard-coded absolute path for the CSV; update the path if necessary.
- Visualizations (histograms, jointplots, pairplots) are included to help understand the relationship between features and whether the target variable is separable.
- Logistic Regression is a good baseline for classification; consider additional models (Random Forest, SVM, XGBoost) and feature engineering for better performance.
- Consider normalizing or scaling features if you later add distance-based models.
- You can add k-fold cross-validation or grid-search (GridSearchCV) for hyperparameter tuning.

## Troubleshooting ⚠️
- If you encounter errors loading the CSV: verify the file path and ensure it's a valid CSV.
- If scikit-learn raises a convergence warning when fitting LogisticRegression: set a higher `max_iter` (e.g., 1000), or scale the features.


## Potential Improvements & Next Steps 🚀

- Add an explicit train/validation pipeline and cross-validation for robust performance metrics.
- Add model serialization (using pickle or joblib) for saving and re-loading the trained model.
- Add a `requirements.txt` or `environment.yml` so collaborators can replicate the environment easily.
- Add tests or a small evaluation script that runs the model without launching Jupyter.

## License & Acknowledgements 📜

This repository is a small demo project and does not include a license — add one (e.g., MIT) if you want to make it public and shared.

Dataset source: If you used a public dataset (e.g., Kaggle advertising dataset), include attribution or a link to the source in this README.

---
If you'd like, I can also add a `requirements.txt` and an example script to load the CSV, train the model, and print evaluation metrics from the command-line (so the notebook isn't required). Would you like me to add that next? ✅

++ End File# advertising-logistic-regression
Logistic Regression model to predict whether a user will click on an online advertisement based on demographics and browsing behavior.
