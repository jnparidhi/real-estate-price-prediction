# Real Estate Price Prediction

This project focuses on predicting housing prices using Machine Learning techniques. Multiple regression models were implemented and compared to identify the best-performing model.

---

## Project Overview

The goal of this project is to predict house prices based on various features such as number of rooms and other attributes.

The project includes:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Model training and evaluation
- Model comparison using cross-validation

---

## Dataset

The dataset consists of 14 features describing various aspects of housing such as demographics, infrastructure, and room details:
- RM (average number of rooms)
- LSTAT (percentage of lower status population)

The target variable is:
- MEDV (house price)

---

## Exploratory Data Analysis

Performed EDA to understand data patterns and relationships:
- Histograms to analyze feature distributions
- Scatter plots to study correlation between features and target variable
- Identified strong relationship between RM and housing prices

---

## Models Used

- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  

---

## Model Evaluation

Models were evaluated using:
- Cross-validation
- Mean error
- Standard deviation
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)

### Results

| Model            | Mean Error | Standard Deviation |
|------------------|-----------|--------------------|
| Random Forest    | 3.33      | 0.63               |
| Decision Tree    | 4.19      | 0.80               |
| Linear Regression| 5.02      | 1.05               |

👉 Random Forest performed the best with the lowest error and better stability.

---

## Key Insights

- Number of rooms (RM) has a strong positive impact on house prices  
- Random Forest provides better performance compared to other models  
- Cross-validation helps in understanding model stability  

---

## Technologies Used

- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Scikit-learn  
- Jupyter Notebook  

---

## ▶️ How to Run

1. Clone the repository:
```
git clone https://github.com/jnparidhi/real-estate-price-prediction.git
```
2. Open the project folder and run:
```
jupyter notebook
```

---

## Future Improvements

- Add hyperparameter tuning for better performance  
- Deploy the model using a web application  
- Use larger and more diverse datasets  

---

## Acknowledgement

This project was built as part of learning Machine Learning and applying concepts to real-world datasets.

---

## Contact

- LinkedIn: https://www.linkedin.com/in/paridhi-jain-51054a372 
- Email: jn.paridhi02@gmail.com