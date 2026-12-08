# InternCircle Project 04 – First Machine Learning Classifier

## Overview
This project builds and evaluates a Decision Tree classifier to predict Titanic passenger survival using Scikit-Learn. It follows the InternCircle Project 04 learner guide.

## Objective
Predict the `survived` target using passenger class, sex, age, and fare.

## Dataset
The notebook loads Seaborn's Titanic dataset using `sns.load_dataset("titanic")`. An internet connection may be required the first time the dataset is downloaded. The analysis selects `survived`, `pclass`, `sex`, `age`, and `fare`.

## Workflow
1. Load and inspect the Titanic dataset.
2. Select required columns and handle missing values.
3. Encode sex as a numeric feature.
4. Split data into training and test sets (80/20, random_state=42, stratified).
5. Compare a most-frequent-class baseline.
6. Train `DecisionTreeClassifier(max_depth=4, random_state=42)`.
7. Evaluate using accuracy and a confusion matrix.
8. Compare training and test accuracy for tree depths 1–12.
9. Review feature importance and document limitations.

## Repository Structure
```text
InternCircle_Project04/
├── notebooks/
│   └── Titanic_Survival_Prediction.ipynb
├── outputs/
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── decision_tree.png
│   ├── tree_depth_analysis.png
│   ├── tree_depth_results.csv
│   └── feature_importance.csv
├── reports/
│   └── Model_Results.md
├── README.md
├── requirements.txt
└── .gitignore
```

The charts and CSV outputs are generated when the notebook is run. The `outputs` folder is included in the repository structure; commit the generated files after running the notebook.

## Requirements
Python 3.10+ and the packages listed in `requirements.txt`.

## Run
1. Install dependencies: `pip install -r requirements.txt`
2. Start Jupyter: `jupyter notebook`
3. Open `notebooks/Titanic_Survival_Prediction.ipynb`.
4. Run all cells from top to bottom.

Alternatively, upload the notebook to Google Colab and run all cells. The Seaborn Titanic dataset download requires internet access.

## Submission
Submit:
- A link to the notebook.
- A short write-up of the actual results and limitations.

Before submission, replace the bracketed result prompts in `reports/Model_Results.md` with values from your notebook output.

## Internship
**InternCircle – Project 04 | Data Science & AI**

## Author
**Sai Siddharth N**
