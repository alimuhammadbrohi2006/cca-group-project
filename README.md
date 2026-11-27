# AI-Powered Student Performance Prediction & Early Warning System

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web_App-000000?logo=flask)
![ML](https://img.shields.io/badge/Machine_Learning-scikit--learn-F7931E?logo=scikit-learn)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)

An academic machine learning web application that identifies students who may need additional academic support, using prior grades, attendance, study habits and other indicators.

**Course:** Machine Learning (AI-3202) — Lab 14, Complex Computing Activity  
**Institution:** Dawood University of Engineering & Technology, Karachi — BS Artificial Intelligence, Batch 2024F.

## Features

- Dashboard with student risk statistics and Chart.js visualizations.
- Student record management, search, filtering and CSV exports.
- Risk prediction using Random Forest, Logistic Regression or their average probability.
- K-Means student behavior profiles and personalized support recommendations.
- Early warning and intervention tracking.
- Model evaluation reports with confusion matrices, feature importance and clustering analysis.

## Architecture

```text
UCI Student Performance dataset
    -> preprocessing and training (train_model.py)
    -> saved models and metadata (models/)
    -> inference and SQLite (database.py)
    -> Flask routes (app.py)
    -> responsive web UI (templates/, static/)
```

## Model evaluation

Results reproduced on a stratified 80/20 split of the 395-record mathematics dataset (79 test records; random seed 42).

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 92.41% | 91.14% |
| Precision | 88.46% | 85.19% |
| Recall | 88.46% | 88.46% |
| F1-score | 88.46% | 86.79% |
| ROC-AUC | 97.82% | 96.37% |

The target is G3 below 10 out of 20. G3 is excluded from classifier inputs. K-Means describes three groups; it is not a supervised risk classifier. These holdout results do not establish performance on university students.

## Local setup

The source files must be present in the repository before running these commands.

```bash
git clone https://github.com/alimuhammadbrohi2006/cca-group-project.git
cd cca-group-project
python -m venv .venv
```

Activate the environment on Windows PowerShell: `.\.venv\Scripts\Activate.ps1`  
On Linux/macOS: `source .venv/bin/activate`

```bash
python -m pip install -r requirements.txt
python train_model.py
python app.py
```

Open http://127.0.0.1:5000. The application initializes its SQLite database and synthetic demonstration records on first launch. Internet access is required for CDN-hosted frontend libraries.

## Project layout

```text
app.py
database.py
train_model.py
requirements.txt
dataset/student_data.csv
models/
templates/
static/
README.md
.gitignore
```

## Team

Muhammad Ibrahim · Noman Ali · Ali Muhammad · Muhammad Gulab

## Dataset and responsible use

Dataset: [UCI Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance), Cortez and Silva (2008). The data represents Portuguese secondary-school students, not DUET students.

This is an educational prototype, not a production system. Predictions are advisory and should not be used to punish students or make autonomous decisions. Use synthetic data; do not publish real student records. The application has no authentication and should run locally only.

## Validation

Training, Python compilation, database initialization, CRUD, batch prediction and all three prediction modes were checked locally. Full Flask/browser testing remains pending because Flask was unavailable in the test environment.
