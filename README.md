# Maternal Health Risk Classification (MedicalDSS)

## Project Overview
A machine learning classification model built to predict maternal health risk levels (Low, Mid, High) based on clinical parameters such as age, blood pressure, blood sugar, body temperature, and heart rate. The trained model is exported in ONNX format for cross-platform deployment.

## Tech Stack
- **Language:** Python
- **Machine Learning:** Scikit-learn (Gradient Boosting Classifier)
- **Model Export:** ONNX (`Trained_Model.onnx`)
- **Dataset:** UCI Maternal Health Risk Data Set (`Final_Dataset.csv`)

## Files
- `Trained_Model.onnx`: Exported Gradient Boosting model ready for inference.
- `Final_Dataset.csv`: Cleaned dataset used for training and evaluation.
- `Model_Info.txt`: Model architecture, hyperparameters, and evaluation details.