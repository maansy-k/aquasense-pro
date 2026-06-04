# 🌊 AquaSense Pro

A real-time river water quality monitoring system that predicts 
BOD (Biochemical Oxygen Demand) using a Random Forest ML model.

## Tech Stack
- **ML Model** — Random Forest (R²=0.71, RMSE=1.79 mg/L)
- **Backend** — Flask (Python)
- **Frontend** — HTML, CSS, JavaScript
- **Maps** — Leaflet.js
- **Charts** — Chart.js

## Features
- Real-time BOD prediction from 5 sensor inputs
- Interactive Leaflet map (Chitrapuzha River, Kakkanad)
- Consecutive day pollution alerts with popup
- Multi-user authentication (users.json)
- Prediction history with download as CSV
- CPCB water quality classification

## Setup
1. Clone the repository
```
git clone https://github.com/maansy-k/aquasense-pro.git
cd aquasense-pro
```

2. Install dependencies
```
pip install flask joblib numpy scikit-learn
```

3. Run the app
```
python app.py
```

4. Open in browser
```
http://localhost:5000
```
