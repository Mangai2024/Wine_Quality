**🍷 Wine Quality Prediction (Regression)**

This project predicts wine quality using Random Forest and XGBoost regression models.
It is implemented in Google Colab for easy execution.

****📂 Dataset**
**
File: WineQT.csv

Target column: quality

Dropped column: Id

**⚙️ Requirements**
pip install pandas numpy scikit-learn xgboost

🚀 Run

Open the Colab notebook and run all cells:

**📊 Evaluation Metrics**

MAE → Mean Absolute Error

MSE → Mean Squared Error

RMSE → Root Mean Squared Error

R² Score → Variance explained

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

**❓ Why Accuracy is Low (Even After Tuning)**

Dataset limitation → Wine quality scores are based on human taste (subjective).

Weak correlations → Many features don’t strongly explain quality.

Small dataset → Only ~1,000 rows, which limits model learning.

➡️ Because of this, even tuned models like Random Forest and XGBoost usually give R² ~0.3–0.5.
This is normal for this dataset, not a mistake in the code.

📄 License

MIT
