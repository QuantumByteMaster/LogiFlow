# 🚀 LogiFlow: Intelligent Logistics Latency Engine

**LogiFlow** is a machine learning-based inference engine designed to optimize last-mile delivery logistics. It predicts delivery latency with high precision by analyzing key variables such as geospatial distance, delivery partner metrics, and traffic density patterns.

The system utilizes an optimized **XGBoost Regressor** to minimize prediction error, helping dispatchers estimate delivery windows more accurately than standard heuristic methods.

---

## 📊 Performance Metrics

The model was trained and validated on a dataset of 45k+ logistics records.

| Metric       | Score    | Description                                                                |
| :----------- | :------- | :------------------------------------------------------------------------- |
| **R² Score** | **0.82** | Explains 82% of the variance in delivery times.                            |
| **Model**    | XGBoost  | Selected for superior performance over Decision Trees & Linear Regression. |
| **Latency**  | <50ms    | Inference time per request.                                                |

---

## 🛠️ Tech Stack

- **Core Engine:** Python 3.x
- **Modeling:** Scikit-Learn, XGBoost (Gradient Boosting)
- **Data Processing:** Pandas, NumPy
- **Serialization:** Pickle

---

## 📂 Project Structure

```text
LogiFlow/
├── src/
│   ├── dashboard.py       # User Interface logic
│   ├── inference_api.py   # Main entry point for predictions
│   └── predictor.py       # Core inference class
├── models/
│   └── xgboost_v1.pickle     # Serialized trained model
├── notebooks/
│   └── experiments.ipynb  # EDA and Model Training logs
├── data/
│   └── train.csv          # Training dataset
├── requirements.txt
└── README.md
```
