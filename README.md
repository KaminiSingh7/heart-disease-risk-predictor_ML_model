# ❤️ Heart Disease Risk Prediction

A machine learning web app that predicts heart disease risk from 11 clinical measurements using a trained K-Nearest Neighbors (KNN) classifier.

## About

The app takes patient measurements, encodes categorical inputs, scales the resulting features, and returns a low-risk or high-risk prediction. The model was trained on the Kaggle Heart Failure Prediction dataset (918 records); the saved KNN model uses 5 neighbors and achieved 85.3% accuracy on the test split.

> **Disclaimer:** For educational purposes only. This project is not a medical device and must not be used for diagnosis or treatment decisions.

## Run locally

Requires Python 3.9 or newer.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

The app is configured to use port `8501` and the `/kamini-singh` URL path.

- Local: [http://localhost:8501/kamini-singh](http://localhost:8501/kamini-singh)
- Network: [http://10.10.110.21:8501/kamini-singh](http://10.10.110.21:8501/kamini-singh) (when this machine is running the app and reachable on the same network)

Stop the app with `Ctrl+C` in the terminal.

## Inputs

The app collects age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise-induced angina, Oldpeak, and ST slope.

## Project files

- `app.py` — Streamlit interface and prediction flow
- `knn_heart_model.pkl` — trained KNN classifier (`k=5`)
- `heart_scaler.pkl` — fitted feature scaler
- `heart_columns.pkl` — ordered model feature names
- `.streamlit/config.toml` — Streamlit server and URL path settings
- `requirements.txt` — Python dependencies

The model expects 15 encoded features: `Age`, `RestingBP`, `Cholesterol`, `FastingBS`, `MaxHR`, `Oldpeak`, `Sex_M`, `ChestPainType_ATA`, `ChestPainType_NAP`, `ChestPainType_TA`, `RestingECG_Normal`, `RestingECG_ST`, `ExerciseAngina_Y`, `ST_Slope_Flat`, and `ST_Slope_Up`.

## Data and author

- Training dataset: [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
- Dataset source used for this project: [Kaggle dataset](https://www.kaggle.com/datasets/kaminisingh7/heart-csv)
- Author: Kamini Singh
