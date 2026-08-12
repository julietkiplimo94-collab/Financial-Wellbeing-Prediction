# Predicting Financial Wellbeing of Kenyans

An exploratory data analysis (EDA), hypothesis testing, and machine learning project that investigates the drivers of financial wellbeing among Kenyans and builds classification models to predict whether a person's financial situation has **Improved**, **Stayed the same**, or **Worsened**.

The project is based on the **FinAccess 2024 Data Sprint** dataset — a household-level survey capturing demographic, socioeconomic, and financial-inclusion indicators for individuals across Kenya.

## Project Overview

1. **Data Cleaning** — loading the raw FinAccess 2024 survey data, checking for duplicates, missing values, inconsistent formatting, and outliers.
2. **Exploratory Data Analysis (EDA)** — visualizing distributions and relationships between financial status and features such as location type, education, disability status, and household size.
3. **Hypothesis Testing** — using statistical tests to identify which features have a significant relationship with financial status, guiding feature selection.
4. **Correlation Analysis** — examining relationships among numerical features using Spearman correlation.
5. **Preprocessing** — encoding categorical and ordinal features, scaling, and splitting data into training/testing sets.
6. **Modeling** — training and evaluating several classification algorithms to predict financial status.

## Dataset

- **Source:** FinAccess 2024 Data Sprint (`finaccess2024_datasprint.xlsx`)
- **Target variable:** `financial_status` — a three-class label indicating whether the respondent's financial situation *Improved*, *Stayed the same*, or *Worsened*.
- **Features include:** age group, education level, marital status, location type (rural/urban), household size, disability status, barriers to accessing formal banking and mobile money, and other socioeconomic indicators.

> **Note:** The raw dataset is not included in this repository. To reproduce the analysis, place the FinAccess 2024 Data Sprint Excel file in a `data/` folder and update the file path in the notebook.

## Methodology

### Data Cleaning
- Standardized column names (lowercase, stripped whitespace).
- Cleaned and re-mapped inconsistent category labels (e.g. `education_level`, `marital_status`, `barriers_mobile_money`).
- Removed irrelevant categories such as *"Refused to Answer"* and *"Don't know"*.
- Dropped duplicate records.
- Imputed missing values in `barriers_bank` using the modal category.

### Exploratory Data Analysis
- Visualized the distribution of financial status across the sample.
- Compared formal savings behavior between rural and urban respondents.
- Explored education levels among people living with disabilities.
- Examined household size distribution by location type.

### Hypothesis Testing (Feature Selection)
- **Categorical features vs. target:** Chi-square test of independence to test for association with `financial_status`.
- **Numerical features vs. target:** Kruskal-Wallis H-test (non-parametric, since normality/homogeneity of variance assumptions were checked and often not met).
- **Numerical vs. numerical:** Spearman correlation to check for multicollinearity among numerical features.

### Preprocessing
- **Target encoding:** `LabelEncoder` on `financial_status`.
- **Ordinal encoding:** `age` (ordered from `16-17` to `Above 55`).
- **One-hot encoding:** all remaining categorical features.
- **Train/test split:** 80/20 stratified split to preserve class proportions.

## Models Trained

Several classification algorithms were trained and evaluated on the same preprocessed data to compare performance:

| Model | Notes |
|---|---|
| Logistic Regression | Baseline probability-based linear model |
| Decision Tree Classifier | `max_depth=10` |
| K-Nearest Neighbors | Tested with Euclidean, Manhattan, and Minkowski distance metrics (k=7) |
| Random Forest Classifier | Bagging ensemble, `n_estimators=1000`, `max_depth=4` |
| Gradient Boosting Classifier | Boosting ensemble, `n_estimators=200`, `max_depth=4` |
| XGBoost Classifier | `n_estimators=200`, `max_depth=4` |
| Support Vector Machine (SVM) | RBF kernel |

## Results

Model performance on the held-out test set (weighted averages), predicting three classes — *Improved*, *Stayed the same*, *Worsened*:

| Model | Accuracy | Weighted F1-score |
|---|---|---|
| Logistic Regression | — | — |
| Decision Tree | 0.54 | 0.50 |
| KNN (Euclidean) | 0.51 | 0.49 |
| KNN (Manhattan) | 0.50 | 0.49 |
| KNN (Minkowski) | 0.51 | 0.49 |
| Random Forest | 0.53 | 0.39 |
| Gradient Boosting | **0.58** | **0.54** |
| XGBoost | **0.58** | **0.55** |
| SVM (RBF) | 0.54 | 0.45 |

**Key takeaways:**
- Boosting methods (**Gradient Boosting** and **XGBoost**) achieved the best overall performance, with the highest accuracy and weighted F1-score.
- All models struggle most with the **"Improved"** and **"Stayed the same"** classes, which have lower precision/recall than **"Worsened"** — likely due to class imbalance and overlapping feature distributions between these groups.
- Random Forest, despite bagging, performed poorly on the minority class (0.00 recall on "Improved"), suggesting it defaulted heavily toward the majority class.

## Tech Stack

- **Language:** Python
- **Data manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Statistics:** `scipy` (chi-square test, Kruskal-Wallis test)
- **Machine learning:** `scikit-learn`, `xgboost`

## Repository Structure

```
├── data/                                  # Raw dataset (not included — add your own)
├── Financial_wellbeing_project.ipynb      # Main analysis and modeling notebook
└── README.md
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd Predicting-Financial-Wellbeing-of-Kenyans
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy seaborn matplotlib scipy scikit-learn xgboost openpyxl
   ```
3. Add the FinAccess 2024 dataset to a `data/` folder and update the file path in the notebook.
4. Run the notebook:
   ```bash
   jupyter notebook Financial_wellbeing_project.ipynb
   ```

## Future Improvements

- Address class imbalance (e.g. SMOTE, class weighting) to improve prediction of the "Improved" and "Stayed the same" classes.
- Hyperparameter tuning (grid/random search) for the top-performing boosting models.
- Feature importance analysis to better interpret key drivers of financial wellbeing.
- Cross-validation for more robust performance estimates.

## Author

Feel free to open an issue or pull request if you'd like to contribute or have suggestions.
