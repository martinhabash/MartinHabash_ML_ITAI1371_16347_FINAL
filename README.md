# ITAI 1371 Final: Telco Customer Churn (Classification)

Martin Habash, individual submission. Dataset: [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (7,043 customers, target `Churn`).

## Project objective
Predict which telecommunications customers will cancel their service. The target is Churn (Yes or No), so this is a classification problem. The final trains and compares six models and two ensembles.

## What is in this repo
- `Telco_Customer_Churn_Final.ipynb`: midterm preprocessing with corrections (Part A) and the final exam work (Part B). All cells have been run.
- `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`: the dataset.
- `Model_Comparison_Table.pdf`: validation and test metrics for all models.
- `ModelDiscussion_Telco_Churn.xlsx`: model statistics workbook (validation, test, comparison, discussion).
- `Final_Report_Telco_Churn.pdf`: approach, best and worst model, ensembles.
- `Final_Presentation.pdf`: 4 slides.
- `Journals/`: contribution journal, reflection journal and a project status note.
- `figures/` and `tables/`: plots and result tables produced by the notebook.

The midterm was a team project. Its files are in the team repository: https://github.com/Nagi6055/ITAI-1371-ML-Final

## Method in short
Stratified 70/15/15 split. Scaling, encoding and random oversampling fitted on the training set only. Six models (Logistic Regression, Decision Tree, Random Forest, XGBoost, KNN, SVC). Models whose train F1 was more than 0.10 above validation F1 were retrained using validation only. A voting ensemble and a Bayesian model-averaging ensemble were built from the best 3 models and evaluated on validation and test.

## Headline results (test set)
| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| Random Forest (best F1) | 0.775 | 0.643 | 0.838 |
| Logistic Regression (best ROC-AUC) | 0.760 | 0.629 | 0.845 |
| KNN (weakest) | 0.700 | 0.598 | 0.814 |

## Run it
Python 3 with scikit-learn, xgboost, pandas, matplotlib and seaborn. Keep the CSV in `data/`, then run all cells of the notebook.
