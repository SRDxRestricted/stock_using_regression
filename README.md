"# stock_using_regression" 
Project Workflow
1. Data Collection

Historical stock data is fetched using the yfinance library.
Example: data from Apple Inc. (AAPL) between 2023 and 2025.

2. Feature Engineering

To help the model recognize patterns in price movements, the following features are created:

Previous day’s closing price

Daily price change and percentage change

5-day, 10-day, and 20-day moving averages

Volume change percentage

These engineered features improve the model’s ability to detect short- and medium-term trends.

3. Model Training

The dataset is split into training and testing sets.
A Linear Regression model is trained on the historical features to predict the next day’s closing price.
Additional models like Ridge, Lasso, and Random Forest Regressor can also be tested for comparison.

4. Visualization

The results are plotted to compare actual vs. predicted stock prices.
The graph includes:

Actual closing prices (blue line)

Predicted closing prices (red line)

This visualization provides a clear view of how closely the model follows real price movements.

Learning Outcomes

Practical understanding of regression techniques for time-series data

Introduction to feature engineering in financial datasets

Exposure to model training, testing, and prediction using scikit-learn

Experience in interpreting model outputs and visualizing trends

How to Run

Install dependencies
pip install yfinance scikit-learn matplotlib pandas numpy

Run the script
python stock_regression.py 

Output
Graph showing actual vs predicted prices

Printed metrics for model accuracy (if included)
Future Enhancements

Add advanced technical indicators such as RSI, MACD, and exponential moving averages
Integrate deep learning models (e.g., LSTM or GRU) for sequential prediction
Implement automatic ticker selection and backtesting for performance comparison

Author

Saksham Upadhyay
