# Unsupervised learning trading strategy

# 


To achieve the goal of implementing an unsupervised learning trading strategy and comparing its performance to the S\&P 500, This project follows a structured pipeline. This architecture combines financial data acquisition, technical analysis, risk factor modeling, machine learning, and portfolio optimization.
---



###### Below is a high-level diagram and description of how these elements work together:



### 1\. Data Acquisition \& Feature Engineering

The process begins by sourcing raw market data.



&nbsp;	•**Constituent List:** Scrapes the current S\&P 500 company list from Wikipedia.

&nbsp;	•**Price Data:** Downloads historical OHLCV (Open, High, Low, Close, Volume) and Adjusted Close prices for these symbols using yfinance.

&nbsp;	•**Technical Indicators:** Calculates features to describe stock behavior, including Garman-Klass Volatility, RSI (Relative Strength Index), Bollinger Bands, ATR (Average True Range), and MACD (Moving Average Convergence Divergence).

&nbsp;	•**Dollar Volume:** Computes dollar volume as a proxy for liquidity.



### 2\. **Preprocessing \& Liquidity Filtering**

To ensure the strategy is tradable and computationally efficient, the data is refined.



&nbsp;	•**Monthly Aggregation:** Converts business-daily data into month-end frequency.

&nbsp;	•**Liquidity Filter:** Identifies the top 150 most liquid stocks for each month based on a 5-year rolling average of dollar volume.



### 3\. Risk Factor Analysis \& Return horizons

The project enriches the dataset with sophisticated financial features.



&nbsp;	•**Momentum Features:** Calculates historical returns across different time horizons (1, 2, 3, 6, 9, and 12 months).

&nbsp;	•**Fama-French 5-Factors:** Integrates external factor data (Market Risk, Size, Value, Profitability, and Investment).

&nbsp;	•**Rolling Betas:** Uses Rolling OLS regression to estimate how sensitive each stock's returns are to these five factors over time.



### 4\. Unsupervised Learning (Clustering)

This is the "AI" core of this project.



&nbsp;	•**K-Means Clustering:** For each month, the model groups similar stocks together based on all engineered features (technical indicators, returns, and factor betas). The goal is to identify a "cluster" of stocks that exhibit characteristics likely to outperform or provide diversification.



### 5\. Portfolio Optimization \& Evaluation

The final stage transforms the ML insights into a tradable portfolio.



&nbsp;	•**Efficient Frontier:** Assets are selected from a target cluster, and PyPortfolioOpt is used to find the optimal weights.

&nbsp;	•**Max Sharpe Ratio:** The optimization focuses on maximizing the Sharpe Ratio (risk-adjusted return).

&nbsp;	•**Backtesting \& Visualization:** The resulting portfolio returns are calculated and visualized alongside the S\&P 500 index returns to evaluate success.





