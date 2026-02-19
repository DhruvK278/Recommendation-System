# 🛒 Scalable E-Commerce Recommendation System (MLOps)

## 📌 Overview
This project implements an end-to-end scalable recommendation system using collaborative filtering and matrix factorization, integrated with a complete MLOps pipeline.

The system automates:
- Data ingestion
- Model training
- Experiment tracking
- CI/CD pipeline
- Containerization
- Cloud deployment

---

## 🧠 Problem Statement
E-commerce platforms generate large volumes of user interaction data. This project builds a personalized recommendation engine with automated retraining and deployment pipelines.

---

## 🏗 Architecture
Data → Preprocessing → Model Training → MLflow Tracking → Docker → FastAPI → Streamlit → AWS Deployment

---

## ⚙ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn / Surprise
- MLflow
- FastAPI
- Docker
- GitHub Actions
- AWS EC2
- Streamlit

---

## 📊 Dataset
RetailRocket E-commerce Dataset  
https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset

---

## 🚀 How to Run

### 1. Install Dependencies
pip install -r requirements.txt

### 2. Train Model
python src/train.py

### 3. Run API
uvicorn app.main:app --reload

### 4. Run Streamlit
streamlit run app/streamlit_app.py
