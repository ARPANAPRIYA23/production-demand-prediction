Production Demand Prediction System
Overview

The Production Demand Prediction System is an AI-powered web application designed to forecast future product demand using Machine Learning techniques. The system helps businesses make informed decisions regarding production planning, inventory management, and resource allocation by predicting demand based on historical data.

This project combines Machine Learning, Backend Development, Database Management, and REST API integration to create a complete end-to-end demand forecasting solution.

Problem Statement

Many businesses struggle to accurately estimate future product demand. Incorrect predictions can lead to:

Overstocking
Understocking
Increased operational costs
Customer dissatisfaction
Inefficient resource utilization

This system addresses these challenges by using historical production data and machine learning algorithms to generate demand forecasts.

Objectives
Predict future product demand with high accuracy.
Reduce manual forecasting efforts.
Improve inventory and production planning.
Provide a user-friendly dashboard for prediction management.
Store historical prediction records for analysis.
System Architecture
User Interface
      │
      ▼
Spring Boot Application
      │
      ▼
REST API Communication
      │
      ▼
Flask Machine Learning Service
      │
      ▼
Random Forest Model
      │
      ▼
Prediction Result
      │
      ▼
MySQL Database
Technology Stack
Frontend
HTML5
CSS3
JavaScript
Chart.js
Backend
Java
Spring Boot
Maven
REST APIs
Machine Learning
Python
Flask
Scikit-Learn
Pandas
NumPy
Joblib/Pickle
Database
MySQL
Development Tools
IntelliJ IDEA
VS Code
Git
GitHub
Postman
Machine Learning Workflow
Data Collection

Historical production data was collected and stored in a CSV dataset.

Data Preprocessing

The following preprocessing steps were performed:

Missing value handling
Data cleaning
Feature selection
Data transformation
Model Training

The Random Forest Regressor algorithm was used because:

Handles non-linear relationships effectively
Reduces overfitting
Provides strong prediction accuracy
Works well with tabular business datasets
Model Evaluation

Evaluation metrics used:

MAE (Mean Absolute Error)
RMSE (Root Mean Square Error)
R² Score
Model Deployment

The trained model was saved as:

model.pkl

and exposed through a Flask API.

Key Features
Demand Prediction

Users can enter production-related parameters and obtain predicted demand values.

Historical Records

All predictions are stored for future reference and analysis.

Interactive Dashboard

The application provides visual representation of demand predictions using charts.

REST API Integration

Spring Boot communicates with the Flask ML service through REST APIs.

Database Management

Prediction records are stored and managed using MySQL.

Project Modules
User Interface Module

Responsible for:

Data input
Dashboard visualization
Prediction display
Spring Boot Backend Module

Responsible for:

Request handling
Business logic
Database operations
API communication
Flask ML Module

Responsible for:

Loading trained model
Receiving input features
Performing predictions
Returning prediction results
Database Module

Responsible for:

Storing prediction history
Managing records
Data retrieval
API Workflow
Prediction Request
POST /predict

Sample Flow:

User Input
     ↓
Spring Boot Controller
     ↓
Flask API
     ↓
Random Forest Model
     ↓
Prediction Generated
     ↓
Response Returned
     ↓
Stored in Database
Database Design
Prediction Table
Column	Description
id	Unique Identifier
product_name	Product Name
quantity	Production Quantity
demand_prediction	Predicted Demand
prediction_date	Date of Prediction
Project Structure
production-demand-prediction
│
├── springboot-backend
│   ├── src
│   ├── pom.xml
│
├── flask-ml-model
│   ├── app.py
│   ├── model.pkl
│   ├── train.csv
│
├── database
│   └── production_demand.sql
│
├── screenshots
│
├── README.md
│
└── .gitignore
Future Enhancements
Deep Learning-based forecasting
Multi-product prediction support
Real-time analytics dashboard
Cloud deployment
User authentication and role management
Export reports in PDF and Excel formats
Learning Outcomes

Through this project, I gained practical experience in:

Spring Boot Development
REST API Integration
Machine Learning Model Deployment
Flask Framework
Database Design
Git and GitHub
Full Stack Development
Problem Solving and System Integration
Author

Arpana Priya

B.Tech Computer Science & Engineering
Backend Developer | Java | Spring Boot | Machine Learning Enthusiast
