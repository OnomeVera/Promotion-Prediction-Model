1. Buildin a Promotion Prediction Model
We want to:


pip install pandas scikit-learn xgboost


import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.metrics import classification_report, roc_auc_score
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
import xgboost as xgb


Preprocess your data

Train a classification model

Evaluate it

Interpret important features (to address Abdullah’s concern about bias)

2) Decide Modeling Approach

Since your target is binary (Promoted: Yes/No), this is a classification problem.

We will:

✔ Encode categorical features
✔ Derive useful features (Age, Tenure)
✔ Split data into training and test sets
✔ Try basic models
✔ Compare performance
✔ Interpret feature importance