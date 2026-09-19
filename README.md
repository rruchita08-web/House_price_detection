# 🏠 House Price Prediction using Machine Learning

A machine learning project that predicts residential house prices using property-related features. The project covers the complete machine learning workflow, including data exploration, preprocessing, feature engineering, model training, evaluation, model comparison, and hyperparameter tuning.

## 📌 Project Overview

The objective of this project is to build a regression-based machine learning model capable of predicting house prices from various property characteristics.

The project uses the **Ames Housing Dataset**, containing **1,460 records and 81 features**, including numerical and categorical variables related to property size, quality, location, construction, garage, basement, and other attributes.

The target variable is:

* `SalePrice` — Sale price of the property

## 🎯 Objectives

* Analyze the housing dataset and understand important property features
* Identify and handle missing values
* Perform exploratory data analysis (EDA)
* Prepare numerical and categorical variables for machine learning
* Apply One-Hot Encoding to categorical features
* Train and compare multiple regression models
* Evaluate models using MAE, RMSE, and R² Score
* Improve model performance using hyperparameter tuning
* Identify the best-performing regression approach

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical computation
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Scikit-learn** – Machine learning and model evaluation
* **Google Colab / Jupyter Notebook** – Development environment

## 🔄 Machine Learning Workflow

```text
Dataset
   ↓
Data Understanding
   ↓
Exploratory Data Analysis
   ↓
Missing Value Analysis
   ↓
Data Preprocessing
   ↓
Feature Encoding
   ↓
Train-Test Split
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Model Comparison
   ↓
Hyperparameter Tuning
   ↓
Final Model
```

## 🧹 Data Preprocessing

The following preprocessing techniques were applied:

### Missing Value Handling

* Numerical missing values were replaced using the **median** calculated from the training data.
* Categorical missing values were replaced using the **mode**.
* Missing-value checks were performed after preprocessing to ensure clean training and testing data.

### Categorical Encoding

Categorical variables were converted into numerical features using **One-Hot Encoding** with `drop_first=True`.

The training and testing datasets were then aligned to ensure that both contained the same feature columns.

## 📊 Train-Test Split

The dataset was divided into:

* **80% Training Data**
* **20% Testing Data**
* `random_state = 42`

After preprocessing, the training and testing sets contained 1,168 and 292 observations respectively.

## 🤖 Machine Learning Models

The following regression algorithms were implemented and compared:

### 1. Linear Regression

Used as a baseline regression model to establish an initial performance benchmark.

### 2. Random Forest Regressor

An ensemble learning algorithm that combines multiple decision trees to capture nonlinear relationships between property features and sale prices.

### 3. Gradient Boosting Regressor

A boosting-based ensemble model that sequentially improves predictions by learning from previous errors.

### 4. Tuned Gradient Boosting Regressor

Gradient Boosting was further optimized using **GridSearchCV with 5-fold cross-validation**.

The hyperparameters explored included:

* `n_estimators`
* `learning_rate`
* `max_depth`
* `min_samples_split`

## 📈 Model Evaluation

Models were evaluated using:

| Metric   | Description                                   |
| -------- | --------------------------------------------- |
| MAE      | Mean Absolute Error                           |
| RMSE     | Root Mean Squared Error                       |
| R² Score | Proportion of variance explained by the model |

### Model Performance

| Model                   |   R² Score |
| ----------------------- | ---------: |
| Linear Regression       |     0.6555 |
| Random Forest           |     0.8952 |
| Gradient Boosting       |     0.8973 |
| Tuned Gradient Boosting | **0.9011** |

The tuned Gradient Boosting model achieved an **R² Score of 0.9011**, explaining approximately **90.11% of the variation in house sale prices** on the test data.

For the tuned model, the notebook reports:

* **MAE:** 16,895.43
* **RMSE:** 27,539.59
* **R² Score:** 0.9011

## 🔍 Key Features Associated with Sale Price

The analysis identified several features with strong relationships to `SalePrice`, including:

* `OverallQual`
* `GrLivArea`
* `GarageCars`
* `GarageArea`
* `TotalBsmtSF`
* `1stFlrSF`
* `FullBath`
* `TotRmsAbvGrd`
* `YearBuilt`
* `YearRemodAdd`

These relationships were examined during the exploratory and correlation analysis stages.

## 📁 Project Structure

```text
House_price_detection/
│
├── House_Price_detection.ipynb
└── README.md
```

### `House_Price_detection.ipynb`

Contains the complete project workflow:

* Data loading
* Data exploration
* Data cleaning
* Exploratory Data Analysis
* Missing-value treatment
* Feature preprocessing
* Model training
* Model evaluation
* Model comparison
* Hyperparameter tuning
* Final model analysis

## 🚀 How to Run

### Option 1 — Google Colab

Open the notebook directly in Google Colab:

[Open Notebook in Google Colab](https://colab.research.google.com/github/rruchita08-web/House_price_detection/blob/main/House_Price_detection.ipynb)

### Option 2 — Run Locally

Clone the repository:

```bash
git clone https://github.com/rruchita08-web/House_price_detection.git
```

Navigate to the project:

```bash
cd House_price_detection
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
House_Price_detection.ipynb
```

## 💡 Key Learning Outcomes

Through this project, I worked on:

* Exploratory Data Analysis
* Data Cleaning
* Missing Value Imputation
* Numerical and Categorical Feature Handling
* One-Hot Encoding
* Regression Modeling
* Model Evaluation
* Ensemble Learning
* Cross-Validation
* Hyperparameter Tuning using GridSearchCV
* Model Comparison
* Interpreting Regression Performance

## 🔮 Future Improvements

Potential improvements for future versions include:

* Building a complete prediction web application
* Adding Flask or Streamlit deployment
* Implementing advanced models such as XGBoost
* Applying feature selection and dimensionality reduction
* Creating a reusable preprocessing pipeline
* Adding model explainability using SHAP
* Deploying the final model as an API or web application

## 👩‍💻 Author

**Ruchita Shankrappa Davager**

Aspiring Data Scientist | Machine Learning | Python | Data Analytics

### 🔗 Repository

[House Price Prediction – GitHub](https://github.com/rruchita08-web/House_price_detection)

---

⭐ If you find this project useful, feel free to explore the notebook and provide feedback.
