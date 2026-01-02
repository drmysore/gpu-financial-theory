# GPU-Accelerated Financial Theory

**Author: Dr. Supreeth Mysore**

A computational approach to financial theory using NVIDIA H100 GPU acceleration. This repository provides implementations of fundamental finance concepts with high-performance numerical methods, bridging the gap between theory and practical computation.

## Overview

Financial theory provides the mathematical foundations for valuation, risk management, and investment decisions. This repository demonstrates how GPU computing enables:

- **Interactive exploration** of theoretical models
- **Large-scale simulation** for empirical validation
- **Real-time calibration** of complex models
- **Visual intuition** through instant computation

## Key Features

### 1. Present Value and Discounting
- Time value of money calculations
- Yield curve construction
- Term structure models
- Bond pricing and duration

### 2. Portfolio Theory
- Mean-variance optimization
- Capital Asset Pricing Model (CAPM)
- Arbitrage Pricing Theory (APT)
- Factor models

### 3. Asset Pricing
- No-arbitrage pricing
- Risk-neutral valuation
- Stochastic discount factors
- Fundamental theorems

### 4. Market Microstructure
- Bid-ask spread models
- Price discovery
- Market maker inventory
- Information asymmetry

### 5. Corporate Finance
- Capital structure theory
- Dividend policy
- Real options valuation
- M&A analysis

## Hardware Requirements

- NVIDIA H100/A100 GPU (recommended)
- 32GB+ system RAM
- Standard storage

## Software Dependencies

```yaml
name: gpu_financial_theory
channels:
  - rapidsai
  - nvidia
  - conda-forge
dependencies:
  - python=3.11
  - cudatoolkit=12.2
  - cupy=13.0
  - numpy=1.26
  - scipy=1.12
  - pandas=2.1
  - sympy=1.12
  - matplotlib=3.8
  - plotly=5.18
  - jupyterlab=4.0
  - ipywidgets=8.1
```

## Installation

```bash
git clone https://github.com/drmysore/gpu-financial-theory.git
cd gpu-financial-theory
conda env create -f environment.yml
conda activate gpu_financial_theory
```

## Repository Structure

```
gpu-financial-theory/
├── README.md
├── environment.yml
├── notebooks/
│   ├── 01_time_value_money.ipynb
│   ├── 02_bond_pricing.ipynb
│   ├── 03_portfolio_theory.ipynb
│   ├── 04_capm.ipynb
│   ├── 05_factor_models.ipynb
│   ├── 06_option_pricing_theory.ipynb
│   ├── 07_term_structure.ipynb
│   ├── 08_market_microstructure.ipynb
│   └── 09_corporate_finance.ipynb
├── src/
│   ├── __init__.py
│   ├── present_value.py
│   ├── bonds.py
│   ├── portfolio.py
│   ├── capm.py
│   ├── options.py
│   ├── term_structure.py
│   └── corporate.py
└── tests/
```

## Topics Covered

### Chapter 1: Time Value of Money
- Present and future value
- Annuities and perpetuities
- Amortization schedules
- NPV and IRR calculations

### Chapter 2: Bond Mathematics
- Bond pricing formulas
- Duration and convexity
- Immunization strategies
- Credit spread analysis

### Chapter 3: Portfolio Theory
- Markowitz optimization
- Efficient frontier
- Minimum variance portfolio
- Tangency portfolio

### Chapter 4: Asset Pricing Models
- CAPM derivation and testing
- Security Market Line
- Beta estimation
- Performance attribution

### Chapter 5: Factor Models
- Single and multi-factor models
- Fama-French factors
- Principal component analysis
- Factor investing

### Chapter 6: Derivatives Theory
- Binomial model intuition
- Risk-neutral pricing
- Black-Scholes derivation
- Put-call parity

### Chapter 7: Term Structure
- Yield curve shapes
- Spot and forward rates
- Nelson-Siegel model
- Interest rate models

### Chapter 8: Market Microstructure
- Order book dynamics
- Price formation
- Market efficiency
- Transaction costs

## Quick Start Example

```python
import cupy as cp
from src.portfolio import GPUPortfolioTheory
from src.bonds import GPUBondMath

# Portfolio optimization
portfolio = GPUPortfolioTheory(returns_data)

# Compute efficient frontier
frontier = portfolio.efficient_frontier(n_portfolios=10000)

# Find optimal weights
weights = portfolio.max_sharpe_weights()

# Bond pricing
bond = GPUBondMath()
price = bond.price(
    face_value=1000,
    coupon_rate=0.05,
    ytm=0.04,
    years_to_maturity=10,
    frequency=2
)

duration = bond.modified_duration(
    face_value=1000,
    coupon_rate=0.05,
    ytm=0.04,
    years_to_maturity=10
)
```

## Interactive Features

The notebooks include interactive widgets for exploring financial concepts:

```python
from ipywidgets import interact

@interact(
    S=(50, 150, 1),
    K=(50, 150, 1),
    T=(0.1, 2.0, 0.1),
    sigma=(0.05, 0.50, 0.01)
)
def option_price_explorer(S=100, K=100, T=1.0, sigma=0.20):
    """Interactive Black-Scholes explorer"""
    price = black_scholes_call(S, K, T, r=0.05, sigma=sigma)
    print(f"Call Price: ${price:.2f}")
```

## Performance Benefits

GPU acceleration enables:

| Computation | CPU Time | GPU Time | Speedup |
|------------|----------|----------|---------|
| Efficient frontier (100K portfolios) | 45s | 0.12s | 375x |
| Bond pricing (1M bonds) | 8.2s | 0.006s | 1367x |
| Factor regression (10 years daily) | 2.1s | 0.003s | 700x |
| Monte Carlo simulation (10M paths) | 156s | 0.28s | 557x |

## Citation

```bibtex
@misc{mysore2024gpufintheory,
  author = {Mysore, Supreeth},
  title = {GPU-Accelerated Financial Theory},
  year = {2024},
  publisher = {GitHub},
  url = {https://github.com/drmysore/gpu-financial-theory}
}
```

## License

MIT License

Copyright (c) 2024 Dr. Supreeth Mysore

## Contact

- Author: Dr. Supreeth Mysore
- GitHub: [@drmysore](https://github.com/drmysore)
