# Task 1: Data Preprocessing and Baseline Model

## Project Overview
This project focuses on data preprocessing and building a baseline machine learning model using the Adult Income Dataset. The main objective is to prepare raw data for machine learning by handling missing values, encoding categorical variables, and evaluating a Dummy Classifier.

## Dataset
- **Dataset Name:** Adult Income Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset ID:** 2
- **Total Records:** 48,842
- **Total Columns:** 15
- **Features:** 14
- **Target Variable:** Income

The target variable predicts whether an individual's annual income is above or below $50,000.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- UCI ML Repository

## Tasks Performed

1. **Importing Libraries:** Imported the necessary Python libraries for data processing and machine learning.

2. **Loading Dataset:** Loaded the Adult Income Dataset using `fetch_ucirepo()`.

3. **Dataset Exploration:** Checked dataset shape, column names, data types, and dataset information.

4. **Feature and Target Separation:** Separated independent features (X) and the dependent target variable (y).

5. **Train-Test Split:** Split the dataset into 80% training data and 20% testing data using stratified sampling.

6. **Missing Value Handling:** Replaced '?' entries with NaN values.

7. **Numerical Data Imputation:** Used `SimpleImputer(strategy="median")` to handle missing numerical values.

8. **Categorical Data Imputation:** Used `SimpleImputer(strategy="most_frequent")` to handle missing categorical values.

9. **One-Hot Encoding:** Converted categorical variables into numerical format using `OneHotEncoder`.

10. **Feature Combination:** Combined numerical and encoded categorical features using `hstack()`.

11. **Baseline Model:** Trained a Dummy Classifier using the most frequent prediction strategy.

12. **Model Evaluation:** Evaluated the model using accuracy score.

## Model Used
**Dummy Classifier**

- Strategy: Most Frequent
- Evaluation Metric: Accuracy Score

## Result
- **Baseline Accuracy:** 50.62%

## How to Run
1. Clone or download this repository.
2. Install the required libraries.
3. Open `Task1(1).ipynb` in Jupyter Notebook or Google Colab.
4. Run all cells sequentially.

## Installation

```bash
pip install pandas numpy scikit-learn scipy ucimlrepo
```

## Conclusion
This task demonstrates the essential steps of data preprocessing, including handling missing values, encoding categorical variables, and preparing data for machine learning. A Dummy Classifier is used to establish a baseline accuracy for future model comparisons.

# Task 2: Machine Learning Classification and Model Comparison

## Project Overview
This project focuses on building and evaluating multiple machine learning classification models using the Adult Income Dataset. The main objective is to predict an individual's income category based on demographic and employment-related information.

The project includes data preprocessing, feature scaling, categorical encoding, baseline model evaluation, and comparison of different classification algorithms.

## Dataset
- **Dataset Name:** Adult Income Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset ID:** 2
- **Total Records:** 48,842
- **Total Columns:** 15
- **Features:** 14
- **Target Variable:** Income

The target variable contains two income categories:
- `<=50K`
- `>50K`

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- UCI ML Repository

## Tasks Performed

1. **Importing Libraries:** Imported the required libraries for data preprocessing, feature scaling, and machine learning.

2. **Loading Dataset:** Loaded the Adult Income Dataset using `fetch_ucirepo()`.

3. **Dataset Exploration:** Examined dataset dimensions, columns, and data types.

4. **Feature and Target Separation:** Separated independent variables (X) and dependent variable (y).

5. **Train-Test Split:** Divided the dataset into 80% training data and 20% testing data using stratified sampling.

6. **Target Cleaning:** Removed unnecessary spaces and trailing periods from target labels.

7. **Missing Value Handling:** Replaced '?' values with NaN.

8. **Numerical Imputation:** Used median imputation to handle missing numerical values.

9. **Feature Scaling:** Applied `StandardScaler` to standardize numerical features.

10. **Categorical Imputation:** Used the most frequent strategy to handle missing categorical values.

11. **One-Hot Encoding:** Converted categorical variables into numerical format using `OneHotEncoder`.

12. **Feature Combination:** Combined scaled numerical features and encoded categorical features using `hstack()`.

13. **Baseline Model:** Trained a Dummy Classifier using the most frequent strategy.

14. **Machine Learning Models:** Trained three classification algorithms:
    - Logistic Regression
    - Decision Tree Classifier
    - Random Forest Classifier

15. **Model Evaluation:** Evaluated the models using:
    - Accuracy
    - Precision
    - Recall
    - F1 Score

16. **Model Comparison:** Compared all three models based on their F1 scores.

## Machine Learning Algorithms Used

### 1. Logistic Regression
A classification algorithm used to predict the probability of an individual belonging to a particular income category.

### 2. Decision Tree Classifier
A tree-based algorithm that makes predictions using decision rules based on input features.

### 3. Random Forest Classifier
An ensemble learning algorithm that combines multiple decision trees to improve prediction performance.

### 4. Dummy Classifier
Used as a baseline model to compare the performance of actual machine learning algorithms.

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Random Forest | 85.67% | 73.34% | 62.99% | 67.77% |
| Logistic Regression | 85.48% | 73.43% | 61.62% | 67.01% |
| Decision Tree | 81.36% | 60.87% | 61.83% | 61.35% |

## Best Performing Model
**Random Forest Classifier**

- Accuracy: 85.67%
- Precision: 73.34%
- Recall: 62.99%
- F1 Score: 67.77%

Random Forest achieved the highest F1 score among the three classification models.

## How to Run
1. Clone or download this repository.
2. Install the required libraries.
3. Open `Task 2.ipynb` in Jupyter Notebook or Google Colab.
4. Run all cells sequentially.

## Installation

```bash
pip install pandas numpy scikit-learn scipy ucimlrepo
```

## Conclusion
This task demonstrates the implementation of machine learning classification algorithms on the Adult Income Dataset. Different models were trained and evaluated using multiple performance metrics. Random Forest achieved the best overall F1 score of 67.77%, making it the best-performing model among the three tested algorithms.

# Task 3: Model Improvement

## Objective
Improve the Random Forest model using feature engineering, cross-validation, and hyperparameter tuning.

## Dataset
UCI Adult Income Dataset.

## Work Done
- Created two new features:
  - `capital_net`: Capital gain minus capital loss.
  - `hours_over_40`: Identifies people working more than 40 hours per week.
- Used 5-fold Stratified Cross-Validation.
- Tested different Random Forest hyperparameters:
  - `n_estimators`: 100, 200
  - `max_depth`: 10, 20, None
- Selected the best parameter combination based on F1 Score.

## Results

| Model | F1 Score |
|---|---:|
| Before Improvement | 0.671 |
| After Improvement | 0.677 |

## Conclusion
Feature engineering and hyperparameter tuning improved the Random Forest model's F1 Score from 0.671 to 0.677.

# Task 4: Startup Success Prediction Using Machine Learning

## Project Overview
This project predicts whether a startup will become successful or shut down using Machine Learning algorithms. It analyzes factors such as funding, funding rounds, business category, and location.

##  Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- Joblib

## Machine Learning Algorithms
- Logistic Regression
- Decision Tree
- Random Forest

##  Key Steps
1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Training and Testing Data Splitting
5. Model Building and Comparison
6. Cross-Validation and Hyperparameter Tuning
7. Model Evaluation
8. Saving the Best Model and Making Predictions

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score

##  Objective
To identify patterns in startup data and predict startup success or failure using Machine Learning.

##  Future Scope
Develop a web application where users can enter startup details and get success predictions.
