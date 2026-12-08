# Project 04 – Model Results and Limitations

## Objective
Predict whether a Titanic passenger survived using passenger class, sex, age, and fare with a Scikit-Learn Decision Tree classifier.

## Dataset and Preparation
- Dataset: Seaborn Titanic dataset (`sns.load_dataset("titanic")`)
- Selected columns: `survived`, `pclass`, `sex`, `age`, `fare`
- Rows with missing values in the selected columns were removed.
- `sex` was encoded as female = 1 and male = 0.
- Target: `survived`; features: `pclass`, `sex`, `age`, `fare`.

## Model Setup
- Train/test split: 80% training and 20% testing
- `random_state=42`
- `stratify=y`
- Baseline: most-frequent-class classifier
- Model: `DecisionTreeClassifier(max_depth=4, random_state=42)`

## Results
After running all notebook cells, copy the actual values from the notebook output:

- Baseline accuracy: **[Insert result]**
- Decision Tree test accuracy: **[Insert result]**
- Best test accuracy across depths 1–12: **[Insert result and depth]**
- Most important feature: **[Insert feature from feature importance output]**
- Confusion matrix: **[Insert 2 × 2 matrix]**

## Confusion Matrix Interpretation
The matrix is printed in the order `[[TN, FP], [FN, TP]]`:
- TN: correctly predicted non-survivors.
- FP: non-survivors incorrectly predicted as survivors.
- FN: survivors incorrectly predicted as non-survivors.
- TP: correctly predicted survivors.

## Limitations
1. Rows with missing values in selected columns are removed, reducing the amount of data used.
2. Only four passenger features are included.
3. The dataset is historical and relatively small.
4. Accuracy alone can hide differences between false positives and false negatives.
5. A decision tree can overfit when its depth becomes too large.

## Conclusion
The project demonstrates a basic supervised machine learning workflow: data preparation, train/test split, baseline comparison, Decision Tree training, evaluation, feature importance, and overfitting analysis. The final conclusions should be based on the actual notebook results.
