# HOUSE_PRICE_PREDICTION_PROJECT
🏠 House Price Prediction (Seattle)
A machine learning project that predicts house prices in King County (Seattle, USA) using property features like living area, grade, bedrooms, and location.

🔗 Live demo: add your Streamlit link here (if deployed)

Dataset
King County House Sales (21,613 houses, 2014-15). Kaggle: "House Sales in King County, USA". Download kc_house_data.csv and place it in the project folder.

Workflow
Data cleaning (removed an outlier with 33 bedrooms)
Feature engineering (house age, renovation flag, sale year and month)
Log transform of the price
Trained and compared 3 models
Built a Streamlit web app
Results
Model	R²	Avg. Error (MAE)
Linear Regression	0.77	~$116,000
Random Forest	0.89	~$72,000
Gradient Boosting	0.90	~$70,000
Project files
train.py: trains the model and saves it
app.py: Streamlit web app
house_prize.ipynb: notebook with the full analysis
model.pkl, columns.pkl: saved model files
How to run
pip install -r requirements.txt
python train.py
streamlit run app.py
Limitations
Data is from 2014-15 and covers only the Seattle area
Prices are in USD
Tech stack
Python, pandas, NumPy, scikit-learn, Streamlit
