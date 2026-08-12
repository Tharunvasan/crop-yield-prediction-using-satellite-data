# 🌾 Crop Yield Prediction Using Satellite Data

A machine learning system that predicts farm-level crop yield by combining satellite imagery (NDVI, CNN-based vegetation features), climate/soil data, and an interactive map-based dashboard.

## Overview

This project estimates crop yield per hectare — and total farm yield — for a user-selected plot of farmland. It combines:

- **Satellite-derived vegetation indices** (NDVI) from Sentinel Hub
- **CNN-based image features** extracted from satellite imagery using a pretrained MobileNetV2
- **Climate and soil data** (rainfall, temperature, soil pH, sunlight)
- **A Ridge Regression model** trained on historical crop yield data (2019–2023) collected via Google Earth Engine

Users draw their farm boundary directly on an interactive map in a Streamlit dashboard and receive a real-time yield prediction, crop health status, and visualizations.

## Features

- 🗺️ Interactive farm boundary selection on a satellite map (Folium + Draw plugin)
- 🛰️ Real-time NDVI retrieval from Sentinel Hub, with manual band-value fallback
- 🤖 CNN (MobileNetV2) feature extraction from downloaded satellite imagery
- 🌦️ Live weather data via the Open-Meteo API
- 📊 Ridge Regression yield prediction (yield per hectare → total farm yield)
- 🌾 Support for multiple crops: Rice, Wheat, Maize, Cotton (crop-specific yield multipliers)
- 📈 Correlation heatmaps, NDVI-vs-yield scatter plots, and yield distribution charts

## Project Structure

```
Crop-Yield-Prediction/
├── dashboard.py                              # Streamlit app (main entry point)
├── predict_crop_yield.py                     # Trains the Ridge Regression model
├── satellite_ndvi.py                         # Fetches NDVI from Sentinel Hub
├── satellite_image.py                        # Downloads satellite imagery from Sentinel Hub
├── cnn_feature_extractor.py                  # MobileNetV2-based feature extraction
├── update_dataset.py                         # Adds/refreshes the CNN_Feature column in the dataset
├── test_cnn.py                                # Quick test script for the CNN feature extractor
├── crop_yield_climate_soil_data_2019_2023.csv # Historical training dataset (GEE-derived)
├── 2024_params.csv                            # Climate/soil parameters for 2024 predictions
├── crop_yield_model.pkl                       # Trained Ridge Regression model
├── crop_yield_scaler.pkl                      # Fitted StandardScaler for model inputs
├── GEE_Chattisgarph.txt                       # Google Earth Engine script used for data collection
├── plots/                                     # Generated evaluation & analysis plots
├── requirements.txt                           # Python dependencies
└── README.md
```

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.x |
| Dashboard | Streamlit |
| Geospatial | Folium, streamlit-folium, Shapely, PyProj |
| Machine Learning | scikit-learn (Ridge Regression) |
| Deep Learning | TensorFlow / Keras (MobileNetV2) |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| APIs | Sentinel Hub (satellite imagery & NDVI), Open-Meteo (weather) |
| Data Collection | Google Earth Engine (MODIS, ERA5, CHIRPS) |

## Dataset

- **`crop_yield_climate_soil_data_2019_2023.csv`** — historical training data (2019–2023) with NDVI, FPAR, LAI, rainfall, temperature, soil pH, sunlight, and crop yield, sourced via Google Earth Engine (MODIS vegetation indices, CHIRPS rainfall, ERA5 climate).
- **`2024_params.csv`** — 2024 climate/soil parameters used for inference.

**Features used:** `NDVI`, `Rainfall`, `Temperature`, `Soil_PH`, `Sunlight`, `month`, `year`, `CNN_Feature`
**Target variable:** `Combined_Crop_Yield` (yield per hectare)

## How It Works

1. Launch the Streamlit dashboard.
2. Draw your farmland boundary on the interactive satellite map.
3. The app calculates farm area (hectares/acres) from the drawn polygon.
4. NDVI and a satellite image are retrieved for the selected area via Sentinel Hub.
5. The satellite image is passed through a pretrained CNN (MobileNetV2) to extract a vegetation feature score.
6. Live weather data is fetched for the farm's location (or entered manually).
7. All features are scaled and passed to the trained Ridge Regression model.
8. The app displays predicted yield per hectare, estimated total yield, yield category (Low/Medium/High), and supporting visualizations.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/crop-yield-prediction-using-satellite-data.git
cd crop-yield-prediction-using-satellite-data/Crop-Yield-Prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** the dashboard also requires `streamlit`, `streamlit-folium`, `folium`, `shapely`, `pyproj`, `requests`, `sentinelhub`, `tensorflow`, `joblib`, and `Pillow` in addition to the packages already listed in `requirements.txt`. Make sure your `requirements.txt` includes all of these before deploying.

### 3. Configure your Sentinel Hub credentials

The dashboard needs a Sentinel Hub `CLIENT_ID` and `CLIENT_SECRET` (free tier available at [sentinel-hub.com](https://www.sentinel-hub.com/)). **Do not hardcode these in the source file.** Instead, set them as environment variables:

```bash
export SENTINEL_CLIENT_ID="your-client-id"
export SENTINEL_CLIENT_SECRET="your-client-secret"
```

and read them in `dashboard.py` with:

```python
import os
CLIENT_ID = os.environ["SENTINEL_CLIENT_ID"]
CLIENT_SECRET = os.environ["SENTINEL_CLIENT_SECRET"]
```

> ⚠️ **Security note:** the current `dashboard.py` has Sentinel Hub credentials hardcoded directly in the file. Before pushing to GitHub, remove them, rotate/regenerate those credentials in your Sentinel Hub account, and load them from environment variables or a `.env` file (add `.env` to `.gitignore`) instead.

### 4. Train the model (optional — a pretrained model is already included)

```bash
python predict_crop_yield.py
```

This retrains the Ridge Regression model on the historical dataset and saves evaluation plots to `plots/`.

### 5. Run the dashboard

```bash
streamlit run dashboard.py
```

## Model Details

**CNN (feature extraction):** Pretrained MobileNetV2 (ImageNet weights, no top layer, global average pooling) reduces each satellite image to a single vegetation feature score.

**Regression model:** Ridge Regression (scikit-learn) trained on NDVI, climate, soil, and CNN-derived features, with `StandardScaler`-normalized inputs.

## Output

- Predicted yield per hectare
- Estimated total farm yield (based on drawn farm area)
- Yield category: 🟢 High / 🟡 Medium / 🔴 Low
- Correlation heatmap, NDVI-vs-yield scatter plot, and yield distribution histogram

## Data Sources

| Data | Source |
|---|---|
| Climate & soil data | Google Earth Engine (MODIS, ERA5, CHIRPS) |
| NDVI / vegetation indices | MODIS NDVI/FPAR/LAI dataset |
| Crop yield data | Government open data portals |
| Live weather | Open-Meteo API |
| Satellite imagery | Sentinel Hub |
Yield distribution histogram
