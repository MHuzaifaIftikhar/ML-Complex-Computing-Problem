# Multi-Model Ensemble for Noisy Data Classification

Complex Computing Problem (Machine Learning)

**Name:** Muhammad Huzaifa Iftikhar | **Roll No:** 24F-BSAI-058

This project predicts which Titanic passengers survived, using data with missing values, outliers and irrelevant columns. It compares a Decision Tree, Naïve Bayes and an SVM with three ensembles (Bagging, AdaBoost and Voting), then tests how label noise affects them.

## Files

| File | Contents |
|---|---|
| [Titanic_Ensemble_CCP.ipynb](Titanic_Ensemble_CCP.ipynb) | Code, charts and explanations, with all outputs saved |
| [Report.docx](Report.docx) | Two-page summary report |
| [data/titanic.csv](data/titanic.csv) | Titanic dataset (891 passengers) |
| [requirements.txt](requirements.txt) | Python packages needed |

## Results

| Model | Cross-validation accuracy | Test accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|---|
| Decision Tree (pruned) | 0.815 | 0.821 | 0.794 | 0.725 | 0.758 |
| Naïve Bayes | 0.799 | 0.804 | 0.718 | **0.812** | 0.762 |
| SVM | 0.833 | **0.832** | **0.810** | 0.739 | **0.773** |
| Bagging | 0.827 | 0.821 | 0.776 | 0.754 | 0.765 |
| AdaBoost | **0.834** | 0.804 | 0.783 | 0.681 | 0.729 |
| Voting | 0.830 | 0.821 | 0.785 | 0.739 | 0.761 |

Precision, recall and F1-score are for the "survived" class on the 179 test passengers.

- **Best model:** the SVM, although the best and worst models differ by only 5 test passengers.
- **Noise:** with 30% of training labels flipped and shallow base trees, AdaBoost lost 8.8 points of accuracy and Bagging lost 2.8.
- **Overfitting:** pruning reduced the Decision Tree from about 117 to 43 leaves and narrowed the gap between training and validation accuracy from 15.4 to 11.0 points.

## How to run

Tested with Python 3.12. The notebook takes about 2 minutes to run.

```
git clone https://github.com/MHuzaifaIftikhar/ML-Complex-Computing-Problem.git
cd ML-Complex-Computing-Problem
pip install -r requirements.txt
jupyter notebook Titanic_Ensemble_CCP.ipynb
```

## Dataset

Titanic passenger data, downloaded from the [Data Science Dojo datasets repository](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv).
