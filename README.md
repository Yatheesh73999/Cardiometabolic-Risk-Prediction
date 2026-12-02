# Cardiometabolic Risk Prediction

A reproducible machine-learning workflow that compares a Keras artificial neural network (ANN) with Logistic Regression for binary classification using synthetic cardiometabolic data.

> **Important:** The dataset is synthetic and does not represent real patients or clinical evidence. This project is for demonstrating a machine-learning workflow only. Its predictions are not medical advice, a diagnosis, or a clinical risk estimate.

## Project contents

- `cardiometabolic_risk_ann.ipynb` — data checks, exploratory analysis, stratified training and evaluation, validation-based threshold selection, model comparison, and an example prediction workflow.
- `synthetic_cardiometabolic_neural_network_dataset.csv` — synthetic dataset with 8,000 rows, 13 input features, and the `elevated_cardiometabolic_risk` target.

After running the notebook, it saves the trained model, fitted scaler, and inference metadata to `artifacts/`. These are generated locally and are not included in the repository.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook cardiometabolic_risk_ann.ipynb
```

Run the notebook cells from top to bottom. The CSV is loaded from the project directory. If it is unavailable, the notebook offers a Google Colab upload fallback.

## Workflow

1. Validate the dataset and inspect class balance and feature distributions.
2. Create stratified training, validation, and test splits; fit preprocessing on training data only.
3. Train a small regularized Keras ANN and a Logistic Regression baseline.
4. Select a classification threshold using validation data and compare both models on the held-out test data.
5. Save the model together with its fitted scaler, feature order, and threshold, then verify example predictions.

Results can vary between environments and library versions. The notebook computes its metrics when run.
