# 🛡️ IoT Botnet Detection System

A machine learning system that detects botnet-compromised IoT devices from network traffic data, with a live-simulated Flask dashboard showing real-time threat classification.

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![Flask](https://img.shields.io/badge/backend-Flask-black)
![scikit--learn](https://img.shields.io/badge/ML-scikit--learn-orange)

---

## ✨ Overview

IoT devices are a common target for botnet malware due to weak security. This project trains a **Random Forest classifier** on network traffic features to distinguish normal device behavior from botnet-infected behavior, then serves live predictions through a simple web dashboard.

## 🧠 How It Works

1. **Training** (`train_model.py`) — loads the IoT traffic dataset, cleans missing values, encodes categorical features, splits into train/test sets, scales features, and trains a Random Forest classifier. The trained model, scaler, and feature columns are saved as `.pkl` files.
2. **Serving** (`app.py`) — a Flask app loads the trained model and simulates live traffic by sampling from the dataset, classifying each sample's threat level as **SAFE**, **SUSPICIOUS**, or **CRITICAL** based on prediction probability.
3. **Dashboard** (`templates/index.html`) — displays live threat classifications as they stream in.

## 📁 Project Structure

```
├── app.py                 # Flask dashboard server
├── train_model.py         # Model training pipeline
├── generate_iot_data.py   # Synthetic IoT traffic data generator
├── data/
│   └── iot_dataset.csv    # IoT network traffic dataset
├── botnet_model.pkl       # Trained Random Forest model
├── scaler.pkl             # Feature scaler
├── feature_columns.pkl    # Saved feature column order
├── templates/
│   └── index.html         # Dashboard UI
└── test.py                # Test script
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install flask pandas numpy scikit-learn joblib
```

### Train the model (optional — a pre-trained model is included)

```bash
python train_model.py
```

### Run the dashboard

```bash
python app.py
```

Then open **http://localhost:5000** in your browser.

## 🛠️ Tech Stack

- **scikit-learn** — Random Forest classifier
- **pandas / numpy** — data processing
- **Flask** — web dashboard backend
- **joblib** — model persistence

## 📄 License

No license — all rights reserved.
