🌦️ Weather Prediction System using Machine Learning
📌 Overview
The Weather Prediction System is a Python-based machine learning project that predicts whether it will rain or not based on weather conditions such as temperature, humidity, wind speed, and atmospheric pressure.
This project demonstrates how data analysis and classification algorithms can be applied to real-world weather forecasting problems.
🚀 Features
📥 Load weather dataset (CSV format)
🧹 Data cleaning and preprocessing
📈 Analyze weather patterns
📊 Data visualization (graphs & charts)
🤖 Rain prediction using Machine Learning
📉 Model evaluation (accuracy & confusion matrix)
🌦️ Real-time sample prediction
🧠 Tech Stack
Programming Language: Python 🐍
Libraries:
Pandas
Matplotlib
Seaborn
Scikit-learn
📂 Dataset Details
The dataset contains the following columns:
Column Name
Description
date
Date of observation
temperature
Temperature (°C)
humidity
Humidity (%)
wind_speed
Wind speed
pressure
Atmospheric pressure
rainfall
Target variable (0 = No Rain, 1 = Rain)
⚙️ Project Workflow
1. Data Loading
Import dataset using Pandas
2. Data Cleaning
Handle missing values
Format data properly
3. Feature Engineering
Extract day and month from date
Remove unnecessary columns
4. Data Analysis
Generate statistical insights
Identify weather patterns
5. Visualization
Temperature vs Humidity graph
Rainfall distribution chart
6. Machine Learning
Model: Logistic Regression
Train-test split
Predict rainfall (Rain / No Rain)
7. Model Evaluation
Accuracy score
Confusion matrix
8. Prediction
Predict rainfall for new weather conditions
▶️ How to Run
Step 1: Install Dependencies
Bash
pip install pandas matplotlib seaborn scikit-learn
Step 2: Run the Script
Bash
python weather_prediction.py
📊 Output
Model accuracy
Rainfall prediction
Data visualizations
Weather insights
