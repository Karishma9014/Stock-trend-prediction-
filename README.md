# Stock-trend-prediction-
Stock Trend Prediction is a Python-based project that analyzes previous stock prices and predicts whether the stock price may increase or decrease. It can be used as a simple machine-learning project for learning data analysis and prediction.
# Stock Trend Prediction

prices = [100, 102, 105, 103, 108, 110, 112, 115, 114, 118]

print("Stock Prices:")
print(prices)

# Calculate average of recent prices
recent_prices = prices[-5:]
average = sum(recent_prices) / len(recent_prices)

print("Recent Average Price:", average)

# Simple trend prediction
if prices[-1] > average:
    print("Prediction: 📈 Stock may show an UPWARD trend.")
elif prices[-1] < average:
    print("Prediction: 📉 Stock may show a DOWNWARD trend.")
else:
    print("Prediction: ➡️ Stock trend may remain STABLE.")
