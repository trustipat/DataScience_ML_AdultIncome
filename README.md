
# Adult Income Prediction

## Project Overview
This project uses the Adult Income dataset to explore and prepare data for machine learning. It includes data preprocessing and a baseline classification model to predict income categories.

## Dataset
- Source: UCI Machine Learning Repository
- Dataset: Adult Income

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy

## Project Steps
1. Load the Adult Income dataset.
2. Explore the dataset.
3. Separate features and target.
4. Split the data into training and testing sets.
5. Handle missing values.
6. Separate numerical and categorical features.
7. Apply median and most-frequent imputation.
8. Perform one-hot encoding.
9. Combine processed features.
10. Train a baseline model using DummyClassifier.
11. Evaluate the model using accuracy.

## Model
A DummyClassifier with the `most_frequent` strategy is used as the baseline model.

## How to Run
1. Download or clone this repository.
2. Install the required libraries:

   ```bash
   pip install ucimlrepo pandas numpy scikit-learn scipy
   ```

3. Open `Untitled2.ipynb` using Jupyter Notebook or Google Colab.
4. Run the notebook cells from top to bottom.

## Evaluation
The model is evaluated using accuracy score.

## Conclusion
This project demonstrates basic data exploration, preprocessing, feature encoding, and baseline model evaluation.
