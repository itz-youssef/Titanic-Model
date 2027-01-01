# Titanic Survival Prediction | Random Forest

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A classic tabular classification exercise predicting the historical Titanic passenger survival label from a deliberately small feature set.

## Model design

- Dataset: [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic).
- Encode `Sex`, impute mean `Age`, select `Pclass`, `Sex`, `Age` and `SibSp`.
- Split the labeled training data 80/20 with random state 42.
- Fit a Random Forest with 100 trees and calculate holdout accuracy.

## Reproduce the experiment

1. Clone this repository and open [`titanic (1).ipynb`](titanic%20(1).ipynb) in Jupyter or a hosted notebook environment.
2. Install the dependencies (prefer a fresh virtual environment):

   ```bash
   pip install pandas numpy scikit-learn jupyter
   ```
3. Attach the Titanic competition files, or update the notebook path `/kaggle/input/titanic/train.csv`.
4. Run the notebook from top to bottom.

## Interpretation and limitations

The committed notebook does not contain a verified accuracy output. Mean imputation currently happens before the split; move it into a training-only preprocessing pipeline for a stricter experiment. This does not submit a competition prediction file.
