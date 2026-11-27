# 🎓 EduPredict AI

## AI-Powered Student Performance Prediction & Early Warning System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Academic_Project-2563EB?style=for-the-badge)

---

## 📌 Project Overview

EduPredict AI is an intelligent machine learning web application designed to predict student academic performance, identify students who may be at academic risk, and provide early warning recommendations.

The system analyzes academic grades, attendance, study habits, previous failures, and other relevant factors to estimate the probability of academic failure.

It combines supervised and unsupervised machine learning techniques with an interactive web interface to help educators identify struggling students and provide timely academic support.

This project was developed as part of the Complex Computing Activity (CCA) for the Machine Learning course at Dawood University of Engineering & Technology, Karachi.

---

## 🏛️ Academic Information

| Information | Details |
|---|---|
| University | Dawood University of Engineering & Technology, Karachi |
| Department | Artificial Intelligence |
| Program | BS Artificial Intelligence |
| Batch | 2024-F |
| Course | Machine Learning |
| Course Code | AI-3202 |
| Lab | Lab 14 — Complex Computing Activity |
| Instructor | Engr. Hamza Farooqui |

---

## 👥 Development Team

| S.No. | Student Name | Roll Number |
|:---:|---|---|
| 01 | Muhammad Ibrahim | 24F-AI-201 |
| 02 | Noman Ali | 24F-AI-202 |
| 03 | Ali Muhammad | 24F-AI-203 |
| 04 | Muhammad Gulab | 24F-AI-204 |

---

## 🎯 Problem Statement

Traditional academic monitoring systems often identify struggling students after their final examination results have been announced.

At that stage, it may be too late to provide effective academic support.

EduPredict AI addresses this problem by using machine learning to estimate academic risk before final examination results are available.

The system helps educators understand student performance patterns and identify students who may require additional guidance, tutoring, or attendance monitoring.

---

## 🚀 Project Objectives

- Predict the probability of student academic failure.
- Identify students who may require early academic intervention.
- Compare multiple machine learning algorithms.
- Group students according to academic behavior.
- Provide personalized academic recommendations.
- Maintain student records through a centralized database.
- Visualize academic performance using interactive charts.
- Generate downloadable academic reports.
- Demonstrate the practical application of machine learning concepts.

---

## ✨ Key Features

### 1. Interactive Dashboard

- Total registered students.
- Number of at-risk students.
- Number of students on track.
- Pending academic interventions.
- Average academic grades.
- Attendance statistics.
- Student risk distribution charts.
- Academic performance visualization.
- Student behavioral cluster distribution.

### 2. Student Management System

- Add new student records.
- View registered students.
- Update student information.
- Delete student records.
- Search students by name or ID.
- Filter students according to academic risk.
- Sort student records.
- Export student data into CSV files.
- Perform batch predictions.

### 3. AI-Powered Prediction

The prediction module analyzes student information using trained machine learning models.

Available prediction methods:

- Logistic Regression
- Random Forest
- Consensus Ensemble (Average Probability)

The system provides:

- Academic risk probability.
- Predicted risk status.
- Risk severity level.
- Comparison of model probabilities.
- Behavioral cluster assignment.
- Personalized recommendations.

### 4. Early Warning System

The early warning module identifies students who may require academic assistance.

It supports:

- Academic risk alerts.
- High-priority student identification.
- Personalized intervention recommendations.
- Counselor assignment.
- Intervention progress tracking.
- Pending, In Progress, and Completed intervention statuses.

### 5. Reports and Analytics

- Student performance summaries.
- Risk distribution charts.
- Academic grade comparison.
- Behavioral group visualization.
- Class average statistics.
- Downloadable student reports.
- Export of at-risk student records.
- Prediction history export.

---

## 🧠 Machine Learning Algorithms

### Logistic Regression — Lab 03

Logistic Regression is a supervised machine learning algorithm used for binary classification.

It estimates the probability that a student belongs to the at-risk category.

**Purpose:** Academic risk classification and probability estimation.

### Random Forest — Lab 05

Random Forest is an ensemble learning algorithm that combines multiple decision trees to produce classification results.

**Purpose:** Predict student academic risk and analyze the importance of academic features.

### K-Means Clustering — Lab 10

K-Means is an unsupervised machine learning algorithm that groups students according to similarities in their academic behavior.

The system identifies three behavioral groups:

| Student Group | Description |
|---|---|
| High Achiever & Dedicated | Students with stronger academic performance |
| Moderate Performer / Watchlist | Students who may benefit from additional monitoring |
| Academic Risk / High Needs | Students who may require more academic assistance |

### Consensus Ensemble

The ensemble prediction method combines the probabilities generated by Logistic Regression and Random Forest.

```text
Ensemble Probability =
(Random Forest Probability + Logistic Regression Probability) / 2
```

This provides a combined academic risk estimate.

---

## 🔬 Machine Learning Laboratory Integration

| Lab | Concept | Project Implementation |
|---|---|---|
| Lab 01 | Data Preprocessing | Data cleaning, categorical encoding and feature scaling |
| Lab 03 | Logistic Regression | Binary academic risk classification |
| Lab 05 | Random Forest | Ensemble classification and feature importance |
| Lab 10 | K-Means Clustering | Student behavioral segmentation |
| Lab 14 | Complex Computing Activity | Integration into a complete ML web application |

---

## 📊 Dataset Information

The project uses the Student Performance Dataset available through the UCI Machine Learning Repository.

| Attribute | Details |
|---|---|
| Dataset | Student Performance Dataset — Mathematics |
| Source | UCI Machine Learning Repository |
| Total Records | 395 |
| Training Records | 316 |
| Testing Records | 79 |
| Training Split | 80% |
| Testing Split | 20% |
| Selected Classification Features | 17 |
| Clustering Features | 5 |
| Target Variable | Academic Risk derived from G3 |

### Dataset Source

[UCI Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)

### Important Input Features

- Age
- Gender
- Study time
- Previous academic failures
- School absences
- First-period grade (G1)
- Second-period grade (G2)
- Educational support
- Family support
- Internet availability
- Parental education
- Free time
- Social activities
- Health status

### Target Classification

```text
G3 < 10  → At Risk
G3 >= 10 → Not At Risk
```

The final examination grade (G3) is excluded from the classification input features because it is used to define the prediction target.

The dataset represents Portuguese secondary-school students and is not a dataset collected from DUET students.

---

## 📈 Machine Learning Model Performance

The following evaluation results are recorded in the project's saved model metadata, using a held-out test set of 79 student records.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|:---:|:---:|
| Accuracy | 92.41% | 91.14% |
| Precision | 88.46% | 85.19% |
| Recall | 88.46% | 88.46% |
| F1-Score | 88.46% | 86.79% |
| ROC-AUC | 97.82% | 96.37% |

### Confusion Matrix — Logistic Regression

| Actual / Predicted | Not At Risk | At Risk |
|---|:---:|:---:|
| Not At Risk | 50 | 3 |
| At Risk | 3 | 23 |

### Confusion Matrix — Random Forest

| Actual / Predicted | Not At Risk | At Risk |
|---|:---:|:---:|
| Not At Risk | 49 | 4 |
| At Risk | 3 | 23 |

### K-Means Clustering Results

| Cluster | Students | Percentage |
|---|:---:|:---:|
| Moderate Performer / Watchlist | 199 | 50.4% |
| High Achiever & Dedicated | 154 | 39.0% |
| Academic Risk / High Needs | 42 | 10.6% |
| Total | 395 | 100% |

These results describe performance on the selected dataset and do not guarantee equivalent accuracy on new university student populations.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Student Performance Dataset] --> B[Data Preprocessing]
    B --> C[Feature Encoding and Scaling]
    C --> D[Logistic Regression]
    C --> E[Random Forest]
    C --> F[K-Means Clustering]

    D --> G[Academic Risk Prediction]
    E --> G
    F --> H[Student Behavioral Groups]

    G --> I[Flask Application]
    H --> I

    I <--> J[(SQLite Database)]
    I --> K[Interactive Dashboard]
    I --> L[Student Management]
    I --> M[Early Warning System]
    I --> N[Reports and Analytics]
```

---

## ⚙️ System Workflow

1. Load the student performance dataset.
2. Preprocess student information.
3. Encode categorical variables.
4. Scale numerical features.
5. Train classification and clustering models.
6. Evaluate machine learning performance.
7. Save trained models using Joblib.
8. Collect student information through the web application.
9. Predict academic risk probability.
10. Assign the student to a behavioral cluster.
11. Generate academic recommendations.
12. Store results in the SQLite database.
13. Display results through the dashboard and reports.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5 |
| Backend | Flask |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| Database | SQLite |
| Data Visualization | Chart.js |
| Icons | Font Awesome |
| Version Control | Git and GitHub |

---

## 📂 Project Folder Structure

```text
cca-group-project/
│
├── Dataset/
│   └── student_data.csv
│
├── Models/
│   ├── cluster_scaler.pkl
│   ├── kmeans.pkl
│   ├── logistic_regression.pkl
│   ├── model_metadata.json
│   ├── random_forest.pkl
│   └── scaler.pkl
│
├── Static/
│   ├── css/
│   │   └── style.css
│   │
│   └── js/
│       ├── charts.js
│       ├── main.js
│       └── reports_charts.js
│
├── Templates/
│   ├── about.html
│   ├── base.html
│   ├── dashboard.html
│   ├── early_warning.html
│   ├── index.html
│   ├── prediction.html
│   ├── reports.html
│   ├── student_form.html
│   └── students.html
│
├── app.py
├── database.py
├── train_model.py
├── requirements.txt
├── student_performance.db
├── Project Report.pdf
├── Project Demo Video.mp4
└── README.md
```

---

## 💻 Installation and Setup

### Step 1 — Clone the Repository

```bash
git clone https://github.com/alimuhammadbrohi2006/cca-group-project.git
```

### Step 2 — Open the Project Directory

```bash
cd cca-group-project
```

Alternatively, download the repository as a ZIP file, extract it, and open the folder in Visual Studio Code.

### Step 3 — Check Folder Compatibility

The current repository contains capitalized folder names.

For compatibility with Flask and the Python source code, particularly on Linux and macOS with case-sensitive file systems, rename these folders:

| Current Name | Required Name |
|---|---|
| Dataset | dataset |
| Models | models |
| Static | static |
| Templates | templates |

This correction must be applied before running the project on a case-sensitive operating system.

### Step 4 — Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 5 — Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

For Windows Command Prompt:

```cmd
.venv\Scripts\activate
```

For Linux and macOS:

```bash
source .venv/bin/activate
```

### Step 6 — Install Required Libraries

```bash
python -m pip install -r requirements.txt
```

The saved models were serialized using scikit-learn 1.9.1. Use a compatible Python environment and the matching scikit-learn version when loading these model files.

### Step 7 — Optional Model Training

Pre-trained machine learning models are already included in the repository.

Before retraining, add the following missing variable in `train_model.py`, immediately after the `BASE_DIR` definition:

```python
DATASET_PATH = os.path.join(BASE_DIR, 'dataset', 'student_data.csv')
```

After correcting the folder names and dataset path, run:

```bash
python train_model.py
```

This will train the models, calculate evaluation metrics, and generate model files and metadata.

### Step 8 — Run the Flask Application

For local demonstration:

```bash
python -m flask --app app run --host 127.0.0.1 --port 5000
```

### Step 9 — Open the Application

Open a web browser and visit:

```text
http://127.0.0.1:5000
```

Internet access is required to load the frontend libraries hosted on external CDNs.

---

## 🌐 Application Pages

| Page | Route | Description |
|---|---|---|
| Home | `/` | Project introduction and overview |
| Dashboard | `/dashboard` | Academic analytics and visualizations |
| Students | `/students` | Student record management |
| Add Student | `/students/add` | Register new students |
| AI Prediction | `/prediction` | Predict student academic risk |
| Early Warning | `/early-warning` | Risk alerts and interventions |
| Reports | `/reports` | Academic reports and statistics |
| About | `/about` | Project information and lab integration |

---

## 🗄️ Database Architecture

The application uses SQLite to manage student information, prediction history, and academic intervention records.

### Students Table

Stores:

- Student identification
- Academic grades
- Attendance information
- Demographic information
- Predicted risk status
- Behavioral cluster
- Recommendations

### Predictions Table

Stores:

- Student identification
- Prediction history
- Selected machine learning model
- Risk probability
- Prediction result
- Recommendations
- Prediction timestamp

### Interventions Table

Stores:

- Student risk level
- Intervention type
- Recommended action plan
- Counselor assignment
- Intervention status
- Progress notes

---

## 🎥 Project Demonstration

Watch or download the project demonstration video to explore the system interface and application features.

[View Project Demo Video](./Project%20Demo%20Video.mp4)

---

## 📄 Project Documentation

The academic project report provides additional information about the problem statement, methodology, machine learning algorithms, system design, and project results.

[Download Project Report (PDF)](./Project%20Report.pdf)

---

## 🔮 Future Enhancements

- Secure user authentication.
- Role-based access for administrators and teachers.
- Integration with university management systems.
- Automated email notifications.
- Advanced machine learning algorithms.
- Student performance forecasting.
- Explainable Artificial Intelligence (XAI).
- Cloud deployment.
- Mobile application development.
- Larger and institution-specific datasets.

---

## ⚖️ Ethical AI and Responsible Use

This project is designed for academic and educational purposes.

Machine learning predictions should be used as supportive recommendations rather than final decisions about students.

Educators should consider individual circumstances, human judgment, fairness, and student privacy when interpreting predictions.

Only fictional or properly authorized student data should be included in public repositories.

The current application is an academic prototype. It does not include production-grade authentication and should be run locally for demonstration. Full deployment and browser testing should be completed before production use.

---

## 🙏 Acknowledgements

We would like to express our appreciation to:

- Dawood University of Engineering & Technology, Karachi.
- Department of Artificial Intelligence.
- Our Machine Learning course instructor.
- UCI Machine Learning Repository.
- The open-source Python and Scikit-learn communities.

Their resources and guidance contributed to the development of this academic project.

---

## 🔗 GitHub Repository

[AI-Powered Student Performance Prediction & Early Warning System](https://github.com/alimuhammadbrohi2006/cca-group-project)

---

<div align="center">

### ⭐ Support This Project

If you find this project useful, consider giving the repository a star.

**Developed by BS Artificial Intelligence Students — Batch 2024-F**

**Dawood University of Engineering & Technology, Karachi**

*Transforming academic data into meaningful student support.*

</div>
