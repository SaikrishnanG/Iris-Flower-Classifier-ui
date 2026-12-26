# 🌸 Iris Flower Classifier – Machine Learning Web App

## Project Overview

The Iris Flower Classifier is a Machine Learning project that predicts the species of an Iris flower based on four measurements.

The application uses a K-Nearest Neighbors (KNN) classification model and Gradio to provide an interactive web interface.

Users can enter flower measurements and instantly receive a predicted species.

## 🚀 Live Demo

**Gradio Web App:** https://d62c474504b24a3db9.gradio.live

*Note: This is a temporary Gradio sharing link. It may expire. A permanent deployment link will be added when available.*

## 🎯 Project Objectives

- Build a Machine Learning classification model.
- Predict Iris flower species.
- Save the trained model using Joblib.
- Deploy the model using Gradio.
- Handle invalid user inputs.
- Document the model responsibly.

## 📊 Dataset Information

**Dataset:** Iris Flower Dataset

**Source:** Scikit-learn built-in Iris dataset.

- Total samples: 150
- Total features: 4
- Target classes: 3

### Input Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |

### Output Classes

1. Iris Setosa
2. Iris Versicolor
3. Iris Virginica

## 🤖 Model Information

| Property | Details |
|---|---|
| Algorithm | K-Nearest Neighbors (KNN) |
| K Value | 5 |
| Library | Scikit-learn |
| Model Saving | Joblib |
| Interface | Gradio |
| Programming Language | Python |

## 📈 Model Evaluation

The model was trained using the Iris dataset.

**Evaluation metric:** Accuracy

**Test accuracy:** [Enter your actual held-out test accuracy here]

Do not report training accuracy as test accuracy.

## 🖥️ Application Screenshots

### 1. Successful Prediction

![Valid Prediction](screenshots/valid_prediction.png)

### 2. Invalid Input Handling

![Invalid Input](screenshots/invalid_input.png)

## ⚙️ Installation and Usage

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the project folder

```bash
cd Iris-Flower-Classifier
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the application

```bash
python app.py
```

### Step 5: Open the application

Visit:

```text
http://127.0.0.1:7860
```

## 📁 Project Structure

```text
Iris-Flower-Classifier/
│
├── app.py
├── iris_model.joblib
├── requirements.txt
├── README.md
│
└── screenshots/
    ├── valid_prediction.png
    └── invalid_input.png
```

## 📋 Model Card

### Model Purpose

This model predicts the species of Iris flowers using their sepal and petal measurements.

It is developed for educational purposes and demonstrates a basic Machine Learning deployment workflow.

### Intended Users

- Students learning Machine Learning.
- Beginners exploring classification algorithms.
- Developers experimenting with Gradio applications.

### Training Data

The model uses the Iris dataset provided by Scikit-learn.

The dataset contains 150 samples belonging to three Iris species.

### Known Limitations

1. **Small Dataset:** The model is trained using only 150 samples, which may not represent all Iris flower variations.

2. **Limited Species:** The model can predict only Setosa, Versicolor and Virginica. It cannot identify other flower species.

3. **Input Dependency:** Incorrect or unrealistic measurements may result in unreliable predictions.

### Where This Model Should Not Be Used

- Professional botanical identification without expert verification.
- Medical or agricultural decisions requiring validated scientific evidence.
- Identifying flower species outside the three supported classes.

### Ethical Considerations

This project is intended for educational and demonstration purposes. Predictions should not be treated as guaranteed scientific identification.

## 🛠️ Technologies Used

- Python
- Scikit-learn
- NumPy
- Joblib
- Gradio
- Google Colab
- GitHub

## 🏁 Conclusion

This project demonstrates how to develop, save and deploy a Machine Learning classification model as an interactive web application.

It provides practical experience in model training, prediction, deployment, input validation and responsible model documentation.

---

**Project:** Iris Flower Classifier

**Internship:** VirtualWorks AI & Machine Learning Internship

**Author:** Your Name
