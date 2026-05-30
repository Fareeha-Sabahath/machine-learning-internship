# Iris Classification Project

## Objective
The goal of this project is to build a machine learning classification model to predict iris flower species using sepal and petal measurements.

---

## Dataset
Iris Classification Dataset from Kaggle.

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

---

## Algorithms Used
- k-Nearest Neighbors (k-NN)
- Logistic Regression
- Decision Tree

---

## Libraries Used
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## Project Workflow
1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Visualization
4. Train-Test Split
5. Model Training
6. Model Evaluation
7. Model Comparison
8. Model Saving
9. Inference Prediction

---

## Evaluation Metrics
- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

---

## Best Model
Logistic Regression achieved the best performance.

---

## Model Saving

```python
joblib.dump(lr, 'best_iris_model.pkl')