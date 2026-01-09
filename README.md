**Heart Rate Anomaly Detection System**



**Project Overview**

This project is a time-series forecasting and anomaly detection system designed to monitor heart rate data and identify unusual or potentially unsafe patterns. The model learns a user’s normal heart rate behavior and detects moments where the actual heart rate significantly deviates from the model’s expected confidence range.

The entire analysis, forecasting, and anomaly detection logic is implemented in a Jupyter Notebook.

**File Structure**

Vital_organs_monitor.ipynb – Contains the full data processing pipeline, resampling logic, time-series forecasting (Prophet), and anomaly detection.

requirements.txt – List of all required dependencies.

README.md – Project documentation.

heartrate_seconds_merged.csv – Not included; must be added by the user.

**Tech Stack**

Python (Core Logic)

Prophet (Time-Series Forecasting)

Pandas & NumPy (Data Manipulation)

Matplotlib & Seaborn (Visualization)

**Data Setup**

The dataset is not included in the repository for size and privacy reasons.
To run the project:

Download a heart rate dataset (for example, from Kaggle).

Rename it to:

heartrate_seconds_merged.csv


Place it in the project’s root directory.

**How to Run Locally**
1. Setup

Install the required dependencies:

pip install -r requirements.txt

2. Model Notebook

All forecasting and anomaly detection steps are in the notebook:

Open Vital_organs_monitor.ipynb in Jupyter Notebook or VS Code.

Run all cells to perform data cleaning, resampling, forecasting, and anomaly detection.

3. Workflow Details

The notebook performs the following:

Identifies the user with the most available data.

Resamples sensor readings into consistent 1-minute intervals.

Uses Prophet to forecast heart rate for the next 60 minutes.

Detects anomalies where heart rate is:

Higher than 120 BPM,

Lower than 50 BPM, or

Outside Prophet’s predicted confidence interval.

**Future Improvements**

Real-time monitoring using smartwatch APIs.

Deployment as an interactive web app (Streamlit or FastAPI).


Automated alert notifications for detected anomalies.
