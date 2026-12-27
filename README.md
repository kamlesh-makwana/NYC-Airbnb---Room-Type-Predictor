# 🏠 NYC Airbnb Room Type Predictor

A Machine Learning web application that predicts Airbnb room types based on user-provided property details. The application uses a trained Scikit-learn pipeline with a FastAPI backend and an interactive frontend.

## 🚀 Live Demo

**Frontend (Static Site):**  
[Open Live Website](https://nyc-airbnb-room-type-predictor-2-zwpk.onrender.com)

**Backend (FastAPI Web Service):**  
https://nyc-airbnb-room-type-predictor-1-rvaf.onrender.com

**API Documentation (Swagger UI):**  
[Explore API Docs](https://nyc-airbnb-room-type-predictor-1-rvaf.onrender.com/docs)

## ✨ Features

- Predicts Airbnb room types using Machine Learning.
- Provides prediction probabilities.
- Interactive and user-friendly web interface.
- FastAPI-based REST API.
- Swagger UI for API testing.
- Integrated frontend and backend.
- Deployed online using Render.

## 🛠️ Technologies Used

## 📊 Dataset

The dataset used in this project is **New York City Airbnb Open Data (2019)**, obtained from Kaggle.

- **Dataset Source:** [Kaggle – New York City Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)
- **Dataset File:** `AB_NYC_2019.csv`
- **Format:** CSV

The dataset was used for data preprocessing, exploratory data analysis (EDA), feature engineering, and room type classification.

### Programming Language
- Python
- HTML
- CSS
- JavaScript

### Machine Learning & Data Analysis
- Scikit-learn
- Pandas
- NumPy
- Joblib

### Backend
- FastAPI
- Pydantic
- Uvicorn

### Deployment
- Render
- GitHub

## 🧠 Machine Learning Model

- Model: Scikit-learn Pipeline
- Task: Multi-class Classification
- Output: Predicted Airbnb room type
- Probability: Prediction probability for each class

## 📁 Project Structure

```text
NYC-Airbnb---Room-Type-Predictor/
│
├── main.py
├── requirements.txt
├── runtime.txt
├── .python-version
├── Model_Pipeline_compressed.pkl
├── index.html
├── style.css
├── script.js
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/kamlesh-makwana/NYC-Airbnb---Room-Type-Predictor.git
```

**2. Navigate to the project directory**

```bash
cd NYC-Airbnb---Room-Type-Predictor
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment (Windows)**

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Run the FastAPI server**

```bash
uvicorn main:app --reload
```

**7. Open API documentation**

```text
http://127.0.0.1:8000/docs
```

## 📡 API Endpoint

The FastAPI backend provides prediction functionality through its prediction endpoint.

Refer to the [Swagger API Documentation](https://nyc-airbnb-room-type-predictor-1-rvaf.onrender.com/docs) for the exact endpoint, request schema, and response format.

## 🌐 Deployment

The application is deployed on Render:

- Frontend: Render Static Site
- Backend: Render Web Service
- Source Code: GitHub

## 👨‍💻 Author

**Kamlesh Makwana**

GitHub: [kamlesh-makwana](https://github.com/kamlesh-makwana)

---

⭐ If you find this project useful, consider giving it a star!