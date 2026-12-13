# Results Summary

The executed notebook uses 300 synthetic records and an 80/20 stratified train/test split (240 training records and 60 test records).

| Model | Accuracy | Precision (Fail) | Recall (Fail) | F1-score (Fail) |
|---|---:|---:|---:|---:|
| Decision Tree | 0.700 | 0.400 | 0.118 | 0.182 |
| Logistic Regression | 0.733 | 0.667 | 0.118 | 0.200 |

The notebook selects Logistic Regression because it has the higher Fail-class F1-score and precision, while recall is tied. Its confusion matrix (actual rows, predicted columns; order Pass, Fail) is:

| | Predicted Pass | Predicted Fail |
|---|---:|---:|
| Actual Pass | 42 | 1 |
| Actual Fail | 15 | 2 |

**Interpretation:** The model misses 15 of the 17 actual Fail cases in this test split. Although Logistic Regression is the better of the two tested models by Fail-class F1-score, its low Fail recall means it is not suitable for operational early-warning use without improvement and validation on representative real data. The result should be interpreted honestly as a limitation of this small synthetic demonstration.
