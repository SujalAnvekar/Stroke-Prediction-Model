# 🧠 StrokeCare – AI-Powered Stroke Prediction System

An AI-powered web application that predicts the risk of stroke using patient health and demographic information. The system uses a **Random Forest Classification model**, integrated with a **FastAPI backend** and a **React frontend**, to provide stroke risk predictions.

## 🌐 Live Demo

- **Frontend:** Add your deployed Render frontend URL.
- **Backend API:** https://stroke-prediction-model-yceh.onrender.com
- **API Documentation:** https://stroke-prediction-model-yceh.onrender.com/docs

## 📌 Project Overview

StrokeCare is a machine learning-based web application designed to estimate stroke risk based on various health-related factors.

Users can enter their demographic and medical information through an interactive web interface. The application sends the input data to a FastAPI backend, where a trained Random Forest model processes the information and returns a prediction.

The system classifies the prediction into two categories:

- **High Risk of Stroke**
- **Low Risk of Stroke**

This project demonstrates the integration of machine learning, backend API development, and frontend development into a complete web application.

## ✨ Key Features

- AI-powered stroke risk prediction.
- Random Forest classification model.
- Interactive and responsive user interface.
- REST API integration using FastAPI.
- Real-time prediction results.
- Client-side and server-side input validation.
- Custom API error handling.
- High Risk and Low Risk result display.
- Frontend-backend communication using Fetch API.
- Cloud deployment using Render.

## 🛠️ Technologies Used

### Machine Learning & Data Analysis
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

### Backend
- FastAPI
- Pydantic
- Uvicorn
- Joblib

### Frontend
- React.js
- JavaScript
- Tailwind CSS
- Vite

### Tools & Deployment
- Git
- GitHub
- Render
- VS Code

## 📊 Dataset & Input Features

The model uses the following 10 input features:

| Feature | Description |
|---|---|
| Gender | Gender of the individual |
| Age | Age of the individual |
| Hypertension | Whether the individual has hypertension |
| Heart Disease | Whether the individual has heart disease |
| Ever Married | Marital status |
| Work Type | Type of occupation |
| Residence Type | Urban or Rural |
| Average Glucose Level | Average glucose level |
| BMI | Body Mass Index |
| Smoking Status | Smoking history |

## 🤖 Machine Learning Model

The project uses a **Random Forest Classifier** for stroke risk prediction.

### Model Development Workflow

1. Data loading and exploration.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Feature engineering.
5. Categorical feature encoding.
6. Train-test splitting using stratification.
7. Model training and evaluation.
8. Hyperparameter tuning.
9. Decision threshold optimization.
10. Model serialization using Joblib.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Random Forest Classifier |
| Training Split | 80% |
| Testing Split | 20% |
| Number of Estimators | 200 |
| Maximum Depth | 10 |
| Minimum Samples Leaf | 5 |
| Maximum Features | sqrt |
| Prediction Threshold | 0.30 |

### Model Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC
- PR-AUC

A classification threshold of **0.30** was selected to improve the detection of positive stroke cases.

The final trained model and prediction threshold are saved together using Joblib in:

`best_rf_model.pkl`

## ⚙️ Backend – FastAPI

The backend is developed using FastAPI and is responsible for receiving input data, validating requests, processing features, and generating predictions.

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Checks API availability |
| POST | `/predict` | Predicts stroke risk |

### Prediction API

**Endpoint:** `POST /predict`

**Sample Request:**

```json
{
  "gender": "Male",
  "age": 55,
  "hypertension": "Yes",
  "heart_disease": "No",
  "ever_married": "Yes",
  "work_type": "Private",
  "Residence_type": "Urban",
  "avg_glucose_level": 105.5,
  "bmi": 28.4,
  "smoking_status": "Formerly Smoked"
}
```

**Sample Response:**

```json
{
  "result": "Low Risk of Stroke"
}
```

### Input Validation

Pydantic is used to validate incoming API requests.

Validation rules include:

- Age must be between 0 and 90.
- Glucose level must be greater than 0 and at most 300.
- BMI must be greater than 0 and at most 100.
- Categorical fields must contain supported values.

Custom exception handling provides meaningful validation error messages.

## 💻 Frontend – React

The frontend is developed using React and Tailwind CSS.

### Frontend Features

- Responsive user interface.
- Personal and medical information sections.
- Input fields and dropdown menus.
- Client-side form validation.
- API integration using Fetch API.
- Loading state during prediction.
- High Risk and Low Risk result cards.
- Error handling for invalid inputs and API failures.
- Reset form functionality.

The frontend communicates with the FastAPI backend through REST API requests.

## 📁 Project Structure

```text
Stroke-Prediction-Model/
│
├── backend/
│   ├── main.py
│   ├── best_rf_model.pkl
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── .env
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── data/
│
├── notebook/
│
├── .gitignore
│
└── README.md
```

## 🚀 Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/SujalAnvekar/Stroke-Prediction-Model.git

cd Stroke-Prediction-Model
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

Backend URL:

`http://127.0.0.1:8000`

API Documentation:

`http://127.0.0.1:8000/docs`

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the frontend directory:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the frontend development server:

```bash
npm run dev
```

Frontend URL:

`http://localhost:5173`

## ☁️ Deployment – Render

The application is deployed using Render with separate frontend and backend services.

### Backend Deployment

Deployed as a Render Web Service.

| Setting | Value |
|---|---|
| Root Directory | `backend` |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn main:app --host 0.0.0.0 --port $PORT` |

### Frontend Deployment

Deployed as a Render Static Site.

| Setting | Value |
|---|---|
| Root Directory | `frontend` |
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |

Configure the following environment variable in Render:

| Key | Value |
|---|---|
| `VITE_API_URL` | Your deployed FastAPI backend URL |

CORS is configured in FastAPI to allow communication between the deployed frontend and backend.

## 🔮 Future Improvements

- Improve model performance through additional feature engineering.
- Explore other classification algorithms.
- Implement model explainability using SHAP.
- Add user authentication.
- Store prediction history.
- Develop an analytics dashboard.
- Generate downloadable prediction reports.

## 👨‍💻 Author

**Sujal Anvekar**

BCA Graduate | Python | Machine Learning | FastAPI | React

**GitHub:** https://github.com/SujalAnvekar

## ⚠️ Disclaimer

StrokeCare is an educational machine learning project. Predictions are based on patterns learned from the training dataset and are intended for informational purposes only.

The results are not medical diagnoses and should not replace professional medical advice, diagnosis, or treatment.
