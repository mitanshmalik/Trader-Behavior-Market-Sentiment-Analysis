# Trader Behavior & Market Sentiment Analysis

## Assignment Overview

A comprehensive data science analysis exploring the intricate relationship between **trader performance** and **market sentiment** using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

### Datasets

1. **Bitcoin Market Sentiment Dataset** (2,646 records)
   - Date range: February 2018 - April 2024
   - Columns: `timestamp`, `value` (0-100), `classification` (Fear/Greed/Neutral/Extreme), `date`
   - Source: Fear & Greed Index

2. **Historical Trader Data from Hyperliquid** (211,226 records)
   - Date range: December 2024
   - Columns: `Account`, `Coin`, `Execution Price`, `Size Tokens`, `Size USD`, `Side`, `Timestamp IST`, `Start Position`, `Direction`, `Closed PnL`, `Leverage`, `Fee`, `Trade ID`, etc.
   - Contains full trading history with profitability metrics

### Objectives

[X] Explore the relationship between trader performance and market sentiment
[X] Uncover hidden patterns in trading behavior across sentiment zones
[X] Deliver insights that drive smarter trading strategies
[X] Analyze how profitability, risk, and volume vary with market sentiment
[X] Identify contrarian opportunities and behavioral anomalies

## Directory Structure

```
ds_kunal_garg/
├── notebook_1.ipynb          # Main comprehensive analysis notebook
├── notebook_2.ipynb          # Optional additional deep-dive analysis
├── csv_files/                # Data storage directory
│   ├── fear_greed_index.csv  # Market sentiment data
│   ├── historical_data.csv   # Trading transaction data
│   └── data_summary.csv      # Metadata and data summary
├── outputs/                  # Visual outputs and results
│   └── *.png / *.jpg         # Generated charts and visualizations
├── ds_report.pdf             # Final written report with insights
└── README.md                 # This file - project documentation
```

## Analysis Sections

### Notebook 1: Complete Analysis Pipeline

1. **Data Loading & Preprocessing**
   - Load and clean both datasets
   - Handle missing values and data type conversions
   - Align dates for sentiment-trading correlation

2. **Exploratory Data Analysis (EDA)**
   - Fear & Greed Index distribution
   - Trading activity patterns
   - Volume and profitability metrics
   - Interactive visualizations

3. **Sentiment-Trader Behavior Relationship**
   - Trading volume by sentiment
   - Profitability analysis across sentiment zones
   - Win rate and profit factor calculations

4. **Performance Metrics**
   - Win/loss statistics by sentiment
   - Risk-adjusted returns analysis
   - Profit factor comparisons

5. **Buy vs Sell Analysis**
   - Directional bias during different sentiments
   - P&L comparison: Long vs Short trades
   - Trading frequency patterns

6. **Risk Management Analysis**
   - Position sizing by sentiment
   - Volatility and loss frequency metrics
   - Risk-reward dynamics

7. **Statistical Correlations**
   - Sentiment ↔ Trading Volume correlation
   - Sentiment ↔ Daily P&L correlation
   - Time-series relationship analysis

8. **Hidden Patterns Detection**
   - Contrarian trading performance
   - Sentiment-aligned vs contrarian trades
   - Price momentum analysis by sentiment

9. **Key Findings & Recommendations**
   - Comprehensive summary of insights
   - Actionable trading strategies
   - Risk management guidelines

10. **Conclusion**
    - Key takeaways
    - Future improvements
    - Next steps for implementation

## How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn plotly
```

### Execute Locally
1. Open `notebook_1.ipynb` in Jupyter Lab or Google Colab
2. Ensure `csv_files/` directory contains both datasets
3. Run all cells sequentially
4. Visualizations will display interactively

### Expected Outputs
- Interactive Plotly charts and visualizations
- Detailed statistical analysis tables
- Summary statistics and correlation matrices
- Strategic recommendations based on findings

## Key Findings Preview

- **Sentiment Distribution**: Market sentiment varies across 5 classifications (Extreme Fear to Extreme Greed)
- **Trading Activity**: Clear correlation between sentiment extremes and trading volume
- **Profitability Patterns**: Different sentiment zones show distinct P&L characteristics
- **Risk Behavior**: Traders adjust position sizing and leverage based on market sentiment
- **Contrarian Opportunities**: Extreme sentiment periods offer unique trading opportunities

## Technical Stack

- **Python 3.x**: Data processing and analysis
- **Pandas**: Data manipulation and aggregation
- **NumPy**: Numerical computations
- **Matplotlib & Seaborn**: Static visualizations
- **Plotly**: Interactive charts and dashboards
- **Jupyter/Google Colab**: Interactive notebooks

## Notes

- All data preprocessing is automated within the notebook
- No external API calls required (data is local)
- Visualizations are interactive and fully responsive
- Analysis is reproducible and scalable
- Report can be exported as PDF from Jupyter

## Learning Outcomes

This analysis demonstrates:
- Advanced data analysis and EDA techniques
- Statistical correlation and hypothesis testing
- Interactive data visualization with Plotly
- Real-world trading data analysis
- Strategic insights from complex datasets
- Professional presentation of findings

## Submission Details

**Role**: Junior Data Scientist – Trader Behavior Insights  
**Submission**: Complete notebook + analysis outputs  
**Evaluation Focus**: Analytical depth, visualization quality, actionable insights, code clarity

---
# ds_kunal_garg
