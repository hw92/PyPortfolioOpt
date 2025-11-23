# PyPortfolioOpt - Comprehensive Guide for AI Finance Development

> A complete guide covering project structure, usage patterns, position sizing, and integration with complementary open source tools.

---

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Installation](#installation)
5. [Quick Start](#quick-start)
6. [Integration Patterns for AI Finance](#integration-patterns-for-ai-finance)
7. [Position Sizing Features](#position-sizing-features)
8. [Complementary Open Source Projects](#complementary-open-source-projects)
9. [Integration Examples](#integration-examples)
10. [Recommended Stack for AI Finance App](#recommended-stack-for-ai-finance-app)
11. [Learning Resources](#learning-resources)

---

## Overview

### What is PyPortfolioOpt?

**PyPortfolioOpt** (v1.5.6) is a production-ready Python library for **portfolio optimization**. It implements both classical and modern portfolio optimization techniques, published in the Journal of Open Source Software (JOSS 2021).

**Key Purpose:** Transform a set of assets and return/risk estimates into **optimal portfolio weights** that maximize returns for a given risk level (or minimize risk for a target return).

### Key Features

- **Classical Methods:** Mean-variance optimization (Markowitz 1952)
- **Modern Methods:** Black-Litterman, Hierarchical Risk Parity, CVaR, CDaR
- **Risk Models:** Sample covariance, shrinkage estimators, semicovariance
- **Practical Output:** Convert weights to actual share allocations
- **Extensible:** Add custom objectives/constraints via cvxpy

### Why Use It for AI Finance?

1. **Modular Design** - Easily plug in AI-generated return predictions
2. **Black-Litterman Support** - Combine market priors with AI "views"
3. **Multiple Risk Measures** - Variance, semivariance, CVaR, CDaR
4. **Practical Output** - Convert weights to actual share allocations
5. **Well-Tested** - ~100% coverage, real financial data tests
6. **Academic Quality** - Published in JOSS, implements established methods

---

## Project Structure

```
PyPortfolioOpt/
├── pypfopt/                          # Main library (~3,700 lines)
│   ├── __init__.py                   # Package exports
│   ├── expected_returns.py           # Return estimation methods
│   ├── risk_models.py                # Covariance/risk estimation
│   ├── objective_functions.py        # Optimization objectives
│   ├── base_optimizer.py             # Base classes for all optimizers
│   ├── efficient_frontier/           # Core optimizers
│   │   ├── efficient_frontier.py     # Mean-variance (Markowitz)
│   │   ├── efficient_semivariance.py # Downside risk optimization
│   │   ├── efficient_cvar.py         # Conditional Value at Risk
│   │   └── efficient_cdar.py         # Conditional Drawdown at Risk
│   ├── black_litterman.py            # Black-Litterman model
│   ├── hierarchical_portfolio.py     # Hierarchical Risk Parity (HRP)
│   ├── cla.py                        # Critical Line Algorithm
│   ├── discrete_allocation.py        # Convert weights to share counts
│   ├── plotting.py                   # Visualization utilities
│   └── exceptions.py                 # Custom exceptions
├── cookbook/                          # 5 Jupyter tutorials
│   ├── 1-RiskReturnModels.ipynb
│   ├── 2-Mean-Variance-Optimisation.ipynb
│   ├── 3-Advanced-Mean-Variance-Optimisation.ipynb
│   ├── 4-Black-Litterman-Allocation.ipynb
│   └── 5-Hierarchical-Risk-Parity.ipynb
├── tests/                             # Extensive test suite
│   └── resources/stock_prices.csv    # Test data (20 tickers)
├── example/                           # Python examples
│   └── examples.py
├── docs/                              # ReadTheDocs documentation
├── pyproject.toml                     # Project configuration
├── requirements.txt                   # Dependencies
└── README.md                          # Project documentation
```

### Class Hierarchy

```
BaseOptimizer (base classes)
├── BaseConvexOptimizer
│   ├── EfficientFrontier
│   │   ├── EfficientSemivariance
│   │   ├── EfficientCVaR
│   │   └── EfficientCDaR
│   └── (used by BlackLittermanModel internally)
├── CLA (alternative optimizer)
├── HRPOpt (hierarchical approach)
└── DiscreteAllocation (allocation converter)

BlackLittermanModel (independent, helper class)
```

---

## Core Components

### 1. Expected Returns Estimation (`pypfopt.expected_returns`)

Methods for estimating future asset returns:

```python
from pypfopt import expected_returns

# Simple average historical returns
mu = expected_returns.mean_historical_return(prices)

# Exponentially weighted (more weight to recent data)
mu = expected_returns.ema_historical_return(prices)

# Capital Asset Pricing Model
mu = expected_returns.capm_return(prices, market_prices)

# Utility functions
returns = expected_returns.returns_from_prices(prices)
prices = expected_returns.prices_from_returns(returns)
```

### 2. Risk Models (`pypfopt.risk_models`)

Covariance matrix estimation methods:

```python
from pypfopt import risk_models

# Basic sample covariance
S = risk_models.sample_cov(prices)

# Semicovariance (downside-focused)
S = risk_models.semicovariance(prices)

# Exponentially weighted
S = risk_models.exp_cov(prices)

# Shrinkage estimators (recommended)
from pypfopt import CovarianceShrinkage
S = CovarianceShrinkage(prices).ledoit_wolf()
S = CovarianceShrinkage(prices).oracle_approximating()

# Robust estimate
S = risk_models.min_cov_determinant(prices)

# Fix numerical issues
S = risk_models.fix_nonpositive_semidefinite(S)
```

### 3. Portfolio Optimizers

| Class | Use Case | Key Methods |
|-------|----------|-------------|
| `EfficientFrontier` | Classic mean-variance | `max_sharpe()`, `min_volatility()`, `efficient_return()`, `efficient_risk()` |
| `EfficientSemivariance` | Focus on downside risk | Same as EfficientFrontier |
| `EfficientCVaR` | Tail risk management | Same as EfficientFrontier |
| `EfficientCDaR` | Drawdown-based optimization | Same as EfficientFrontier |
| `BlackLittermanModel` | Incorporate AI predictions as "views" | `bl_returns()`, `bl_cov()` |
| `HRPOpt` | Hierarchical Risk Parity (no return estimates needed) | `optimize()` |
| `CLA` | Critical Line Algorithm (alternative solver) | `max_sharpe()`, `min_volatility()` |

### 4. Objective Functions (`pypfopt.objective_functions`)

```python
from pypfopt import objective_functions

# Built-in objectives
objective_functions.portfolio_variance(w, cov_matrix)
objective_functions.portfolio_return(w, expected_returns)
objective_functions.sharpe_ratio(w, expected_returns, cov_matrix)
objective_functions.L2_reg(w, gamma=1)  # Diversification
objective_functions.quadratic_utility(w, expected_returns, cov_matrix, risk_aversion)
objective_functions.transaction_cost(w, w_prev, k=0.001)
objective_functions.ex_ante_tracking_error(w, cov_matrix, benchmark_weights)
objective_functions.ex_post_tracking_error(w, historic_returns, benchmark_returns)
```

### 5. Discrete Allocation (`pypfopt.discrete_allocation`)

Convert continuous weights to actual share counts:

```python
from pypfopt import DiscreteAllocation, get_latest_prices

latest_prices = get_latest_prices(prices)
da = DiscreteAllocation(weights, latest_prices, total_portfolio_value=100000)

# Two methods available
allocation, leftover = da.greedy_portfolio()   # Fast greedy algorithm
allocation, leftover = da.lp_portfolio()       # Linear programming (optimal)
```

---

## Installation

### Using pip

```bash
pip install pyportfolioopt
```

### From source

```bash
git clone https://github.com/PyPortfolio/PyPortfolioOpt.git
cd PyPortfolioOpt
pip install .
```

### Dependencies

**Required (Core):**
- `cvxpy >= 1.1.19` - Convex optimization solver
- `numpy >= 1.26.0` - Numerical computing
- `pandas >= 0.19` - Data frames and time series
- `scipy >= 1.3.0` - Scientific computing
- `scikit-learn >= 0.24.1` - Covariance shrinkage

**Optional:**
- `matplotlib >= 3.2.0` - Plotting
- `plotly >= 5.0.0` - Interactive plots

---

## Quick Start

### Basic Example

```python
import pandas as pd
from pypfopt import EfficientFrontier, expected_returns, risk_models

# 1. Load price data
df = pd.read_csv("prices.csv", parse_dates=True, index_col="date")

# 2. Calculate expected returns and sample covariance
mu = expected_returns.mean_historical_return(df)
S = risk_models.sample_cov(df)

# 3. Optimize for maximal Sharpe ratio
ef = EfficientFrontier(mu, S)
weights = ef.max_sharpe()
cleaned_weights = ef.clean_weights()

# 4. Get portfolio performance
ef.portfolio_performance(verbose=True)
# Output: Expected annual return: 30.5%, Annual volatility: 22.2%, Sharpe Ratio: 1.28

# 5. Convert to discrete allocation
from pypfopt import DiscreteAllocation, get_latest_prices

latest_prices = get_latest_prices(df)
da = DiscreteAllocation(cleaned_weights, latest_prices, total_portfolio_value=10000)
allocation, leftover = da.greedy_portfolio()

print("Discrete allocation:", allocation)
print(f"Funds remaining: ${leftover:.2f}")
```

---

## Integration Patterns for AI Finance

### Pattern 1: AI-Generated Return Predictions to Portfolio

```python
from pypfopt import EfficientFrontier, risk_models

# Your AI model predicts expected returns
ai_predicted_returns = your_ai_model.predict(features)  # pandas Series

# Use historical data for risk estimation
S = risk_models.CovarianceShrinkage(prices).ledoit_wolf()

# Optimize
ef = EfficientFrontier(ai_predicted_returns, S)
weights = ef.max_sharpe()
performance = ef.portfolio_performance()  # returns (return, volatility, sharpe)
```

### Pattern 2: Black-Litterman (Blend Market Priors + AI Views)

The Black-Litterman model is ideal for AI integration - it combines market equilibrium returns with your AI's "views" on specific assets.

```python
from pypfopt import BlackLittermanModel, EfficientFrontier, risk_models

# Your AI has "views" on specific assets (expected returns)
ai_views = {"AAPL": 0.15, "GOOGL": 0.10, "TSLA": -0.05}

S = risk_models.sample_cov(prices)
bl = BlackLittermanModel(S, absolute_views=ai_views)
posterior_returns = bl.bl_returns()

ef = EfficientFrontier(posterior_returns, S)
weights = ef.max_sharpe()
```

### Pattern 3: Risk-Focused (No Return Prediction Needed)

When you don't have confidence in return predictions, use HRP:

```python
from pypfopt import HRPOpt

# HRP only needs returns data, no expected return estimates
returns = prices.pct_change().dropna()
hrp = HRPOpt(returns)
weights = hrp.optimize()
```

### Pattern 4: Custom Objectives & Constraints

```python
from pypfopt import EfficientFrontier, objective_functions

# Position size limits
ef = EfficientFrontier(mu, S, weight_bounds=(0, 0.15))  # Max 15% per asset

# Add L2 regularization (prevents concentrated portfolios)
ef.add_objective(objective_functions.L2_reg, gamma=0.1)

# Add sector constraints
ef.add_constraint(lambda w: w[0] + w[1] + w[2] <= 0.3)  # Sector limit

weights = ef.max_sharpe()
```

---

## Position Sizing Features

### 1. Weight Optimization (Continuous Weights)

Optimizers output **percentage weights** (0.0 to 1.0) for each asset:

```python
ef = EfficientFrontier(mu, S)
weights = ef.max_sharpe()
# Output: {'AAPL': 0.15, 'GOOGL': 0.25, 'MSFT': 0.60, ...}
```

### 2. Weight Bounds (Min/Max Position Sizes)

```python
# No single position > 20%
ef = EfficientFrontier(mu, S, weight_bounds=(0, 0.20))

# Allow short selling (130/30 strategy)
ef = EfficientFrontier(mu, S, weight_bounds=(-0.30, 1.0))

# Per-asset bounds
bounds = [(0, 0.1), (0, 0.15), (0.05, 0.2), ...]  # per ticker
ef = EfficientFrontier(mu, S, weight_bounds=bounds)
```

### 3. Discrete Allocation (Weights to Share Counts)

```python
from pypfopt import DiscreteAllocation, get_latest_prices

weights = {'AAPL': 0.15, 'GOOGL': 0.25, 'MSFT': 0.60}
latest_prices = get_latest_prices(prices)

da = DiscreteAllocation(
    weights,
    latest_prices,
    total_portfolio_value=100000  # Your capital
)

allocation, leftover = da.greedy_portfolio()
# allocation = {'AAPL': 8, 'GOOGL': 15, 'MSFT': 145}  # Share counts
# leftover = 234.56  # Uninvested cash
```

### 4. L2 Regularization (Prevent Concentrated Positions)

```python
from pypfopt import objective_functions

ef = EfficientFrontier(mu, S)
ef.add_objective(objective_functions.L2_reg, gamma=1)  # Higher = more diversified
weights = ef.max_sharpe()
```

### 5. Transaction Costs (Rebalancing-aware Sizing)

```python
from pypfopt import objective_functions

current_weights = {'AAPL': 0.10, 'GOOGL': 0.30, ...}  # Existing positions

ef = EfficientFrontier(mu, S)
ef.add_objective(
    objective_functions.transaction_cost,
    w_prev=current_weights,
    k=0.001  # 10 basis points per trade
)
weights = ef.max_sharpe()
```

### 6. Short Portfolio Sizing

```python
# 130/30 strategy: 130% long, 30% short
ef = EfficientFrontier(mu, S, weight_bounds=(-1, 1))
weights = ef.efficient_return(target_return=0.15)

da = DiscreteAllocation(
    weights,
    latest_prices,
    total_portfolio_value=100000,
    short_ratio=0.30  # 30% short
)
allocation, leftover = da.greedy_portfolio(reinvest=True)
```

### What PyPortfolioOpt Does NOT Provide

| Feature | Status | Alternative |
|---------|--------|-------------|
| Kelly Criterion sizing | Not built-in | Use `keeks` or `jpceia/kelly` |
| Dollar-cost averaging | Not included | External logic |
| Risk parity (equal risk contribution) | Partial (HRP) | Use HRPOpt or custom objective |
| Dynamic rebalancing signals | Not included | Use transaction_cost objective |
| Options/derivatives sizing | Not included | Different domain |

---

## Complementary Open Source Projects

### Portfolio Visualization & Analytics

| Project | Description | GitHub |
|---------|-------------|--------|
| **pyfolio** | Portfolio risk analytics, tear sheets, drawdown analysis | [quantopian/pyfolio](https://github.com/quantopian/pyfolio) |
| **Empyrial** | All-in-one portfolio management (wraps PyPortfolioOpt + QuantStats) | [ssantoshp/Empyrial](https://github.com/ssantoshp/Empyrial) |
| **QuantStats** | Portfolio analytics and performance metrics | [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) |
| **FinQuant** | Portfolio analysis and optimization | [fmilthaler/FinQuant](https://github.com/fmilthaler/FinQuant) |

### Kelly Criterion / Position Sizing

| Project | Description | GitHub |
|---------|-------------|--------|
| **jpceia/kelly** | Multiple Kelly criterion variants | [jpceia/kelly](https://github.com/jpceia/kelly) |
| **keeks** | Bankroll allocation (Kelly, Fractional Kelly, OptimalF) | [wdm0006/keeks](https://github.com/wdm0006/keeks) |
| **KellyPortfolio** | Kelly optimal allocations with forecasts | [thk3421-models/KellyPortfolio](https://github.com/thk3421-models/KellyPortfolio) |
| **deltaray-io/kelly-criterion** | Kelly calculation from Ernie Chan's book | [deltaray-io/kelly-criterion](https://github.com/deltaray-io/kelly-criterion) |
| **Position-Sizing** | Kelly + Monte Carlo simulation | [lukezhuo/Position-Sizing](https://github.com/lukezhuo/Position-Sizing) |

### Backtesting Frameworks

| Project | Description | GitHub/Docs |
|---------|-------------|-------------|
| **bt** | Flexible backtesting framework | [pmorissette/bt](https://pmorissette.github.io/bt/) |
| **Zipline-reloaded** | Event-driven backtesting | [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) |
| **Backtrader** | Feature-rich backtesting | [mementum/backtrader](https://github.com/mementum/backtrader) |
| **Quantdom** | Backtesting with GUI | [constverum/Quantdom](https://github.com/constverum/Quantdom) |

### Curated Resource Lists

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Comprehensive list of quant finance libraries
- [GitHub: quantitative-finance](https://github.com/topics/quantitative-finance) - Topic page
- [GitHub: kelly-criterion](https://github.com/topics/kelly-criterion) - Kelly implementations

---

## Integration Examples

### Example 1: PyPortfolioOpt + Kelly Criterion

```python
import pandas as pd
from pypfopt import EfficientFrontier, expected_returns, risk_models

# Step 1: Get optimal weights from PyPortfolioOpt
prices = pd.read_csv("prices.csv", index_col="date", parse_dates=True)
mu = expected_returns.mean_historical_return(prices)
S = risk_models.sample_cov(prices)

ef = EfficientFrontier(mu, S)
weights = ef.max_sharpe()

# Step 2: Calculate Kelly fraction manually
returns = prices.pct_change().dropna()
portfolio_returns = (returns * pd.Series(weights)).sum(axis=1)

win_rate = (portfolio_returns > 0).mean()
avg_win = portfolio_returns[portfolio_returns > 0].mean()
avg_loss = abs(portfolio_returns[portfolio_returns < 0].mean())

kelly_fraction = win_rate - ((1 - win_rate) / (avg_win / avg_loss))
half_kelly = kelly_fraction * 0.5  # Conservative: use half Kelly

# Step 3: Apply Kelly to position sizing
final_weights = {k: v * half_kelly for k, v in weights.items()}
print(f"Kelly Fraction: {kelly_fraction:.2%}")
print(f"Half Kelly Weights: {final_weights}")
```

### Example 2: PyPortfolioOpt + pyfolio (Visualization)

```python
import pandas as pd
from pypfopt import EfficientFrontier, expected_returns, risk_models
import pyfolio as pf

# Step 1: Optimize with PyPortfolioOpt
prices = pd.read_csv("prices.csv", index_col="date", parse_dates=True)
mu = expected_returns.mean_historical_return(prices)
S = risk_models.sample_cov(prices)

ef = EfficientFrontier(mu, S)
weights = ef.max_sharpe()

# Step 2: Calculate portfolio returns
returns = prices.pct_change().dropna()
portfolio_returns = (returns * pd.Series(weights)).sum(axis=1)

# Step 3: Analyze with pyfolio
pf.create_full_tear_sheet(portfolio_returns)

# Or individual plots
pf.plot_drawdown_periods(portfolio_returns)
pf.plot_monthly_returns_heatmap(portfolio_returns)
pf.plot_rolling_sharpe(portfolio_returns)
```

### Example 3: PyPortfolioOpt + bt (Backtesting)

```python
import bt
import pandas as pd
from pypfopt import EfficientFrontier, expected_returns, risk_models

# Custom weighting algorithm using PyPortfolioOpt
class PyPortfolioOptWeights(bt.Algo):
    def __call__(self, target):
        prices = target.universe.loc[:target.now]
        if len(prices) < 252:  # Need enough history
            return False

        mu = expected_returns.mean_historical_return(prices)
        S = risk_models.sample_cov(prices)

        ef = EfficientFrontier(mu, S)
        weights = ef.max_sharpe()

        target.temp['weights'] = weights
        return True

# Create strategy
strategy = bt.Strategy('PyPortfolioOpt_MaxSharpe', [
    bt.algos.RunMonthly(),
    PyPortfolioOptWeights(),
    bt.algos.Rebalance()
])

# Run backtest
prices = pd.read_csv("prices.csv", index_col="date", parse_dates=True)
backtest = bt.Backtest(strategy, prices)
result = bt.run(backtest)
result.plot()
result.display()
```

### Example 4: PyPortfolioOpt + QuantStats

```python
import pandas as pd
from pypfopt import EfficientFrontier, expected_returns, risk_models
import quantstats as qs

# Optimize
prices = pd.read_csv("prices.csv", index_col="date", parse_dates=True)
mu = expected_returns.mean_historical_return(prices)
S = risk_models.sample_cov(prices)

ef = EfficientFrontier(mu, S)
weights = ef.max_sharpe()

# Calculate returns
returns = prices.pct_change().dropna()
portfolio_returns = (returns * pd.Series(weights)).sum(axis=1)

# Generate HTML report
qs.reports.html(portfolio_returns, "SPY", output="portfolio_report.html")

# Or get specific metrics
print(f"Sharpe Ratio: {qs.stats.sharpe(portfolio_returns):.2f}")
print(f"Max Drawdown: {qs.stats.max_drawdown(portfolio_returns):.2%}")
print(f"Calmar Ratio: {qs.stats.calmar(portfolio_returns):.2f}")
print(f"Sortino Ratio: {qs.stats.sortino(portfolio_returns):.2f}")
```

### Example 5: Complete Sizing Workflow

```python
import pandas as pd
from pypfopt import (
    EfficientFrontier,
    expected_returns,
    risk_models,
    objective_functions,
    DiscreteAllocation,
    get_latest_prices
)

# 1. Load data
prices = pd.read_csv("prices.csv", index_col="date", parse_dates=True)

# 2. Estimate returns and risk
mu = expected_returns.mean_historical_return(prices)
S = risk_models.CovarianceShrinkage(prices).ledoit_wolf()

# 3. Optimize with constraints
ef = EfficientFrontier(mu, S, weight_bounds=(0.02, 0.15))  # 2-15% per position
ef.add_objective(objective_functions.L2_reg, gamma=0.5)    # Encourage diversification
weights = ef.max_sharpe()
clean_weights = ef.clean_weights()

# 4. Get performance metrics
expected_return, volatility, sharpe = ef.portfolio_performance()

# 5. Convert to actual share counts
latest_prices = get_latest_prices(prices)
da = DiscreteAllocation(clean_weights, latest_prices, total_portfolio_value=50000)
allocation, leftover = da.lp_portfolio()

print(f"Allocation: {allocation}")
print(f"Cash remaining: ${leftover:.2f}")
print(f"Expected return: {expected_return:.1%}")
print(f"Volatility: {volatility:.1%}")
print(f"Sharpe Ratio: {sharpe:.2f}")
```

---

## Recommended Stack for AI Finance App

```
+-----------------------------------------------------+
|                YOUR AI FINANCE APP                  |
+-----------------------------------------------------+
|  AI/ML Layer: Your models for return prediction    |
|  - TensorFlow, PyTorch, scikit-learn, etc.         |
+-----------------------------------------------------+
|  Optimization: PyPortfolioOpt                       |
|  - EfficientFrontier, BlackLitterman, HRP          |
+-----------------------------------------------------+
|  Position Sizing: keeks or jpceia/kelly            |
|  - Kelly Criterion, Fractional Kelly, OptimalF     |
+-----------------------------------------------------+
|  Backtesting: bt or zipline-reloaded               |
|  - Strategy testing, historical simulation         |
+-----------------------------------------------------+
|  Analytics: pyfolio + QuantStats                   |
|  - Tear sheets, drawdown, risk metrics             |
+-----------------------------------------------------+
|  Visualization: plotly or matplotlib               |
|  - Charts, interactive dashboards                  |
+-----------------------------------------------------+
```

### Quick Install Commands

```bash
# Core optimization
pip install pyportfolioopt

# Kelly Criterion
pip install kelly       # jpceia/kelly
pip install keeks       # wdm0006/keeks

# Analytics & Visualization
pip install pyfolio-reloaded  # maintained fork
pip install quantstats

# Backtesting
pip install bt
pip install zipline-reloaded

# Data
pip install yfinance    # Yahoo Finance data
```

---

## Learning Resources

### In This Repository

| Resource | Path | Purpose |
|----------|------|---------|
| Example code | `example/examples.py` | Quick reference |
| Tutorial 1 | `cookbook/1-RiskReturnModels.ipynb` | Return/risk estimation |
| Tutorial 2 | `cookbook/2-Mean-Variance-Optimisation.ipynb` | Basic optimization |
| Tutorial 3 | `cookbook/3-Advanced-Mean-Variance-Optimisation.ipynb` | Constraints & objectives |
| Tutorial 4 | `cookbook/4-Black-Litterman-Allocation.ipynb` | AI views integration |
| Tutorial 5 | `cookbook/5-Hierarchical-Risk-Parity.ipynb` | HRP method |
| Test data | `tests/resources/stock_prices.csv` | 20 tickers for testing |

### External Resources

- [PyPortfolioOpt ReadTheDocs](https://pyportfolioopt.readthedocs.io/en/latest/)
- [JOSS Paper](https://joss.theoj.org/papers/10.21105/joss.03066)
- [Tidy Finance with Python](https://www.tidy-finance.org/python/)
- [awesome-quant GitHub](https://github.com/wilsonfreitas/awesome-quant)

---

## Citation

If you use PyPortfolioOpt for published work:

```bibtex
@article{Martin2021,
  doi = {10.21105/joss.03066},
  url = {https://doi.org/10.21105/joss.03066},
  year = {2021},
  publisher = {The Open Journal},
  volume = {6},
  number = {61},
  pages = {3066},
  author = {Robert Andrew Martin},
  title = {PyPortfolioOpt: portfolio optimization in Python},
  journal = {Journal of Open Source Software}
}
```

---

*Document created: 2025-11-23*
*Based on PyPortfolioOpt v1.5.6*
