# Steph_Curry_Shot_Pred
Machine learning project that predicts Steph Curry’s shot success using NBA shot-tracking data (2009–2019). Built an end-to-end pipeline with feature engineering, preprocessing, and a Random Forest classifier.

🏀 Predicting Steph Curry’s Shot Success

Machine learning model to predict whether Steph Curry makes a shot using NBA shot-tracking data (2009–2019).

📌 Overview

This project builds a supervised classification model to predict shot success (shot_made_flag) based on historical NBA data. Features include shot location, shot type, game context, and team information.

A tree-based model was trained using a full preprocessing and modeling pipeline.

📂 Dataset

Source: NBA shot data via nba_api

Time Period: 2009–2019 (Regular Season + Playoffs)

Samples: 13,958 shots

Target: shot_made_flag (0 = Miss, 1 = Make)

Each row represents a single shot attempt.

🛠️ Tech Stack

Python

pandas

numpy

matplotlib

scikit-learn

category_encoders

🧪 Project Workflow

Data Wrangling

Feature Engineering

Temporal Train/Val/Test Split

Baseline Modeling

ML Pipeline Construction

Model Evaluation

Hyperparameter Tuning

Performance Analysis

🧩 Feature Engineering

Custom features include:

sweet_spots: High-probability shooting zones

center_shots_made: Center restricted-area shots

Engineered categorical features

Preprocessing steps:

Ordinal encoding for categorical variables

Mean/median imputation for missing values

📊 Data Splitting Strategy

Data was split chronologically to prevent data leakage:

Set	Seasons	Samples
Training	2009–2017	11,081
Validation	2017–2018	1,168
Test	2018–2019	1,709

This simulates real-world prediction scenarios.

📈 Baseline

Baseline accuracy (most frequent class):

0.527


All trained models outperform this baseline.

🤖 Machine Learning Pipeline

A Scikit-learn pipeline was implemented:

OrdinalEncoder
→ SimpleImputer
→ RandomForestClassifier


Initial parameters:

max_depth: 5

n_estimators: 25

This ensures reproducibility and clean preprocessing.

🚀 Model Performance
Training / Validation Accuracy
Dataset	Accuracy
Training	0.722
Validation	0.674
Test Accuracy
0.684


The model demonstrates consistent generalization.

🔍 Hyperparameter Tuning

GridSearchCV was used to optimize:

max_depth

n_estimators

imputer strategy

Best configuration:

{
  'randomforestclassifier__max_depth': 5,
  'randomforestclassifier__n_estimators': 25,
  'simpleimputer__strategy': 'mean'
}

📐 Evaluation Metrics

Based on the instructor’s confusion matrix:

Metric	Score
Precision	0.582
Recall	0.675

Interpretation:

Precision: 58% of predicted makes were correct

Recall: 67% of actual makes were detected

▶️ How to Run
Clone Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

Install Dependencies
pip install pandas numpy matplotlib scikit-learn category_encoders

Launch Notebook
jupyter notebook


Run all cells in the main notebook.

⚠️ Limitations

No defensive pressure data

No fatigue or player tracking

Ordinal encoding imposes artificial ordering

Limited temporal modeling

🌱 Future Improvements

Replace ordinal encoding with target encoding

Try gradient boosting models

Add shot streak features

Incorporate advanced player tracking data

Apply sequence models

📁 Repository Structure
├── data/
│   └── curry_shots.csv
├── notebook/
│   └── sprint_challenge.ipynb
├── README.md
└── requirements.txt


(Adjust to match your repo.)

👤 Author

Corey Williams
BloomTech Data Science Program
Sprint 2 - Machine Learning 

LinkedIn: www.linkedin.com/in/
corey-williams-alpha

GitHub: https://github.com/blackbox55

⭐ Why This Project Matters

This project demonstrates:

End-to-end ML pipeline design

Feature engineering

Temporal validation

Hyperparameter tuning

Real-world sports analytics application
