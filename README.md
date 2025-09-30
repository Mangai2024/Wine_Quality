Wine Quality Prediction (Regression)

This project predicts wine quality using Random Forest and XGBoost regression models.
It is implemented in Google Colab for easy execution.

📂 Dataset

File: WineQT.csv

Target column: quality

Dropped column: Id

⚙️ Requirements
pip install pandas numpy scikit-learn xgboost

🚀 Run

Open the Colab notebook and run all cells:


📊 Evaluation Metrics

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

R² Score

✅ Example Output
--- Random Forest (Tuned) ---
MAE : 0.41
MSE : 0.30
RMSE: 0.55
R2 Score: 0.46

--- XGBoost (Tuned) ---
MAE : 0.42
MSE : 0.33
RMSE: 0.58
R2 Score: 0.39

❓ Why Accuracy is Low (Even After Tuning)

Dataset limitation: The wine quality scores are integers (3–9) based on human taste, which is subjective.

Weak correlations: Many features do not strongly explain the quality.

Small dataset: Around 1,000 rows only, which limits model learning.

Because of this, even advanced models like XGBoost usually give R² around 0.3–0.5.

👉 This is normal for the Wine Quality dataset, not a mistake in the model.

📄 License

MIT
