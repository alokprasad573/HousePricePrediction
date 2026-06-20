# House Price Prediction

## Problem Statement
Real estate buyers and sellers often rely on guesswork or outdated comparisons to estimate a property’s fair value. This project builds a regression model to predict house prices from property features such as size, number of rooms, amenities, and furnishing status, then identifies which features most strongly influence price.

This work uses a real-world housing dataset to clean and prepare data, train regression models, evaluate accuracy, and present findings through charts and business-oriented insights.


## Dataset
The dataset includes records of residential properties with the following fields:
- `price`: Property sale price
- `area`: Covered area in square feet
- `bedrooms`, `bathrooms`, `stories`, `parking`: Key property specifications
- `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea`: Binary amenity indicators (`yes`/`no`)
- `furnishingstatus`: Categorical status (`furnished`, `semi-furnished`, `unfurnished`)

The data was analyzed for missing values, duplicates, and feature distributions before modeling.

## Approach
The workflow follows a standard predictive analytics pipeline:
1. Load and inspect the data
2. Clean and treat outliers for numerical and count-based variables
3. Encode categorical variables using binary mapping and one-hot encoding
4. Split the data into training and test sets
5. Train multiple regression models
6. Evaluate model performance using MSE, RMSE, and R²

## Feature Engineering
- Binary features were converted from `yes`/`no` to numeric values
- `furnishingstatus` was transformed using one-hot encoding with a dropped reference level
- Numerical features were capped or imputed to reduce the impact of outliers
- The final feature set includes both structural and amenity-related variables that influence price

## Models Evaluated
- **Linear Regression**: A baseline regression model to establish a linear relationship between price and property features.
- **RidgeCV Regression**: Regularized regression with cross-validated alpha selection for more stable coefficient estimates.
- **Random Forest Regressor**: A tree-based ensemble model that captures nonlinear relationships and feature interactions.

## Key Results
- Random Forest delivered the strongest performance among the evaluated models.
- RidgeCV also demonstrated robust performance with regularization benefits.
- The model errors were measured with:
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - R² score

## Business Insights
- `area` is the most influential driver of house price, making square footage the primary valuation signal.
- Amenities such as `airconditioning`, `parking`, and `stories` also contribute meaningfully to pricing.
- Furnishing status and preferred location are important secondary factors, highlighting the role of property quality and desirability.

## Usage
To reproduce the project or extend the analysis:
1. Open `Notebook/main.ipynb`
2. Load the dataset from `Dataset/Housing.csv`
3. Run the exploratory data analysis, preprocessing, and model training cells
4. Adjust model parameters or add new features as needed for further optimization

## Next Steps
- Incorporate additional external data such as location, neighborhood ratings, and market trends
- Add advanced feature engineering for interaction terms and derived variables
- Explore modern regression techniques or tree-based gradient boosting models
- Build a lightweight deployment layer for real-time price estimation

## Conclusion
This project provides an industry-oriented evaluation of house pricing drivers and model performance. It supports better property valuation through structured data, exploratory analysis, and multiple regression approaches, with Random Forest emerging as the most effective predictive model in this dataset.
