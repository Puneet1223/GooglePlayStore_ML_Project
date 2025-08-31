# App Ratings Prediction (Machine Learning Project)

## Overview
This project builds a Machine Learning model to analyze and predict Google Play Store app ratings using various features such as app size, category, installs, and Android version requirements.
The goal is to explore the dataset, perform preprocessing, and compare regression models to evaluate their performance.
## Project Structure
MyML_Project/          
│── requirements.txt       # Dependencies list
│── README.md              # Project documentation
│── notebooks/             # Jupyter notebooks (data exploration, training)
│   └── analysis.ipynb
│── dataset/               # Dataset folder (optional, may be ignored in Git)
│   └── apps.csv
│── src/                   # Source code scripts
│   └── train.py           # Training pipeline

## Installation
Clone the repository:
git clone https://github.com/Puneet1223/GooglePlayStore_ML_Project.git
cd /Users/puneetchhonker/GooglePlayStore_ML_Project
Install required dependencies:
pip install -r requirements.txt

## Usage
Exploration & Training
Open the Jupyter Notebook in the notebooks/ folder and run the cells to explore data, clean it, and train the model.
Load Trained Model
You can directly load the trained model (model.pkl) for predictions:
import pickle

# Example prediction
sample = [[50, 100000, 4]]  # Example feature input
print("Predicted Rating:", model.predict(sample))
📊 Results
The baseline Linear Regression model gave the following results:
MSE (Train): 0.2269
MSE (Test): 0.2243
R² Score (Test): 0.148
📌 This indicates the model explains ~15% of the variance. Further improvements can be achieved using feature engineering and advanced models (Random Forest, XGBoost, etc.).
🔧 Next Steps
Improve feature engineering (e.g., extracting numerical features from text fields).
Try advanced models: Random Forest, Gradient Boosting, XGBoost.
Perform hyperparameter tuning.
Use cross-validation for more reliable performance metrics.
 
## Author
Puneet Kumar
📧 Email : puneetrajpoot513@gmail.com
🌐 GitHub : Puneet1223 
