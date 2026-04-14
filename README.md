# SLA-Breach-Predictor
Developed an end-to-end machine learning solution to predict delivery delays (SLA breaches) using real-world features such as traffic density, weather conditions, and distance. Integrated a Streamlit-based UI for interactive and real-time predictions.
# 🚀 SLA Breach Prediction (Food Delivery ML Model)

## 📖 Overview
This project predicts whether a food delivery will breach SLA (delay) using Machine Learning techniques.  
It includes an interactive **Streamlit web app** for real-time predictions based on delivery conditions.

---

## 🌐 Live Demo
👉 https://your-app-name.streamlit.app  

---

## 📊 Dataset
- Source: Kaggle Food Delivery Dataset
- Records: 45,000+
- Features: Traffic, Weather, Location, Vehicle, etc.

---

## ⚙️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn
- Streamlit (for UI)

---

## 🔍 Feature Engineering
- Created distance feature using latitude & longitude
- Removed data leakage features
- Encoded categorical variables

---

## 🤖 Model Used
- Random Forest (with class balancing)
- XGBoost (for better performance)

---

## 📈 Model Performance
- Accuracy: **94%**
- Recall (Breach): **85%**

---

## 📸 Results

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### Feature Importance
![Feature Importance](images/feature_importance.png)

---

## 🖥️ Streamlit App Features
- User-friendly interface for inputting delivery details
- Real-time prediction of SLA breach
- Supports features like traffic, weather, distance, and vehicle type

---

## 🚀 How to Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
