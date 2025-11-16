## Car Price Prediction – Regression Models

This project predicts car prices in the US market using multiple machine learning regression models. The goal is to help a Chinese automobile company understand key pricing factors and market dynamics.

## Objectives
- Identify significant factors affecting car prices  
- Build and compare regression models  
- Evaluate using R², MSE, and MAE  
- Improve performance through hyperparameter tuning  

## Data Preprocessing
- Cleaned dataset and extracted CarCompany  
- Fixed brand name inconsistencies  
- One-hot encoded categorical features  
- Handled outliers using the IQR method  
- Scaled numerical variables (for LR & SVR)  
- Train-test split (80/20)  

## Models Implemented
- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  
- Gradient Boosting Regressor  
- Support Vector Regressor (SVR)  

## Best Model
**Random Forest Regressor** provided:
- Highest test R²  
- Lowest error metrics (MSE, MAE)  
- Best capture of nonlinear relationships  

## Key Features Affecting Price
Top variables influencing car price:
- Engine size  
- Curb weight  
- Horsepower  
- Car dimensions (width & length)  
- Wheelbase  
- Fuel efficiency  
- Brand indicators  

## Hyperparameter Tuning
GridSearchCV was used to tune the Random Forest model, resulting in improved performance.

## Files in Repository
- CarPrice.ipynb  
- CarPrice_Assignment.csv  
- README.md
## Author
Elizabeth Raju
