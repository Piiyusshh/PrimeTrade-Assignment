# Bitcoin Fear & Greed Index vs Hyperliquid Trader Performance Analysis

## Project Overview

This project analyzes the relationship between the Bitcoin Fear & Greed Index and trader performance on the Hyperliquid exchange. Historical trading data was combined with daily market sentiment data to explore how different market conditions influence trading activity, profitability, trade size, and overall trading behavior.

---

## Objectives

- Clean and preprocess the provided datasets.
- Merge trading data with the Bitcoin Fear & Greed Index.
- Perform exploratory data analysis (EDA).
- Identify patterns between market sentiment and trading performance.
- Summarize key findings using visualizations.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure

```text
PrimeTrade-Assignment/
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── outputs/
│   └── merged_data.csv
│
├── README.md
└── requirements.txt
```

---

## Analysis Performed

- Data Cleaning & Preprocessing
- Dataset Merging
- Trade Count by Market Sentiment
- Average Closed PnL Analysis
- Total Closed PnL Analysis
- Win Rate Analysis
- Average Trade Size Analysis
- Average Trading Fee Analysis
- Buy vs Sell Distribution
- Correlation Analysis
- Monthly Profit Trend
- Top 10 Most Traded Coins

---

## Key Findings

- Fear market conditions had the highest trading activity.
- Extreme Greed produced the highest average profit per trade.
- Fear generated the highest total realized profit because of increased trading volume.
- Traders placed larger average trade sizes during Fear periods.
- Win rates were highest during Extreme Greed.
- Market sentiment influences trading behavior, profitability, and trading activity, although it is not the only factor affecting performance.

---

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook notebooks/sentiment_analysis.ipynb
```

4. Run all cells sequentially.

---

## Author

**Piyush Solanki**