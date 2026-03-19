## Stock Analysis Dashboard Project

## Overview
This project analyzes historical stock prices and quarterly revenue data for Tesla, Amazon, AMD, and GameStop. The goal is to extract, clean, analyze, and visualize financial data using Python in order to identify patterns and generate investment insights.

## Project Purpose
In this project, I worked as a Data Analyst / Data Scientist for a startup investment firm. The aim was to study stock performance and company revenue trends in order to support data-driven investment decisions.

## Objectives
- Extract historical stock price data
- Extract quarterly revenue data
- Clean and prepare the datasets
- Perform exploratory data analysis
- Build visual dashboards using Plotly
- Compare stock performance across companies

## Companies Analyzed
- Tesla (TSLA)
- Amazon (AMZN)
- AMD (AMD)
- GameStop (GME)

## Tools and Technologies
- Python
- pandas
- yfinance
- Plotly
- VS Code
- GitHub

## Data Sources
The historical stock price data and quarterly revenue data were obtained using the `yfinance` Python library. The datasets were cleaned and analyzed using pandas.

## Methodology
The project was completed in the following stages:

1. Data collection using `yfinance`
2. Data cleaning and formatting with `pandas`
3. Feature engineering, including:
   - daily return
   - 30-day moving average
   - 90-day moving average
   - 30-day rolling volatility
4. Dashboard creation with Plotly
5. Cross-company comparison of stock prices, revenue, and volatility
6. Insight generation based on observed patterns

## Project Structure
stock-analysis-dashboard/
├── stock_analysis.py
├── README.md
├── requirements.txt
└── .gitignore

## How to Run the Project

1. Clone the repository:

git clone https://github.com/Collinxzob/stock-analysis-dashboard.git

Navigate into the project folder:

cd stock-analysis-dashboard

Install the required libraries:

pip install -r requirements.txt

Run the Python script: stock.ipynb

## Analysis Performed

The analysis included:

- Historical stock price tracking

- Quarterly revenue trend analysis

- Moving average analysis

- Volatility comparison

- Stock price comparison across companies

- Revenue comparison across companies

## Key Insights
Tesla
Tesla showed strong long-term stock growth but with significant volatility. Its price movements reflected both revenue growth and strong market expectations.

Amazon
Amazon demonstrated the most stable and consistent growth among the four companies. Its revenue growth remained strong, and its stock showed less extreme volatility.

AMD
AMD displayed strong growth patterns linked to the semiconductor industry cycle. Its stock performance generally aligned with underlying revenue growth.

GameStop
GameStop showed extreme stock price volatility that was not strongly supported by revenue performance. This suggests that market sentiment played a major role in its stock behavior.

## Conclusion
This project showed that stock performance is often linked to business fundamentals such as revenue growth, but market sentiment can also strongly influence prices. Amazon and AMD reflected more fundamental-driven growth, Tesla combined growth with high volatility, while GameStop highlighted the impact of speculative trading.

## Future Improvements

- Add more financial indicators
- Include additional companies
- Build a live dashboard application
- Automate report generation
- Integrate other financial data sources

Author
Collins Ogbuagu