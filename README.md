Trade.ai – Trader Behavior vs Market Sentiment

Candidate
Vishnu Varthan

>> Project Overview
This project analyzes the relationship between trader behavior and overall market sentiment
using Hyperliquid historical trading data and the Bitcoin Fear & Greed Index.

The objective is to understand whether market sentiment can be used as a predictive signal
or as a risk-management indicator in trading environments.

>> Datasets Used
1. Bitcoin Fear & Greed Index  
   - Daily market sentiment data with numeric scores (0–100) and sentiment classifications.

2. Hyperliquid Historical Trader Data  
   - Historical trade-level data including execution price, trade size, leverage,
     and realized profit and loss (PnL).

 >> Methodology
- Loaded and cleaned both datasets.
- Converted timestamps and aligned data at a daily level.
- Analyzed trader profitability, leverage usage, and activity across different
  market sentiment regimes.
- Performed exploratory data analysis and statistical comparisons to evaluate
  the relationship between sentiment and trader behavior.

>> Repository Structure
ds_vishnu_varthan/
├── notebook_1.ipynb
├── csv_files/
│   ├── fear_and_greed.csv
│   └── trader_data.csv
├── outputs/
│   ├── fear_greed_rolling.png
│   └── sentiment_vs_pnl.png
└── ds_report.pdf

>> How to Run
1. Open `notebook_1.ipynb` using Google Colab.
2. Ensure sharing is set to Anyone with the link can view.
3. Run all cells to reproduce the analysis and visual outputs.

>> Key Findings
- Market sentiment shows near-zero direct correlation with trader profitability.
- Extreme Fear and Extreme Greed regimes are associated with higher leverage usage
  and increased PnL volatility.
- Market sentiment is more effective as a risk-management and regime-detection tool
  rather than a standalone predictive trading signal.

>> Conclusion
Market sentiment reflects trader psychology more than price direction.
While sentiment alone does not consistently predict profits, it provides
valuable insights for managing risk and volatility when combined with
trader behavior analysis.
