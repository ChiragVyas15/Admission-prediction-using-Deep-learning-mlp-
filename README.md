# 🎓 Admission Prediction using Deep Learning (MLP)

A Deep Learning-based web application that predicts a student's **Chance of Admission** using academic and profile-related features. The project utilizes a **Multi-Layer Perceptron (MLP)** built with TensorFlow and Keras to estimate admission probability, demonstrating the application of AI in educational analytics.

---

## 📌 Features

* 🎓 Predicts the probability of student admission
* 🧠 Deep Learning model using Multi-Layer Perceptron (MLP)
* ⚡ Real-time predictions with Streamlit
* 📊 User-friendly web interface
* 📈 Data preprocessing and feature scaling
* 💾 Pre-trained model for fast inference

---

## 🛠️ Tech Stack

* Python
* TensorFlow
* Keras
* Streamlit
* Scikit-learn
* Pandas
* NumPy
* Matplotlib
* Joblib / Pickle

---

## 📂 Project Structure

```text
Admission-prediction-using-Deep-learning-mlp/
│
├── app.py
├── model.keras
├── scaler.pkl
├── requirements.txt
├── notebook.ipynb
├── README.md
├── Admission_Predict.csv
└── assets/
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/ChiragVyas15/Admission-prediction-using-Deep-learning-mlp-.git
cd Admission-prediction-using-Deep-learning-mlp-
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

Open your browser and visit:

```text
http://localhost:8501
```

---

## 📊 Deep Learning Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Feature Scaling
6. Train-Test Split
7. Build Multi-Layer Perceptron (MLP)
8. Model Training
9. Model Evaluation
10. Streamlit Deployment

---

## 🧠 Model Architecture

* Input Layer
* Multiple Dense Hidden Layers
* ReLU Activation Function
* Dropout Layers (to reduce overfitting)
* Output Layer (Regression)
* Mean Squared Error (MSE) Loss
* Adam Optimizer

---

## 💡 Input Features

The model predicts admission chances based on academic and profile details such as:

* GRE Score
* TOEFL Score
* University Rating
* Statement of Purpose (SOP)
* Letter of Recommendation (LOR)
* CGPA
* Research Experience

---

## 🎯 How It Works

1. Enter the student's academic details.
2. The input data is preprocessed and scaled.
3. The trained MLP model analyzes the features.
4. The application predicts the **Chance of Admission** as a probability score.
5. The prediction is displayed instantly.

---

## 📈 Model Evaluation

The regression model is evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

## 📦 Requirements

Install all required libraries:

```bash
pip install -r requirements.txt
```

Common dependencies include:

* tensorflow
* keras
* streamlit
* pandas
* numpy
* scikit-learn
* matplotlib
* joblib

---

## 📸 Demo

Add screenshots of your application here.

```text
images/home.png
images/prediction.png
```

---

## 🔮 Future Improvements

* Hyperparameter tuning
* Explainable AI (SHAP/LIME)
* Advanced Deep Learning architectures
* REST API using FastAPI
* Docker support
* Cloud deployment (AWS, Azure, GCP)
* Student profile analytics dashboard

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push the branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Chirag Vyas**

* GitHub: https://github.com/ChiragVyas15

---

⭐ If you found this project useful, please give it a **Star** on GitHub and share your feedback!
