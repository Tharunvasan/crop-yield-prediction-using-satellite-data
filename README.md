🌾 Deep Learning Based Farm-Level Crop Yield Prediction Using Satellite Data
📌 Overview

This project presents an intelligent system for predicting crop yield at the farm level using satellite imagery, environmental parameters, and AI techniques. It integrates Deep Learning (CNN) and Machine Learning to analyze crop health and estimate productivity.

The system enables users to select farmland directly on an interactive map and generates yield predictions based on real-time and user-provided data.

🎯 Objective
Predict crop yield per hectare for a selected farm area
Estimate total yield based on farm size
Assist farmers and analysts in data-driven decision making
🚀 Features
🌍 Interactive farm selection using map interface
🛰️ Satellite image and NDVI analysis
🤖 CNN-based feature extraction from satellite imagery
📊 Machine learning regression for yield prediction
🌦️ Integration of environmental parameters
📈 Visualization of results using charts and graphs
🌾 Supports multiple crops:
Rice
Wheat
Maize
Cotton
🛠️ Tech Stack
Programming Language
Python
Frontend / Dashboard
Streamlit
Geospatial Libraries
Folium
Streamlit-Folium
Shapely
PyProj
Machine Learning
Scikit-learn
Deep Learning
Convolutional Neural Network (CNN)
Data Processing
Pandas
NumPy
Visualization
Matplotlib
Seaborn
APIs Used
Sentinel Hub API (Satellite imagery & NDVI)
Open-Meteo API (Temperature data)
📂 Dataset
crop_yield_climate_soil_data_2019_2023.csv
📊 Features Used
NDVI
Rainfall
Temperature
Soil pH
Sunlight
Month
Year
🎯 Target Variable
Combined_Crop_Yield (Yield per hectare)
⚙️ System Workflow
User opens the Streamlit dashboard
Selects farmland on an interactive map
System extracts coordinates
Farm area is calculated (in hectares)
Satellite imagery & NDVI retrieved
CNN extracts vegetation features
Environmental data collected
User inputs additional parameters
Features passed to regression model
Yield per hectare predicted
Total yield calculated
Results displayed with visualizations
🧠 Model Details
Deep Learning Model (CNN)
Input: Satellite Image
Convolution Layers
ReLU Activation
Max Pooling
Flatten Layer
Dense Layer (Feature Vector Output)
Machine Learning Model
Regression model (Scikit-learn)
Combines CNN features + environmental data
📈 Output
Predicted yield per hectare
Total farm yield
Yield category:
Low
Medium
High
📊 Visualizations
Correlation heatmap
NDVI vs Yield scatter plot
Yield distribution histogram
