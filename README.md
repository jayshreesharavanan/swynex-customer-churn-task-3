
# Customer Churn Prediction - Task 3

## Internship
SWYNEX Technologies - Data Science Internship

## Project Overview
This project compares a majority baseline classifier
with a Logistic Regression model to predict customer
churn using a supplied synthetic dataset.

## Dataset
- Total records: 160
- Unique customers: 8
- Retained records: 128
- Churned records: 32
- Training records: 120
- Testing records: 40
- Training customers: 6
- Testing customers: 2

## Methodology
1. Loaded the prepared dataset from Task 2.
2. Validated the dataset for missing and invalid values.
3. Used GroupShuffleSplit with a test size of 0.25
   and random state of 42.
4. Prevented customer overlap between training and
   testing datasets.
5. Applied StandardScaler to numerical features.
6. Applied OneHotEncoder to the contract feature.
7. Fitted preprocessing exclusively on training data.
8. Trained a majority baseline using DummyClassifier.
9. Trained a Logistic Regression classifier.
10. Compared both models using evaluation metrics.

## Model Performance

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Majority Baseline | 77.5% | 0.0 | 0.0 | 0.0 |
| Logistic Regression | 77.5% | 0.0 | 0.0 | 0.0 |

Both models correctly classified 31 retained records
but failed to identify all 9 churned records.

Precision was undefined because no positive predictions
were made and was reported as zero using zero_division=0.

## Validation Results
All six validation tests passed:

- Normal input validation
- Empty dataset detection
- Invalid churn value detection
- Customer overlap verification
- Preprocessing feature consistency
- Prediction count verification

## Assumptions and Decisions
- Churn value 0 represents retention.
- Churn value 1 represents churn.
- Customer ID is used for grouping, not prediction.
- Numerical features are standardised.
- All three contract categories are one-hot encoded.
- The default Logistic Regression classification
  threshold is retained.
- No model tuning is performed using testing data.
- Only supplied synthetic data is used.

## Limitations
- The dataset is small and imbalanced.
- Only eight unique customers are represented.
- The test dataset contains only two unique customers.
- Neither model successfully detects churned records.
- Logistic Regression does not outperform the baseline.
- Previous exploratory analysis used the full dataset.
- Results are educational and cannot establish
  real-world predictive performance.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Reproduction Instructions
1. Open customer_churn_models.ipynb in Google Colab.
2. Upload customer_churn_eda_data.csv and split_plan.csv.
3. Install required libraries if unavailable.
4. Run all notebook cells in order.
5. Review the generated metrics, predictions,
   visualisations and validation results.

## Conclusion
The project successfully implemented and evaluated
two classification models while maintaining a
customer-level separation between training and
testing data.

The results demonstrate why accuracy alone is
insufficient when evaluating imbalanced classification
problems. Future improvements could investigate
class weighting, additional features and larger datasets
using appropriate training-only validation.
