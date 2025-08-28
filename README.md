#  Freelance Rate Predictor

This repository contains a machine learning project that predicts **freelancer hourly rates** based on multiple profile features such as experience, skills, ratings, and certifications.  

The project demonstrates a complete machine learning pipeline including **data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and evaluation**.

---

##  Project Structure

├── Freelancer_Rate_Prediction.ipynb # Main Jupyter Notebook
├── freelancer.csv # Dataset used for training & testing
├── README.md # Project documentation


---

##  Dataset

The dataset `freelancer.csv` includes the following features:

- **Work_Domain** → Freelancer's professional domain (e.g., Web Development, Design)  
- **Experience_Years** → Total years of experience  
- **Projects_Completed** → Number of completed projects  
- **Avg_Rating** → Average client rating (out of 5)  
- **Retention_Rate** → Client retention rate  
- **Premium_Certified** → Whether the freelancer holds a premium certification (binary: Yes/No)  
- **Portfolio_Pieces_Count** → Number of portfolio items  
- **Learning_Hours_Per_Week** → Average hours spent learning or upskilling  

 **Target Variable** → `Rate` (freelancer’s hourly rate)

---

##  Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/SnehalSolawala/Freelance-Rate-Predictor.git
   cd Freelance-Rate-Predictor

2. Install Dependencies
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter xgboost lightgbm catboost


## Usage

1. Launch Jupyter Notebook:
  jupyter notebook Freelancer_Rate_Prediction.ipynb

2. Inside the notebook, you can:
  
      Load and preprocess freelancer.csv
      
      Perform exploratory data analysis (EDA)
      
      Train multiple machine learning models
      
      Compare model performances (MAE, RMSE, R²)
      
      Predict freelancer hourly rates

## Models Implemented

  Linear Regression

## Results

  Visualizations of prediction accuracy and feature importance
  
  Insights into which freelancer attributes influence rates the most

## Future Work

  Hyperparameter tuning with GridSearchCV / Optuna
  
  Deployment as a REST API using Flask or FastAPI
  
  Interactive UI with Streamlit for real-time predictions

## Requirements

  Python 3.8+
  
  Libraries:
  
  pandas
  
  numpy
  
  scikit-learn
  
  matplotlib
  
  seaborn
  
