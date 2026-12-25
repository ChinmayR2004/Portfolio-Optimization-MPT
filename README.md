# Portfolio Optimization Using Modern Portfolio Theory

## Project Overview

This project applies **Modern Portfolio Theory (MPT)** to construct, optimize, and evaluate diversified portfolios using historical stock market data.

Using Python, the project analyzes 65 US stocks across multiple sectors and explores the relationship between portfolio risk and return through mean-variance optimization.

## Key Features

- Historical stock price collection using Yahoo Finance.
- Data cleaning and daily return calculation.
- Annualized return, volatility, and covariance analysis.
- Simulation of 10,000 random portfolios.
- Minimum-variance portfolio optimization.
- Maximum-Sharpe-ratio (tangency) portfolio optimization.
- Efficient frontier visualization.
- Portfolio allocation and performance comparison.
- Chronological 80/20 out-of-sample evaluation.

## Methodology

### Data

- **Source:** Yahoo Finance (`yfinance`)
- **Universe:** 65 US-listed stocks across multiple sectors.
- **Frequency:** Daily adjusted closing prices.
- **Period:** Approximately five years.
- **Annualization factor:** 252 trading days.
- **Risk-free rate:** 4% annually.

### Portfolio Optimization

Three portfolio strategies are constructed:

1. **Equal-Weight Portfolio:** Allocates an equal weight to every stock.
2. **Minimum-Variance Portfolio:** Minimizes annualized portfolio variance.
3. **Tangency Portfolio:** Maximizes the Sharpe ratio.

Optimization uses SciPy's Sequential Least Squares Programming (SLSQP) algorithm.

### Constraints

- Long-only positions (no short selling).
- Portfolio weights sum to 100%.
- Individual asset weights range from 0 to 100%.

## In-Sample Results

These results use the full historical dataset to estimate portfolio weights. They represent retrospective in-sample estimates.

| Portfolio | Annualized Return | Annualized Volatility | Sharpe Ratio |
|---|---:|---:|---:|
| Equal Weight | 13.49% | 15.89% | 0.5975 |
| Minimum Variance | 14.95% | 11.52% | 0.9503 |
| Tangency | 31.92% | 15.83% | 1.7640 |

## Efficient Frontier

The efficient frontier illustrates the trade-off between expected portfolio return and annualized volatility.

![Efficient Frontier](images_MPT/images/images_MPT/images/efficient_frontier.png)

## Portfolio Allocations

The optimized portfolios produce different asset allocations depending on their risk-return objectives.

![Portfolio Allocations](images_MPT/images/images_MPT/images/portfolio_allocation.png)

## Historical Cumulative Performance

This visualization compares the cumulative growth of the three strategies using full-sample optimized weights. It is an in-sample retrospective analysis, not an independent backtest.

![Cumulative Performance](images_MPT/images/images_MPT/images/cumulative_performance.png)

## Out-of-Sample Evaluation

To evaluate performance on unseen observations, the return dataset is divided chronologically:

- **Training set:** First 80% (1,002 observations).
- **Testing set:** Remaining 20% (251 observations).
- Portfolio weights are estimated using training data only and then applied to the testing period.

### Out-of-Sample Results

| Portfolio | Annualized Return | Annualized Volatility | Sharpe Ratio | Final Value of $1 |
|---|---:|---:|---:|---:|
| Equal Weight | 13.73% | 12.63% | 0.7702 | $1.1375 |
| Minimum Variance | 20.47% | 11.81% | 1.3948 | $1.2177 |
| Tangency | 20.55% | 16.11% | 1.0273 | $1.2114 |

The minimum-variance portfolio achieved the highest out-of-sample Sharpe ratio and ending portfolio value. The tangency portfolio delivered a slightly higher annualized arithmetic return, but with greater volatility.

![Out-of-Sample Performance](images_MPT/images/images_MPT/images/out_of_sample_performance.png)

Annualized returns use arithmetic annualization (mean daily return × 252), while annualized volatility uses daily standard deviation × √252.

## Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Seaborn
- yfinance
- Jupyter Notebook / Google Colab

## How to Run

1. Clone or download this repository.
2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `images_MPT/images/images_MPT/images/Modern_Portfolio_Theory.ipynb` in Jupyter Notebook or Google Colab.
4. Execute the notebook cells sequentially.

## Limitations and Assumptions

- Historical performance does not guarantee future results.
- Full-sample optimization results are in-sample estimates.
- Out-of-sample evaluation uses a single chronological train/test split.
- Portfolio weights are treated as fixed target weights during testing, implying daily rebalancing.
- Transaction costs, taxes, slippage, and market impact are excluded.
- The selected stock universe is not point-in-time, so survivorship and selection bias may exist.
- Annualized returns use arithmetic annualization rather than CAGR.

## Repository Structure

```text
Portfolio-Optimization-MPT/
├── README.md
├── requirements.txt
└── images_MPT/
    └── images/
        └── images_MPT/
            └── images/
                ├── Modern_Portfolio_Theory.ipynb
                ├── efficient_frontier.png
                ├── portfolio_allocation.png
                ├── cumulative_performance.png
                └── out_of_sample_performance.png
```

---

*For educational and research purposes only. This project does not constitute investment advice.*
