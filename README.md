# 🎓 Student Mark Prediction Using Machine Learning

## 📌 Project Overview

Student Mark Prediction is a Machine Learning-based application designed to estimate students' final academic performance using demographic, family, social, lifestyle, and academic-related information.

The project applies supervised Machine Learning regression techniques to analyze student-related data and predict the final examination grade (G3).

The primary objective is to explore how different factors influence students' academic performance and develop a predictive system that can estimate final marks based on the provided student information.

The trained Machine Learning model is integrated into an interactive Streamlit web application, allowing users to enter student details and receive instant prediction results.

## 🎯 Project Objectives

- Predict students' final academic marks using Machine Learning.
- Analyze the relationship between student characteristics and academic performance.
- Apply different regression algorithms and compare their performance.
- Perform data preprocessing and feature engineering.
- Identify a suitable regression model using cross-validation.
- Develop an interactive web application using Streamlit.
- Demonstrate the practical application of Machine Learning in educational analytics.

## 📊 Dataset Information

The project uses the Student Performance Dataset from the UCI Machine Learning Repository.

**Dataset details:**
- Total Records: 649 students.
- Target Variable: G3 (Final Grade).
- Prediction Type: Regression.
- Grade Range: 0–20.

The dataset contains information about:
- Student demographic details.
- Family background.
- Parents' education and occupation.
- School-related information.
- Study habits and academic support.
- Social and lifestyle factors.
- School attendance and absences.

## 🤖 Machine Learning Algorithms

The project explores the following regression algorithms:

1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor

The models are evaluated using 5-Fold Cross Validation to assess their predictive performance.

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Joblib | Model Serialization |
| Streamlit | Web Application Development |
| Jupyter Notebook | Model Training and Experimentation |

## 🔄 Project Workflow

1. Dataset Collection
2. Exploratory Data Analysis
3. Data Cleaning and Preprocessing
4. Feature Selection
5. Data Transformation
6. Model Training
7. Model Evaluation
8. Model Selection
9. Model Serialization
10. Streamlit Application Development
11. Model Deployment

## 🌐 Application Features

- Interactive student information form.
- Student demographic and academic information input.
- Automated Machine Learning prediction.
- Real-time final mark estimation.
- Organized prediction results.
- Student input summary.
- CSV download functionality.
- User-friendly Streamlit interface.

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Student-Mark-Prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd Student-Mark-Prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

### 5. Access the Application

Open the local URL displayed in your terminal.

Usually:

```text
http://localhost:8501
```

## Folder structure

```text
student_mark_prediction_streamlit/
├── app.py
├── requirements.txt
└── models/
    └── best_regression_model.pkl
```

Copy your existing `best_regression_model.pkl` into `models/`.

## Run locally

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate

pip install -r requirements.txt
streamlit run app.py
```

## Streamlit Community Cloud deployment

1. Push `app.py`, `requirements.txt`, and the `models/` folder to one GitHub repository.
2. Make sure `models/best_regression_model.pkl` is committed and accessible.
3. In Streamlit Community Cloud, create an app from that repository.
4. Set the main file path to `app.py`.

## Important model notes

- The notebook trains with `G3` as the target.
- The notebook removes `G1`, `G2`, and `G3` from the input features. Therefore this app does not ask for G1 or G2.
- The notebook saves the complete preprocessing + regression pipeline as the pickle file.
- Pickled scikit-learn estimators are version-sensitive. The notebook's pickle emitted a scikit-learn 1.10.0 version warning when inspected in a different environment. Keep the deployment scikit-learn version aligned with the training environment. If loading fails, recreate and save the model in the deployment environment's scikit-learn version, then update this pin.
- Do not change the feature names or their meanings without retraining the model.

## 📈 Expected Outcome

The application generates a predicted final examination mark based on the student information provided.

The prediction can help demonstrate how Machine Learning regression models can be applied to educational performance analysis.

**Note:** Predictions are estimates generated by a trained model and should not be treated as guaranteed academic results.

## 🔮 Future Enhancements

- Integrate additional Machine Learning algorithms.
- Improve prediction accuracy through hyperparameter tuning.
- Add interactive performance analytics dashboards.
- Develop student performance comparison features.
- Introduce explainable AI techniques to understand prediction factors.
- Deploy the application on a cloud platform.
- Extend the system to support additional educational datasets.

## 👨‍💻 Developer

**Sreeram Ganesh S**

B.Tech Information Technology  
Saranathan College of Engineering

**Areas of Interest:** Artificial Intelligence, Machine Learning, Data Science, and Predictive Analytics.

---

⭐ If you find this project interesting, consider giving the repository a star!
