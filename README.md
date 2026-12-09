# Iris Flower Species Prediction 🌸

## Project Overview
This project is a machine learning web application that predicts the species of an Iris flower based on four measurements: sepal length, sepal width, petal length, and petal width.

It uses a Random Forest Classifier and an interactive Streamlit interface to make predictions.

## Features
- Interactive sliders for entering flower measurements.
- Machine learning-based species prediction.
- Uses the Iris dataset available in Scikit-learn.
- Simple and user-friendly web interface.

## Technologies Used
- Python
- Streamlit
- Pandas
- Scikit-learn
- Random Forest Classifier

## Project Structure
```text
Iris-Flower-Species-Prediction/
│
├── iris_prediction.py
├── requirements.txt
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

Run the application using:

```bash
streamlit run iris_prediction.py
```

The application will open in your web browser.

## How It Works
1. The application loads the Iris dataset.
2. A Random Forest Classifier is trained using the dataset.
3. Users enter flower measurements using interactive sliders.
4. The model predicts the flower species.
5. The predicted species is displayed on the screen.

## Learning Outcomes
- Understanding machine learning classification.
- Working with the Iris dataset.
- Using Scikit-learn to build a prediction model.
- Developing interactive applications using Streamlit.


## Acknowledgement
This project was developed as a learning exercise in Python, machine learning, and interactive application development.
