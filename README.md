# Credit Risk Modelling & Evaluation Using Python

## Objective
To assess borrower creditworthiness using logistic regression and evaluate the financial implications of credit risk misclassification.

## Dataset & Tools
- South German Credit Dataset: 1,000 records
- Python, Pandas, Matplotlib, Scikit-learn and Google Colab

## Methodology
- Data preprocessing and exploratory data analysis
- Variable selection and categorical encoding
- Logistic regression with an 80:20 train-test split
- Model evaluation and misclassification cost analysis

## Key Results

| Metric | Result |
|---|---:|
| Baseline Accuracy | 70% |
| Model Accuracy | 77% |
| Recall | 45% |
| Baseline Cost | 300 units |
| Model Cost | 178 units |
| Illustrative Cost Reduction | 40.67% |

## Business Insight
The model reduced illustrative misclassification costs by 40.67% against an all-good-risk baseline. However, the low recall highlights the importance of evaluating credit risk models beyond accuracy.

## Limitations
Historical data, assumed cost values and limited model validation restrict real world applicability. This is an educational project developed through AI-assisted learning.

## Data Source
[South German Credit – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/573/south+german+credit)

Dataset by Ulrike Grömping. License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
