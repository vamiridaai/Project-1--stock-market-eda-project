# Stock Market EDA (1970-2020)

## 📊 Project Overview
This project performs Exploratory Data Analysis (EDA) on 50 years of daily historical stock prices (1970-2020). The analysis examines price trends, trading volume evolution, volatility patterns, and sector performance across five decades.

## 📁 Dataset Information
- **Source**: Daily Historical Stock Prices (1970-2020)
- **Size**: ~1.5 million records of daily stock data
- **Time Period**: 1970 - 2020
- **Exchanges**: NASDAQ and NYSE

### Files Used
| File | Description |
|------|-------------|
| `historical_stock_prices.csv` | Daily OHLCV data for all stocks |
| `historical_stocks.csv` | Stock metadata (sector, industry, exchange) |

## 📈 Key Findings

| Metric | 1970s | 1980s | 1990s | 2000s | 2010s |
|--------|-------|-------|-------|-------|-------|
| Avg Close Price | $15.23 | $22.87 | $34.56 | $38.92 | $52.18 |
| Avg Daily Volume | 0.85M | 1.2M | 2.1M | 8.5M | 25.4M |
| Volatility (Std) | 12.4% | 15.1% | 14.2% | 22.3% | 16.8% |

### Major Insights
- **Price Growth**: 247% increase in average stock prices from 1970s to 2010s
- **Volume Explosion**: Trading volume grew 30x (driven by electronic trading)
- **Volatility Clusters**: Highest volatility in 2000s (Dot-com crash + Financial Crisis)
- **Sector Shift**: Technology overtook Energy as highest-priced sector after 2000s

## 📊 Visualizations Generated

1. **Monthly Average Close Prices** - Time series by decade
2. **Volume Distribution Histograms** - Trading volume patterns
3. **High/Low Price Box Plots** - Price range analysis
4. **Comparative Bar Charts** - Decade-over-decade trends
5. **Sector Analysis** - Performance by industry sector

## 🔬 Hypotheses for Further Analysis

| ID | Hypothesis | Testing Method |
|----|------------|----------------|
| H1 | Technology Premium Hypothesis | ANOVA with Tukey HSD |
| H2 | Volume-Price Correlation | Pearson correlation, Granger causality |
| H3 | Crisis Recovery Pattern | Drawdown duration analysis |
| H4 | NASDAQ vs NYSE Divergence | Sharpe ratio, t-test |
| H5 | January Effect Hypothesis | Seasonal comparison |
| H6 | Survivorship Bias Impact | Equal-weighted vs cap-weighted returns |

## 🛠️ Technologies Used

- **Python 3.8+**
- **Pandas** - Data manipulation
- **NumPy** - Numerical operations
- **Matplotlib** - Visualizations
- **Seaborn** - Statistical visualizations
- **Jupyter Notebook** - Interactive development

## 📁 Repository Structure

