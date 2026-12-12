# Abalone Age Group Classification

## Project Overview

This project uses machine learning to predict abalone age groups based on physical measurements. The model is evaluated using stratified 5-fold cross-validation, baseline comparisons, hyperparameter tuning, and classification metrics.

- Author: Darius Bartley
- Project: 11
- Dataset: UCI Abalone
- Model: Histogram Gradient Boosting Classifier
- Hyperparameter: Learning Rate
- Main Evaluation Metric: Accuracy
- Environment: NRP JupyterHub
- Random Seed: 42

## Dataset

The dataset contains 4,177 samples, 10 input features, and three age groups.

| Age Group | Rings | Samples |
|---|---|---:|
| Young | 8 or fewer | 1,407 |
| Adult | 9-10 | 1,323 |
| Old | 11 or more | 1,447 |

The dataset was divided into 3,132 training samples and 1,045 test samples.

## Cross-Validation Results

| Model | Mean Accuracy | Standard Deviation |
|---|---:|---:|
| Majority Class | 34.6% | 0.0% |
| Gaussian Naive Bayes | 57.8% | 1.6% |
| Logistic Regression | 65.9% | 1.7% |
| Default Gradient Boosting | 63.5% | 2.9% |
| Tuned Gradient Boosting | 66.3% | 2.7% |

The default model's separate CV experiment in Figure 4 reported 63.5% accuracy with a standard deviation of 2.6%.

## Final Model Results

| Metric | Value |
|---|---:|
| Optimal Learning Rate | 0.010 |
| Cross-Validation Accuracy | 66.3% |
| CV Standard Deviation | 2.7% |
| Test Accuracy | 63.0% |
| Balanced Accuracy | 62.8% |
| Macro F1-Score | 0.630 |
| Macro ROC AUC | 0.813 |
| Micro ROC AUC | 0.826 |

## Figures

### Figure 1 - Class Balance
![Class Balance](figures/fig01_class_balance.png)

### Figure 2 - PCA Scree Plot
![PCA](figures/fig02_pca_scree.png)

### Figure 3 - Missing Value Imputation
![Imputation](figures/fig03_imputation.png)

### Figure 4 - Cross-Validation
![Cross Validation](figures/fig04_cv_folds.png)

### Figure 5 - Model Comparison
![Model Comparison](figures/fig05_model_comparison.png)

### Figure 6 - Learning Curve
![Learning Curve](figures/fig06_learning_curve.png)

### Figure 7 - Validation Curve
![Validation Curve](figures/fig07_validation_curve.png)

### Figure 8 - Confusion Matrix
![Confusion Matrix](figures/fig08_confusion_matrix.png)

### Figure 9 - Per-Class Metrics
![Per-Class Metrics](figures/fig09_per_class_metrics.png)

### Figure 10 - ROC Curve
![ROC Curve](figures/fig10_roc_curve.png)

### Figure 11 - Regression vs. Classification
![Project Challenge](figures/fig11_regression_vs_classification.png)

## Technical Insights

### 1. Overfitting

Figure 6 shows that the default model achieved 99.8% training accuracy but only 63.3% cross-validation accuracy. The 36.5 percentage point gap indicates significant overfitting and high variance.

### 2. Hyperparameter Tuning

Figure 7 shows that reducing the learning rate from 0.1 to 0.01 improved cross-validation accuracy from 63.5% to 66.3%. Lowering the learning rate helped reduce overfitting and improve generalization.

### 3. Classification Error Severity

Figure 11 shows that regression followed by binning reduced two-step classification errors from 47 to 32, a reduction of approximately 31.9%. Although direct classification achieved slightly higher accuracy, regression made fewer extreme age-group errors. This demonstrates a limitation of plain accuracy for ordered classes.

## Project Challenge

The project challenge compared direct classification with predicting the number of rings through regression and converting those predictions into age groups.

| Metric | Classification | Regression |
|---|---:|---:|
| Test Accuracy | 63.0% | 62.2% |
| Correct Predictions | 658 | 650 |
| Two-Step Errors | 47 | 32 |

Direct classification performed slightly better in overall accuracy, while regression reduced severe classification errors.

## Limitations

- The dataset contains only 4,177 samples, limiting the amount of available training data.
- Adult abalone may share physical characteristics with both Young and Old abalone, making classification difficult. The Adult class had a recall of 52.9%.
- Accuracy treats all incorrect predictions equally, regardless of the distance between age groups.
- Only the learning rate was tuned. Additional hyperparameter tuning could further reduce overfitting.

## Conclusion

Histogram gradient boosting achieved a tuned cross-validation accuracy of 66.3% and a test accuracy of 63.0%. The results demonstrate the importance of cross-validation, hyperparameter tuning, and evaluating models beyond accuracy alone.

## Reproducing the Project

Open Project_11_abalone_age_groups.ipynb in JupyterHub and run all cells from top to bottom. The notebook generates the dataset, evaluation results, and figures in the existing data and figures directories.
