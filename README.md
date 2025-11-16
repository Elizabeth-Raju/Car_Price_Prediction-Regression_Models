🚗 Car Price Prediction – Machine Learning Regression Project

This project predicts car prices in the US market using multiple machine learning regression models.
The goal is to help a Chinese automobile company understand pricing dynamics before entering the US market.

📌 Objectives

Identify significant variables affecting car prices

Build and compare five regression models

Assess performance using R², MSE, and MAE

Improve accuracy using hyperparameter tuning

Provide insights to guide market strategy and vehicle design

🧹 Data Preprocessing

The following preprocessing steps were applied:

✔️ Data Cleaning

Loaded dataset (CarPrice_Assignment.csv)

Extracted CarCompany from CarName

Fixed inconsistent brand spellings (e.g., "vw", "vokswagen" → "volkswagen")

✔️ Feature Engineering

One-hot encoded categorical variables

Removed irrelevant variable car_ID

Handled outliers using the IQR method

✔️ Scaling

Standardized numerical features (required for Linear Regression & SVR)

✔️ Train/Test Split

80% training, 20% testing

🧠 Models Implemented

Five regression algorithms were trained:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Gradient Boosting Regressor

Support Vector Regressor (SVR)

Each model was evaluated on the test set.

🏆 Best Performing Model
⭐ Random Forest Regressor

It achieved:

Highest R² score

Lowest MSE & MAE

Ability to capture complex nonlinear relationships

Strong generalization capability

Therefore, Random Forest was chosen as the final model.

🔍 Key Factors Affecting Car Price

Feature importance analysis revealed that the following attributes have the strongest influence on price:

Engine size

Curb weight

Horsepower

Car width & car length

Wheelbase

Fuel efficiency (city & highway mpg)

Car brand indicators

These factors can guide strategic decisions in design and pricing.

⚙️ Hyperparameter Tuning

Used GridSearchCV to optimize the Random Forest model:

n_estimators

max_depth

min_samples_split

The tuned model showed improved accuracy over the default model.

📁 Files in Repository
📦 Car Price Prediction Project
│
├── CarPricePrediction.ipynb   # Jupyter Notebook with full analysis & models
├── CarPrice_Assignment.csv    # Dataset
└── README.md                  # Project documentation

📌 Conclusion

This project successfully identifies the most important factors driving car prices in the US market and builds accurate predictive models.
These insights can help guide the automobile company’s pricing strategy, vehicle design, and market positioning.