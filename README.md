# 💳 Credit Card Fraud Detection

## Problem
Kredit karta tranzaksiyalarida firibgarlikni aniqlash (Binary Classification)

## Dataset
- 23,387 rows, 30 features (V1-V28, Time, Amount)
- Target: Class (0 = normal, 1 = fraud)

## Preprocessing
- Missing values → SimpleImputer (mean)
- Scaling → StandardScaler
- Pipeline ichida → leakage yo'q ✅

## Results
| Model | ROC-AUC |
|-------|---------|
| Logistic Regression | 0.9731 |
| Random Forest | 0.9872 |
| Gradient Boosting | 0.9586 |

## Best Model
Random Forest: max_depth=10, n_estimators=200 → **0.9971**

## Conclusion
Random Forest eng yaxshi natija berdi.
