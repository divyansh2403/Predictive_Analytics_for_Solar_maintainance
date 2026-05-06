☀️ Solar AI — Predictive Maintenance System for Solar Power Plants

An AI-powered predictive maintenance platform that monitors solar panel performance, detects anomalies, forecasts failures, classifies faults, and estimates financial impact using Machine Learning and Time-Series Analytics.

🚀 Project Overview

Solar AI is an intelligent decision-support system designed for modern solar power plants.

Traditional maintenance approaches are:

Reactive (after failure occurs)
Scheduled (even when unnecessary)

Both approaches lead to:

⚡ Energy loss
💰 Revenue loss
🛠️ Unnecessary maintenance
📉 Reduced operational efficiency

This project solves these problems using:

Machine Learning
Predictive Analytics
Time-Series Forecasting
Fault Classification
Business Impact Analysis
🎯 Key Features
🤖 AI-Based Predictive Maintenance
Detects anomalies in solar panel performance
Predicts potential failures before breakdown
📊 Interactive Dashboard

Built using Streamlit + Plotly:

KPI Cards
Health Monitoring
Anomaly Trends
Forecast Visualizations
Fault Analysis
Maintenance Logs
🧠 Intelligent Decision Engine

Automatically determines:

Maintenance Required
Inspection Advised
Healthy State

Based on configurable probability thresholds.

🔍 Fault Classification

Identifies root causes such as:

WEATHER
DUST / SOILING
TEMPERATURE LOSS
NORMAL
⚡ Energy & Revenue Loss Estimation

Calculates:

Expected Energy Production
Energy Loss (kWh)
Revenue Loss (INR)
🔮 Forecasting Engine

Uses Holt’s Exponential Smoothing for:

Future anomaly prediction
Health degradation forecasting
Risk trend analysis
🗄️ Database Integration

SQLite-based persistence layer:

Stores historical data
Prevents duplicate inserts
Optimized indexed queries
🪵 Professional Logging System
Console logging
Rotating file logging
Structured log management
🧠 Machine Learning Architecture
Ensemble Learning Model

The system combines:

Random Forest
Gradient Boosting
Extra Trees

Using:

VotingClassifier
Probability Calibration (Isotonic Regression)
Advanced Feature Engineering

Features include:

Performance Ratio (PR)
Rolling averages
Lag features
Z-score anomaly metrics
Trend indicators
Seasonal encoding (sin/cos)
Time-Series Safe Training

Implements:

TimeSeriesSplit Cross Validation
Chronological train/validation/test split
Leakage prevention
📈 Dashboard Modules
📌 Performance Monitoring
Performance Ratio Trends
Anomaly Probability Visualization
⚡ Energy & Loss Analysis
Daily Energy Loss
Revenue Loss Tracking
Business Impact Metrics
🔮 Predictive Forecasting
14-Day Risk Forecast
Confidence Intervals
Health Forecasting
🧠 Fault Analytics
Fault Distribution
Maintenance Priority Breakdown
Critical Alert Tracking
📋 Maintenance Logs
Filterable maintenance history
Exportable CSV reports
🎯 Model Performance Report

Displays:

AUC-ROC Score
Average Precision
Feature Importance
Training Architecture
🛠️ Tech Stack
Frontend
Streamlit
Plotly
Backend
Python
SQLite
Machine Learning
Scikit-learn
NumPy
Pandas
Statsmodels
Infrastructure
Render Deployment
GitHub Version Control
📂 Project Structure
solar-ai/
│
├── app.py
├── pipeline.py
├── decision.py
├── db.py
├── config.py
├── logger.py
├── train_model.py
├── model.pkl
├── requirements.txt
├── runtime.txt
├── solar_predictive_maintenance_dataset.csv
│
├── solar.db
├── solar_ai.log
│
└── README.md
⚙️ Installation
1️⃣ Clone Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2️⃣ Install Dependencies
pip install -r requirements.txt
3️⃣ Run Application
streamlit run app.py
🌐 Deployment

The project is deployed using Render.

Start Command
streamlit run app.py --server.port=$PORT --server.address=0.0.0.0
📊 Model Performance
Metric	Score
AUC-ROC	~0.996
Average Precision	High
Validation Strategy	TimeSeriesSplit
Calibration	Isotonic Regression
🔬 Business Impact

This system helps:

Reduce downtime
Prevent unexpected failures
Optimize maintenance scheduling
Improve energy efficiency
Minimize revenue loss
🌍 Real-World Applications
Solar Power Plants
Renewable Energy Monitoring
Smart Grid Systems
Industrial Predictive Maintenance
🚀 Future Improvements
Real-time IoT sensor integration
Live NASA POWER API updates
PostgreSQL migration
Authentication system
Auto model retraining
Cloud-scale deployment
👨‍💻 Author

Divyansh Aggarwal

📜 License

This project is intended for educational and research purposes.
