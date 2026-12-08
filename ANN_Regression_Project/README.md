# Customer Salary Prediction

A Streamlit application that estimates a customer's annual salary from
banking and demographic data using an Artificial Neural Network (ANN).

The app uses the saved preprocessing objects and trained TensorFlow model to
prepare each user input and display an estimated salary.

## Overview

This project treats customer salary as a continuous regression target. The
model was trained on the `EstimatedSalary` column from the
`Churn_Modelling.csv` dataset.

The web app accepts:

- Geography
- Gender
- Age
- Account balance
- Credit score
- Customer exit status
- Account tenure
- Number of products
- Credit card ownership
- Active membership status

## Screenshots

![Customer details input](screenshots/app-input.png)

![Salary prediction result](screenshots/app-output.png)

## Model and preprocessing

The training workflow in `experiments.ipynb`:

1. Drops irrelevant customer identifier columns.
2. Removes `EstimatedSalary` as the target value.
3. Encodes gender with `LabelEncoder`.
4. One-hot encodes geography.
5. Scales the feature matrix with `StandardScaler`.
6. Splits the data into training and testing sets.
7. Trains a neural network with ReLU hidden layers and one linear output
   neuron.
8. Uses Adam optimization and mean absolute error as the loss and metric.
9. Saves the preprocessing objects and trained model for the Streamlit app.

The regression network uses 64 neurons in the first hidden layer, 32 neurons
in the second hidden layer, and 1 neuron in the output layer.

## Project files

| File | Description |
| --- | --- |
| `app.py` | Streamlit application for salary prediction |
| `experiments.ipynb` | Data preparation, model training, and TensorBoard logging |
| `prediction.ipynb` | Example workflow for loading and testing the model |
| `Churn_Modelling.csv` | Source dataset |
| `model.h5` | Trained Keras/TensorFlow regression model |
| `label_encoder_gender.pkl` | Saved gender label encoder |
| `one_hot_encoder_geo.pkl` | Saved geography one-hot encoder |
| `scaler.pkl` | Saved feature scaler |
| `requirements.txt` | Pinned Python dependencies |
| `logs/` | TensorBoard training event files |

Keep `app.py`, `model.h5`, and the three `.pkl` files in the same directory.
The app loads these artifacts using relative paths.

## Requirements

- Windows, 64-bit
- Python 3.11
- Conda or venv

The pinned dependencies include TensorFlow, Streamlit, pandas, NumPy,
scikit-learn, TensorBoard, and Matplotlib.

## Installation

Open PowerShell and move to this project directory:

```powershell
cd C:\Users\HP\Desktop\DeepLearning\ANN_Regression
```

Create and activate a Conda environment:

```powershell
conda create -n ann-regression python=3.11 pip -y
conda activate ann-regression
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
```

Alternatively, create a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
```

Use the same scikit-learn version used to generate the saved `.pkl` objects
to avoid encoder or scaler compatibility issues.

## Run the application

From `ANN_Regression`, run:

```powershell
streamlit run app.py
```

Streamlit will print a local URL, usually `http://localhost:8501`. Open that
URL in a browser, enter the customer values in the sidebar or page controls,
and the app will display:

```text
The Customer Estimated Salary: Rs. <prediction>
```

The displayed value is a model estimate and should not be treated as a
guaranteed salary.

## Monitor training

To inspect saved TensorBoard event logs:

```powershell
tensorboard --logdir logs
```

Then open the URL printed by TensorBoard, usually `http://localhost:6006`.

## Retraining

Open `experiments.ipynb` in Jupyter or VS Code and run the cells from top to
bottom. The notebook performs the preprocessing, creates the split, trains the
ANN, and saves the resulting model and preprocessing objects. Re-run the
Streamlit app after retraining so it loads the updated artifacts.
