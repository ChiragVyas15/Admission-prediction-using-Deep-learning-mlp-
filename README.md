# Admission-prediction-using-Deep-learning-mlp-

Project Summary
The project consists of three main parts: the data, the machine learning model, and a web application for user interaction.
The Data (Admission_Predict.csv): The project is built on a dataset that contains information about past graduate school applicants. The key features in this dataset include:
GRE Score
TOEFL Score
University Rating
SOP (Statement of Purpose strength)
LOR (Letter of Recommendation strength)
CGPA

Research experience (either 0 or 1)

The Model (grad_admission.ipynb): This Jupyter Notebook is where the predictive model is built and trained.
It uses the TensorFlow and Keras libraries to create an Artificial Neural Network (ANN).
The data is preprocessed by scaling the features to a range between 0 and 1, which helps the neural network learn more effectively.
The ANN is trained on the dataset to understand the relationship between an applicant's scores and their "Chance of Admit."
The Web Application (app.py): This script creates a user-friendly web interface using Streamlit.
It provides input fields where a user can enter their own academic details (GRE score, TOEFL score, etc.).
When the user clicks the "Predict" button, the application takes their input, scales it in the same way the training data was scaled, and feeds it to the trained neural network model.
The model then predicts the "Chance of Admit," and the result is displayed to the user on the web page.

Project Flowchart
This flowchart illustrates the project's workflow, from training the model to making a live prediction.

1. Model Training (grad_admission.ipynb)
This is the development phase where the neural network learns to predict admission chances.

Flow:

Start 🎬
Load Dataset: The Admission_Predict.csv file is loaded into a pandas DataFrame.

Preprocess Data:

The "Serial No." column is dropped as it is not needed.
The data is split into features (X) and the target (y), which is the "Chance of Admit."
The features (X) are scaled using a MinMaxScaler to normalize the data.
Split Data: The dataset is divided into a training set and a testing set.
Build Neural Network: A sequential Artificial Neural Network (ANN) is created using TensorFlow/Keras with multiple hidden layers.
Train the Model: The ANN is trained on the training data.
End of Training 🏆

2. Prediction (app.py)
This is the deployment phase where the trained model is used in a web application to predict a user's admission chance.

Flow:

Start App 🚀

User Enters Data: The user inputs their academic scores (GRE, TOEFL, CGPA, etc.) into the Streamlit web interface.
Scale User Input: The user's input data is scaled using the same MinMaxScaler that was used on the training data. This ensures consistency.
Make a Prediction: The scaled user input is fed into the trained neural network model.
Display the Result: The model's prediction for the "Chance of Admit" is displayed to the user on the web page.

End 🎉
