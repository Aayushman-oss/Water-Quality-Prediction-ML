# Water Quality Prediction and Analysis

---
### Student Information:
---
**Name of Student:** AAYUSHMAN RAJEEV VERMA

**AICTE Student ID:** STU688b856f3cd331753974127

**College Name:** B. K. Birla College, Kalyan

---

**VOIS AICTE Batch 2 (2026–2027) – Machine Learning Project**

A machine learning project that predicts whether a water sample is **potable (1)** or **non-potable (0)** from nine water-quality measurements. The complete workflow (data examination, cleaning, EDA, modelling, tuning, evaluation, feature importance and sample prediction) is in a single Jupyter Notebook.

> **Disclaimer:** This is an educational project. Predictions are not a substitute for certified laboratory testing or regulatory approval of drinking water.

---

## Dataset

- **File:** `WaterQualityPrediction.csv`
- **Size:** 3,276 samples, 10 columns
- **Features (9):** pH, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic_carbon, Trihalomethanes, Turbidity
- **Target:** `Potability` (1 = potable, 0 = non-potable)
- **Class balance:** 1,998 non-potable (61.0%) and 1,278 potable (39.0%)
- **Missing values:** `ph` 491 (15.0%), `Sulfate` 781 (23.8%), `Trihalomethanes` 162 (4.9%)

## Project Workflow

1. **Data examination:** shape, data types, statistics, missing values, duplicates, invalid and infinite values, outliers
2. **Data cleaning:** numeric conversion, validation of target labels and physically impossible values; outliers inspected but kept; no rows needed to be removed
3. **EDA:** histograms, boxplots, violin plots, scatterplots, correlation heatmap, VIF
4. **Data preparation:** stratified 80/20 train-test split; median imputation with missing-value indicators inside the pipelines (no data leakage); scaling for distance-based models
5. **Modelling:** 8 classifiers trained independently with default settings
6. **Tuning:** GridSearchCV / RandomizedSearchCV with 5-fold stratified cross-validation on the training set only
7. **Evaluation:** accuracy, precision, recall, F1, ROC-AUC, confusion matrices, ROC and precision-recall curves
8. **Feature importance:** impurity-based and permutation importance
9. **Sample prediction and model saving** with Joblib

## Models Compared

Logistic Regression, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, HistGradientBoosting, SVM (RBF), KNN, plus a Dummy majority-class baseline. XGBoost is used automatically if installed.

## Results

| Item | Result |
|---|---|
| Selected model | Random Forest (chosen by cross-validated accuracy on the training set) |
| Test accuracy | 0.655 (majority-class baseline: 0.610) |
| Potable precision / recall / F1 | 0.634 / 0.277 / 0.386 |
| Macro F1 | 0.573 |
| ROC-AUC | 0.643 |
| Confusion matrix | TN = 359, FP = 41, FN = 185, TP = 71 |
| Most influential features (permutation importance) | Sulfate, pH, Solids |

**Key findings**
- No single feature differs significantly between potable and non-potable samples, and the features are largely independent (maximum VIF ≈ 1.04).
- Different algorithms and tuning searches all end up in a narrow accuracy range, so the dataset itself limits performance.
- The best model finds only a minority of the potable samples (recall 27.7%), so accuracy alone should not be over-interpreted.
- Feature importance shows what the model relies on, not what causes water to be potable.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- SciPy
- Joblib

## How to Run

```bash
git clone <your-repository-url>
cd <repository-folder>
pip install pandas numpy matplotlib seaborn scikit-learn scipy joblib jupyter
jupyter notebook Water_Quality_Prediction_and_Analysis.ipynb
```

Keep `WaterQualityPrediction.csv` in the same folder as the notebook, then use **Run All**. Hyperparameter tuning takes a few minutes. The notebook saves the trained model as `water_potability_model.joblib`.

## Repository Structure

```
├── Water_Quality_Prediction_and_Analysis.ipynb
├── WaterQualityPrediction.csv
└── README.md
```

## Limitations

- Predictive performance is modest because the classes overlap strongly.
- The test set has 656 samples, so metrics for the potable class carry noticeable uncertainty.
- About 39% of rows have at least one missing value, and median imputation is a simple approach.
- The origin of the labels is not documented, so the model may not represent other regions.
- The decision threshold was left at the default 0.5.

## Future Scope

- Collect more water samples to improve reliability.
- Try more models, such as XGBoost and ensemble methods, with further tuning.
- Test other missing-value methods, such as KNN-based imputation.
- Adjust the decision threshold to reduce unsafe water predicted as potable.
- Test the model on data from other regions.
- Build a simple web interface (for example with Streamlit) for entering values and getting predictions.

## Author

**Your Name**
VOIS AICTE Batch 2 (2026–2027)
