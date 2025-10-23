# California-Housing-Prices
🏠 California Housing Price Prediction

This project builds a complete machine learning pipeline to predict California housing prices using various regression algorithms.

🔧 Steps Involved

Data Preprocessing: Loaded and cleaned the dataset (housing.csv) with proper handling of missing values, feature scaling, and encoding using a custom pipeline.

Stratified Splitting: Ensured balanced income category distribution across training and testing sets.

Model Training: Trained and evaluated multiple regression models:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

📊 Model Evaluation

Performed cross-validation to compare models.

Random Forest Regressor achieved the lowest RMSE and most stable performance.

⚙️ Final Script Features

Automatically trains and saves the Random Forest model using joblib.

Skips retraining if a saved model already exists (using if-else logic).

Applies the trained model to new data (input.csv) to predict median_house_value and saves predictions in output.csv.

🚀 Outcome

This robust and automated ML pipeline ensures accurate, efficient, and production-ready housing price predictions.
