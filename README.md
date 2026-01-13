# Trader Behavior Analysis Using Bitcoin Market Sentiment

## Project Overview
This project analyzes the relationship between **Bitcoin market sentiment (Fear & Greed Index)** and **trader behavior and performance** using historical trade-level data from Hyperliquid.

The objective is to understand how market psychology influences:
- Trading decisions (Buy/Sell behavior)
- Risk-taking (trade size)
- Profitability (PnL outcomes)

The insights from this analysis can help design **sentiment-aware trading and risk management strategies**.

---

## Datasets Used

### 1. Historical Trader Data (Hyperliquid)
- Trade-level data with over **200,000 trades**
- Key features include:
  - Account
  - Trade size (USD)
  - Buy/Sell side
  - Closed PnL
  - Timestamp

### 2. Bitcoin Fear & Greed Index
- Daily market sentiment data
- Sentiment categories:
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

---

## Problem Statement
How does Bitcoin market sentiment influence trader behavior and profitability?

---

## Approach

1. Data loading and inspection  
2. Timestamp standardization and feature engineering  
3. Merging trade data with daily sentiment data  
4. Exploratory Data Analysis (EDA)  
5. Behavioral pattern discovery  
6. Machine Learning (Logistic Regression) for profitability prediction  
7. Insight generation and business recommendations  

---

## Key Insights

- Traders tend to take **larger positions during Greed and Extreme Greed phases**.
- **Average profitability decreases during Greed**, indicating overconfidence.
- **Fear phases show more controlled risk-taking** and stable performance.
- Extreme Greed periods exhibit **high PnL volatility and deeper losses**.

---

## Machine Learning Model

- **Model Used:** Logistic Regression
- **Target:** Whether a trade is profitable or not
- **Key Features:**
  - Fear & Greed index value
  - Trade size (USD)
  - Trading fee
  - Buy/Sell side

The model supports the EDA findings by showing that **higher greed levels and larger trade sizes reduce the probability of profitable trades**.

---

## Business Recommendations

- Implement **sentiment-based risk controls**.
- Reduce leverage and trade size during Extreme Greed phases.
- Trigger trader alerts during sentiment extremes.
- Encourage disciplined trading during high-greed market conditions.

---

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

---

## How to Run the Project

1. Clone the repository
2. Install required libraries
3. Open the Jupyter Notebook:
