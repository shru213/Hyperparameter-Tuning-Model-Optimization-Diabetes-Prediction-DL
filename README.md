# ⚡ Hyperparameter Tuning & Model Optimization

**A systematic approach to optimizing Machine Learning models using GridSearch and RandomizedSearch.**

![Model Performance](model_performance.png)

*(Final benchmark comparing the best hyperparameters found for SVM, Random Forest, and Logistic Regression)*

## 📌 Project Overview

Building a machine learning model is often just the first step. The real challenge lies in finding the optimal configuration (hyperparameters) that yields the best accuracy.

This project demonstrates how to perform efficient model selection and hyperparameter tuning. It compares three popular classification algorithms and uses **GridSearchCV** to automate the search for the best parameters.

## 🛠️ Techniques & Algorithms

The project explores three levels of model training:

1.  **Standard Training:** Basic implementation of SVM, Random Forest, and Logistic Regression with default parameters.
2.  **Cross-Validation:** Using `cross_val_score` to get a robust estimate of model performance across 5 different folds.
3.  **Hyperparameter Tuning (GridSearchCV):** A brute-force search over a specified parameter grid to find the absolute best combination.

### Optimized Models:
* **Support Vector Machine (SVM):** Tuned `C` (regularization) and `kernel` type (rbf, linear).
* **Random Forest:** Tuned `n_estimators` (number of trees).
* **Logistic Regression:** Tuned `C` parameter.

## 📊 Results Summary

The automated Grid Search identified the optimal parameters for each model. The final comparison table (shown above) highlights:

| Model | Best Score | Best Parameters |
| :--- | :--- | :--- |
| **SVM** | ~94-96% | `{'C': 1, 'kernel': 'linear'}` |
| **Random Forest** | ~95% | `{'n_estimators': 10}` |
| **Logistic Regression** | ~92% | `{'C': 5}` |

*(Note: Scores may vary slightly based on the dataset used in the specific run)*

## 🚀 How to Run

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/yourusername/Hyperparameter-Tuning-Optimization.git](https://github.com/yourusername/Hyperparameter-Tuning-Optimization.git)
    ```

2.  **Install dependencies**
    ```bash
    pip install pandas scikit-learn
    ```

3.  **Run the Notebook**
    ```bash
    jupyter notebook "Hyperparameter Tuning & Model Optimization.ipynb"
    ```

## 📂 File Structure

* `Hyperparameter Tuning & Model Optimization.ipynb`: The main notebook containing the tuning logic.
* `model_performance.png`: Screenshot of the final scores dataframe.
