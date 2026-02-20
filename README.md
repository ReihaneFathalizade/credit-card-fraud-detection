#  Credit Card Fraud Detection with Imbalanced Data

##  Overview
This project aims to detect fraudulent transactions using machine learning techniques on a highly imbalanced dataset. Different strategies were applied to handle class imbalance and improve fraud detection performance.

##  Dataset
Credit Card Fraud Detection Dataset from Kaggle  
- Extremely imbalanced (0.17% fraud cases)

##  Project Workflow
1. Feature scaling on the `Amount` column
2. Stratified train-test split
3. Training XGBoost on the original dataset
4. Handling class imbalance using SMOTE
5. Training LightGBM on the balanced dataset
6. Model evaluation and comparison

##  Models
- XGBoost
- LightGBM

##  Evaluation Metrics
- ROC-AUC Score
- Confusion Matrix

##  Results
Applying SMOTE improved the recall of the fraud class and enhanced the model’s ability to detect fraudulent transactions compared to the model trained on the original imbalanced dataset.

## Tech Stack
Python  
Scikit-learn  
XGBoost  
LightGBM  
Imbalanced-learn  
Pandas  
NumPy  
Matplotlib / Seaborn

##  How to Run

```bash
git clone https://github.com/reihane-fathalizade/fraud-detection.git
cd fraud-detection
pip install -r requirements.txt
python main.py