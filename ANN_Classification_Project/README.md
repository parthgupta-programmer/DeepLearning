# Customer Churn Prediction

A Streamlit app that predicts whether a bank customer is likely to leave (churn), using a trained artificial neural network.

The app collects customer details, applies the saved encoders and scaler used during training, and displays a churn prediction.

## Screenshots

![Customer details input](screenshots/app-input.png)

![Salary prediction result](screenshots/app-output.png)

## Project files

- `app.py` — Streamlit prediction app.
- `experiments.ipynb` — notebook for data preparation and model training.
- `prediction.ipynb` — prediction notebook.
- `Churn_Modelling.csv` — dataset used in the training workflow.
- `model.h5` — trained neural network.
- `label_encoder_gender.pkl`, `one_hot_encoder_geo.pkl`, `scaler.pkl` — preprocessing objects required by the app.
- `logs/` — TensorBoard training logs.
- `requirements.txt` — Python dependencies.

Keep the model and `.pkl` files in the same folder as `app.py`; the app loads them using relative paths.

## Requirements

- Windows, 64-bit
- Python 3.11
- Conda

The dependencies are pinned in `requirements.txt`, including TensorFlow 2.22.0 and NumPy 2.2.6. Use the same scikit-learn version as the one used to create the saved preprocessing objects whenever possible.

## Setup

From PowerShell, in the project directory:

```powershell
conda create -n ann-classification python=3.11 pip -y
conda activate ann-classification
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check