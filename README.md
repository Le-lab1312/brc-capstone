# Leopold Enßlin Capstone - Can Machine Learning Tell Investors When a Barrier Reverse Convertible Is Worth Buying?

AI for Finance capstone project (Type A: Free Application), Leopold Enßlin, BBA.

The notebook builds 8,445 historical one-year BRCs (70% barrier) on 29 indices and stocks (2001–2025),
prices each coupon with a Monte Carlo simulation, and tests whether machine learning models
(logistic regression, random forest, gradient boosting) can tell an investor when a BRC's coupon
is worth the risk, using walk-forward validation with an embargo.

## How to run
1. Open the notebook in Google Colab:
   https://colab.research.google.com/github/Le-lab1312/brc-capstone/blob/main/BRC_capstone2-2.ipynb
2. Click **Runtime → Run all** (about 10 minutes).
3. The data loads automatically from `brc_prices.csv` in this repository, so the results match the manuscript exactly.

## Files
- `BRC_capstone2-2.ipynb`: the full analysis, with outputs
- `brc_prices.csv`: daily closing prices 2000–2026 from Yahoo Finance (saved for reproducibility)

## Requirements
Python 3, pandas, numpy, matplotlib, scikit-learn, yfinance (all available in Google Colab). Random seed: 42.

## Use of generative AI
Claude (Anthropic) was used to help write the code and structure the project.
All results and interpretations were checked by the author.
