# Diabetes Prediction Using Logistic Regression

## Project Overview

This project uses a **Logistic Regression** machine learning model to predict whether a patient has diabetes based on clinical and demographic features. The goal is to support early diabetes detection by classifying patients into diabetic or non-diabetic categories.

## Dataset

The model is trained using the **Kaggle Diabetes Dataset**.

### Features

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI (Body Mass Index)
* Diabetes Pedigree Function
* Age

### Target Variable

* **Outcome**

  * `0` – No Diabetes
  * `1` – Diabetes

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

## Model Development

1. Load and preprocess the dataset.
2. Split the data into training and testing sets.
3. Train a Logistic Regression classifier.
4. Generate predictions on the test set.
5. Evaluate the model using classification metrics.

## Model Performance

| Metric    |      Score |
| --------- | ---------: |
| Accuracy  | **74.68%** |
| Precision | **63.79%** |
| Recall    | **67.27%** |
| F1-Score  | **65.49%** |

### Confusion Matrix

```text
                 Predicted
               No      Yes
Actual No      78      21
Actual Yes     18      37
```

### Interpretation

* **True Negatives (TN):** 78 patients were correctly classified as not having diabetes.
* **False Positives (FP):** 21 patients were incorrectly classified as having diabetes.
* **False Negatives (FN):** 18 patients with diabetes were incorrectly classified as not having diabetes.
* **True Positives (TP):** 37 patients were correctly classified as having diabetes.

The model achieved an **accuracy of 74.68%**, correctly classifying approximately three out of four patients in the test dataset. A **precision of 63.79%** indicates that nearly two-thirds of patients predicted as diabetic actually had diabetes. The **recall of 67.27%** shows that the model correctly identified about two-thirds of all diabetic patients. The **F1-score of 65.49%** reflects a balanced performance between precision and recall.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Install the required libraries:



## Project Structure

```text
diabetes-logistic-regression/
│
├── diabetes.csv
├── classification_mode.ipynb
├── diabetes_model.pkl
├── README.md
```

## Future Improvements

* Perform hyperparameter tuning using GridSearchCV.
* Apply feature engineering and feature selection techniques.
* Evaluate additional machine learning models such as Random Forest, Support Vector Machine, and XGBoost.
* Use cross-validation for more robust performance estimation.
* Deploy the model as a web application using Flask or Streamlit.

## Conclusion

The Logistic Regression model provides a solid baseline for diabetes prediction, achieving **74.68% accuracy** with a balanced precision and recall. While there is room for improvement, the model demonstrates the effectiveness of logistic regression for binary classification problems in healthcare.
