# Waste Management System

The Waste Management System is a machine learning project that classifies waste images into two categories:

- Organic
- Recyclable

It includes a Streamlit web app for predictions, a saved TensorFlow/Keras model, and a notebook used to train the model.

## Overview

The project follows this flow:

1. Train a CNN model in `Waste_Management_System.ipynb`
2. Save the trained model as `Waste Management System.h5`
3. Load the model in `app.py`
4. Upload an image in the Streamlit app and get a prediction

The notebook handles data loading, preprocessing, training, evaluation, and model export using the waste classification dataset.

## Repository Structure

- `app.py` - Streamlit application for waste image classification
- `Waste_Management_System.ipynb` - Notebook for training and experimenting with the model
- `Waste Management System.h5` - Saved model used by the app
- `requirements.txt` - Python dependencies
- `readme.md` - Project documentation

## How the App Works

When a user uploads an image, the app performs the following steps before making a prediction:

1. Resizes the image to `224 x 224`
2. Converts the image to a NumPy array
3. Normalizes pixel values by dividing by `255.0`
4. Adds a batch dimension for model inference
5. Uses the trained model to predict the waste category

The current label mapping is:

- `0` - Organic
- `1` - Recyclable

## Quick Start

### 1) Create a virtual environment

Windows PowerShell:

```powershell
python -m venv venv
(Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned)
.\venv\Scripts\Activate.ps1
```

### 2) Install dependencies

```powershell
pip install -r requirements.txt
```

If Pillow is not installed, add it as well:

```powershell
pip install pillow
```

### 3) Confirm the model file is present

Make sure `Waste Management System.h5` is available in the project root, next to `app.py`.

### 4) Run the Streamlit app

```powershell
streamlit run app.py
```

The app will open in your browser, usually at `http://localhost:8501`.

## Notebook

Use `Waste_Management_System.ipynb` if you want to retrain the model or review the training workflow.

Typical notebook steps include:

- Loading the dataset
- Inspecting sample images and class balance
- Preprocessing images for training
- Training a CNN model
- Evaluating the model
- Saving the final model as `.h5`

## Requirements

The project uses the following packages:

- numpy
- pandas
- tensorflow
- scikit-learn
- matplotlib
- seaborn
- jupyter
- streamlit
- opencv-python
- tqdm

## Notes

- The model expects RGB images sized `224 x 224 x 3`.
- Keep the label mapping consistent if you retrain the model.
- The repository is designed so the notebook trains the model and the app uses the saved `.h5` file for inference.

## Future Improvements

- Add a confusion matrix and other evaluation metrics
- Show prediction confidence in the UI
- Save the class mapping explicitly from training
- Add Docker support for easier deployment


