# Explainable Credit Scoring with Fairness Constraints

An educational machine learning project for credit risk prediction using Python, Logistic Regression, Gradient Boosting, SHAP, and Fairlearn. It focuses on transparent predictions, individual explanations, and fairness evaluation.

## Objectives
- Predict the probability of credit default.
- Compare a baseline model with a boosting model.
- Explain individual predictions using SHAP reason codes.
- Evaluate performance and fairness across relevant groups.
- Apply a fairness mitigation technique and compare the trade-off with predictive performance.

## Dataset
Suggested dataset: [UCI Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients). Use the dataset according to its terms and document the target and sensitive attributes used.

## Technologies
- Python
- Pandas and NumPy
- Scikit-learn
- SHAP
- Fairlearn
- Matplotlib and Seaborn
- Jupyter Notebook

## Methodology
1. Load and explore the dataset.
2. Clean data and prepare features.
3. Split data into training and test sets.
4. Train Logistic Regression and Gradient Boosting models.
5. Evaluate accuracy, precision, recall, F1-score, and ROC-AUC.
6. Generate SHAP explanations for individual predictions.
7. Measure group fairness using selection rates and error rates.
8. Apply a fairness mitigation method and compare results.

## Suggested Project Structure
```text
Explainable-Credit-Scoring/
├── data/
├── notebooks/
├── src/
├── results/
├── requirements.txt
└── README.md
```

## Getting Started
```bash
git clone <your-repository-url>
cd Explainable-Credit-Scoring
pip install -r requirements.txt
```

Suggested `requirements.txt`:
```text
pandas
numpy
scikit-learn
shap
fairlearn
matplotlib
seaborn
jupyter
```

## Expected Outcomes
- Credit default risk predictions
- Model performance comparison
- Individual prediction explanations
- Group fairness metrics
- Analysis of fairness and accuracy trade-offs

## Future Scope
- Interactive Streamlit dashboard
- Additional model comparisons
- Model monitoring and drift detection

## Disclaimer
This project is for educational and research purposes only. It is not intended for real-world lending decisions. Fairness metrics do not guarantee the absence of discrimination.

## GitHub Topics
`machine-learning` `credit-risk-prediction` `credit-scoring` `explainable-ai` `shap` `fairlearn` `python` `data-science` `algorithmic-fairness`
