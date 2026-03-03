# Energy-Output-Predictor using PyTorch ANN 

## Project Overview
This project builds a **Deep Learning regression model using PyTorch** to predict the **energy output of a power plant** based on environmental conditions.

The model learns relationships between temperature, pressure, humidity, and vacuum to estimate the **net hourly electrical energy output (PE)**.

---

## Dataset
The dataset contains operational data from a power plant.

Features used:
- Temperature (AT)
- Exhaust Vacuum (V)
- Ambient Pressure (AP)
- Relative Humidity (RH)

Target variable:
- PE (Net Hourly Electrical Energy Output)

---

## Technologies Used
- Python
- PyTorch
- Scikit-learn
- Pandas
- NumPy
- Matplotlib

---

## Project Workflow

1. Data Loading and Exploration
2. Feature Selection
3. Train-Test Split
4. Feature Scaling using StandardScaler
5. Neural Network Model Construction
6. Model Training
7. Validation and Loss Monitoring
8. Model Evaluation using R² score

---

## Model Architecture

Artificial Neural Network:

Input Layer → 4 Features

Hidden Layers:
- Linear Layer
- ReLU Activation
- Linear Layer

Output Layer:
- Regression Output

Loss Function:
- Mean Squared Error (MSE)

Optimizer:
- Adam Optimizer

---

## Results

The ANN model successfully predicts power plant energy output with good regression performance.

Evaluation Metrics:
- Mean Squared Error (MSE)
- R² Score

---


## Future Improvements

- Hyperparameter tuning
- Model comparison with Random Forest / XGBoost
- Deploy model using Flask or FastAPI
- Build dashboard for predictions

---

## Author

Aditya Jadkar
