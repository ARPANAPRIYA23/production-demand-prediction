# 📈 Production Demand Prediction System

## About the Project

Production planning is one of the biggest challenges for manufacturing and retail businesses. Producing too much inventory increases storage costs, while producing too little can lead to stock shortages and lost sales. The goal of this project is to make that decision easier by using Machine Learning to predict future product demand based on historical data.

The Production Demand Prediction System combines a Spring Boot backend, a Flask-based Machine Learning service, and a MySQL database into a single application. The backend collects user input, sends it to the trained Machine Learning model for prediction, and stores the results for future reference.

This project was developed to gain hands-on experience in integrating Java backend development with Python Machine Learning models while building a complete end-to-end application.

---

# Problem Statement

Demand forecasting is often performed manually or using simple calculations, which can lead to inaccurate predictions. Poor forecasting affects production planning, inventory management, and overall business efficiency.

This project aims to solve that problem by using a trained Machine Learning model to generate demand predictions automatically, helping businesses make better production decisions.

---

# Objectives

The main objectives of this project are:

* Predict future production demand using Machine Learning.
* Reduce dependency on manual forecasting.
* Store prediction history for future analysis.
* Demonstrate integration between Spring Boot and Flask using REST APIs.
* Build a complete full-stack application that combines Java, Python, and MySQL.

---

# Features

* Predict product demand using a trained Machine Learning model.
* Interactive and easy-to-use interface.
* Spring Boot backend for business logic.
* Flask API for Machine Learning predictions.
* MySQL database to store prediction history.
* REST API communication between Java and Python.
* Dashboard to display prediction results.
* Scalable architecture that can be extended with additional features in the future.

---

# Technology Stack

### Backend

* Java
* Spring Boot
* Maven
* REST APIs

### Machine Learning

* Python
* Flask
* Scikit-learn
* Pandas
* NumPy
* Joblib

### Database

* MySQL

### Frontend

* HTML
* CSS
* JavaScript
* Chart.js

### Development Tools

* IntelliJ IDEA
* Visual Studio Code
* Git
* GitHub
* Postman

---

# How the System Works

The workflow of the application is simple and follows these steps:

1. The user enters the required production details through the web interface.
2. Spring Boot receives the request and validates the input.
3. The backend sends the data to the Flask API.
4. Flask loads the trained Random Forest model and generates a prediction.
5. The prediction is returned to the Spring Boot application.
6. The result is displayed to the user.
7. The prediction is saved in the MySQL database for future reference.

This separation of responsibilities keeps the application modular and makes it easier to maintain.

---

# Machine Learning Model

The prediction model used in this project is **Random Forest Regressor**.

Random Forest was selected because it performs well on structured datasets, handles complex relationships between features, and generally produces stable and accurate predictions without extensive parameter tuning.

The overall Machine Learning workflow includes:

* Data collection
* Data cleaning
* Feature selection
* Model training
* Model evaluation
* Model deployment using Flask

The trained model is stored as a serialized file and loaded whenever a prediction request is received.

---

# System Architecture

```text
User
   │
   ▼
Spring Boot Application
   │
REST API
   │
   ▼
Flask Server
   │
Random Forest Model
   │
   ▼
Prediction
   │
   ▼
MySQL Database
```

---

# Project Structure

```text
production-demand-prediction/
│
├── springboot-backend/
│
├── flask-ml-model/
│   ├── app.py
│   ├── model.pkl
│   └── train.csv
│
├── database/
│
├── screenshots/
│
├── README.md
│
└── .gitignore
```

---

# Screenshots

Below are a few screenshots of the application.

* Dashboard
* Prediction Form
* Prediction Result
* Database Records
* Graph Visualization

*(Replace this section with actual screenshots after uploading them to the repository.)*

---

# Getting Started

## Prerequisites

Before running the project, make sure the following are installed:

* Java 17 (or your project version)
* Maven
* Python
* MySQL
* Git

## Installation

1. Clone the repository.
2. Configure the MySQL database.
3. Update the database credentials in `application.properties`.
4. Install the required Python dependencies.
5. Start the Flask server.
6. Run the Spring Boot application.
7. Open the application in your browser and begin making predictions.

---

# Future Improvements

There are several features that can be added in future versions of this project:

* User authentication and authorization
* Support for multiple products
* Real-time analytics dashboard
* Cloud deployment
* Email report generation
* Export predictions as PDF or Excel
* Deep Learning-based forecasting models

---

# What I Learned

Building this project helped me understand how different technologies can work together in a real-world application.

Some of the key concepts I learned include:

* Developing REST APIs using Spring Boot
* Integrating Java applications with Python services
* Deploying Machine Learning models using Flask
* Managing relational databases with MySQL
* Building and testing end-to-end applications
* Version control using Git and GitHub

This project also improved my understanding of backend development, Machine Learning integration, and software architecture.

---

# Author

**Arpana Priya**

B.Tech – Computer Science & Engineering

I enjoy building backend applications and exploring how Machine Learning can be integrated into real-world software solutions. This project reflects my interest in combining Java development with AI to solve practical business problems.

If you have any suggestions or feedback, feel free to connect with me through GitHub or LinkedIn.

