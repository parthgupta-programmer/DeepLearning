# Deep Learning Projects

This repository contains TensorFlow and Streamlit projects built with
Artificial Neural Networks (ANN).

## Projects

| Project | Type | Description |
| --- | --- | --- |
| [ANN Classification](ANN_Classification_Project/README.md) | Binary classification | Predicts whether a bank customer is likely to leave the bank |
| [ANN Regression](ANN_Regression_Project/README.md) | Regression | Estimates a customer's annual salary from customer attributes |

Both projects use the `Churn_Modelling.csv` dataset, saved preprocessing
objects, and TensorFlow/Keras ANN models.

## Repository structure

```text
DeepLearning/
|-- ANN_Classification_Project/
|   |-- app.py
|   |-- experiments.ipynb
|   |-- prediction.ipynb
|   |-- model.h5
|   `-- requirements.txt
`-- ANN_Regression_Project/
    |-- app.py
    |-- experiments.ipynb
    |-- prediction.ipynb
    |-- model.h5
    `-- requirements.txt
```

## Requirements

- Windows 10 or 11
- Python 3.11
- Conda or Python `venv`
- TensorFlow, Streamlit, pandas, NumPy, and scikit-learn

## Quick start

Open PowerShell in the repository root, then choose one of the projects.

### Classification app

```powershell
cd ANN_Classification_Project
conda create -n ann-classification python=3.11 pip -y
conda activate ann-classification
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
streamlit run app.py
```

### Regression app

```powershell
cd ANN_Regression_Project
conda create -n ann-regression python=3.11 pip -y
conda activate ann-regression
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
streamlit run app.py
```

Streamlit will print a local URL, usually `http://localhost:8501`.

## Training and TensorBoard

Open `experiments.ipynb` in Jupyter or VS Code and run all cells to retrain a
model. Saved `.pkl` preprocessing objects and the `.h5` model are required by
the corresponding Streamlit app.

From the project directory, view the saved training logs:

```powershell
tensorboard --logdir logs
```