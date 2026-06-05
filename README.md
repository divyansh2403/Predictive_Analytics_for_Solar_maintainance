https://predictive-analytics-for-solar.onrender.com/

# 🌞 Solar AI — Predictive Maintenance & Anomaly Detection for Solar Plants

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red?style=for-the-badge&logo=streamlit)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

### 🚀 AI-Powered Solar Plant Monitoring, Fault Detection & Predictive Maintenance System

</div>

---

# 📌 Overview

**Solar AI** is an intelligent predictive maintenance platform designed for solar power plants.  
The system continuously analyzes historical and real-time solar plant data to:

- Detect anomalies ⚠️
- Predict future risks 📈
- Estimate energy & revenue losses 💰
- Monitor plant health 🌿
- Generate maintenance insights 🛠️

The project combines:
- Machine Learning
- Time-Series Forecasting
- Anomaly Detection
- Interactive Data Visualization
- Business Impact Analysis

into one modern AI dashboard.

---

# ✨ Features

## 📊 Performance Monitoring
- Performance Ratio (PR) trend analysis
- Daily PR tracking
- Rolling average smoothing
- System health index

---

## ⚡ Energy & Revenue Loss Analysis
- Daily energy loss estimation
- Revenue loss calculation
- Top revenue loss days
- Business impact summary

---

## 🔮 Predictive Forecasting
- 14-Day anomaly forecasting
- Health index prediction
- Confidence interval bands
- Future maintenance risk estimation

---

## 🧠 AI-Powered Fault Detection
- Real-time anomaly probability
- Fault classification
- Maintenance recommendation system
- Critical alert detection

---

## 🛠️ Maintenance Management
- Alert history logs
- Maintenance priority filtering
- Fault-type filtering
- Exportable maintenance reports

---

## 📈 Model Analytics Dashboard
- AUC-ROC evaluation
- Precision-Recall metrics
- Feature importance analysis
- Model architecture overview

---

# 🧠 Machine Learning Models Used

The project uses an **Ensemble Learning Architecture** combining multiple models:

| Model | Purpose |
|---|---|
| Random Forest | Robust anomaly classification |
| Gradient Boosting Machine (GBM) | High-accuracy pattern learning |
| Extra Trees Classifier | Improved generalization |
| Isotonic Calibration | Probability calibration |

---

# 🔬 ML Pipeline

```text
Raw Solar Data
       ↓
Data Cleaning & Preprocessing
       ↓
Feature Engineering
       ↓
Time-Series Feature Creation
       ↓
Ensemble ML Models
       ↓
Probability Calibration
       ↓
Anomaly Detection
       ↓
Forecasting & Risk Analysis
       ↓
Interactive Dashboard
```

---

# 📂 Project Structure

```bash
Solar-AI/
│
├── app.py                     # Main Streamlit dashboard
├── config.py                  # Central configuration
├── requirements.txt
├── README.md
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── reports/
│
├── models/
│   ├── trained_models/
│   ├── calibration/
│   └── forecasting/
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── Feature_Engineering.ipynb
│   └── Model_Training.ipynb
│
├── src/
│   ├── preprocessing/
│   ├── feature_engineering/
│   ├── training/
│   ├── forecasting/
│   ├── anomaly_detection/
│   └── visualization/
│
└── assets/
    └── screenshots/
```

---

# 📊 Dashboard Modules

## 🏠 Main Dashboard
- Overall system health
- Critical day analysis
- Revenue impact
- Real-time plant overview

---

## 📉 Performance Analysis
- PR trend visualization
- Anomaly probability tracking
- Rolling averages
- Long-term degradation analysis

---

## ⚡ Energy & Loss
- Daily energy loss graph
- Revenue loss estimation
- Worst-performing days
- Financial impact metrics

---

## 🔮 Forecast Module
- Future anomaly prediction
- Risk probability forecast
- Confidence intervals
- Predictive health scoring

---

## 🧩 Fault Analysis
- Fault type distribution
- Priority classification
- Maintenance alerts
- Critical anomaly tables

---

## 🛠️ Maintenance Log
- Historical maintenance records
- Alert frequency analysis
- Exportable logs
- Dynamic filtering system

---

## 📈 Model Report
- Feature importance charts
- Training split overview
- Ensemble architecture explanation
- Evaluation metrics

---

# 📌 Dataset Information

The dataset includes:

- Solar irradiance
- Daily energy generation
- Temperature data
- Performance ratio
- Power output
- Maintenance indicators
- Weather impact data
- Revenue loss estimation
- Anomaly labels

---

# 📈 Feature Engineering

Engineered features include:

- Rolling PR averages
- PR Z-score
- Daily energy trends
- Seasonal indicators
- Lag features
- Moving averages
- Environmental ratios

---

# 🧪 Evaluation Metrics

| Metric | Score |
|---|---|
| AUC-ROC | 0.9993 |
| AUPRC | 0.9980 |
| Cross-Validation AUC | ~0.9965 |

---

# 🖥️ Tech Stack

## Frontend
- Streamlit
- Plotly
- HTML/CSS Styling

## Backend
- Python
- Pandas
- NumPy

## Machine Learning
- Scikit-learn
- Ensemble Learning
- Time-Series Forecasting

## Visualization
- Plotly
- Matplotlib

---

# 🚀 Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/solar-ai.git
cd solar-ai
```

---

## 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

### Windows
```bash
venv\Scripts\activate
```

### Linux/Mac
```bash
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Run Application

```bash
streamlit run app.py
```

---

# 🌐 Deployment

The project can be deployed on:

- Render
- Streamlit Cloud
- Railway
- Heroku
- AWS EC2

---

# 📸 Screenshots

## Dashboard Overview
- System health monitoring
- Revenue analytics
- Forecasting graphs
- Maintenance logs

*(Add screenshots here)*

---

# 🎯 Real-World Applications

- Utility-scale solar farms
- Smart energy monitoring
- Industrial predictive maintenance
- Renewable energy optimization
- Fault prevention systems

---

# 🔥 Key Highlights

✅ Ensemble Machine Learning  
✅ Predictive Maintenance  
✅ Financial Loss Estimation  
✅ Interactive Dashboard  
✅ Time-Series Forecasting  
✅ Feature Importance Analysis  
✅ Real-Time Monitoring  
✅ Exportable Reports  

---

# 👨‍💻 Contributors

- Divyansh Aggarwal
- Team Members

---

# 📜 License

This project is licensed under the MIT License.

---

# ⭐ Support

If you like this project:

⭐ Star the repository  
🍴 Fork the project  
📢 Share it with others  

---

# 💡 Future Improvements

- Real-time IoT integration
- Deep Learning forecasting
- Automated alert notifications
- Cloud-based monitoring
- Multi-plant scalability
- Mobile dashboard support

---

<div align="center">

## 🌞 Solar AI — Making Solar Plants Smarter with AI

</div>
