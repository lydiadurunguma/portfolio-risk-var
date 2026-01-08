Multi-Asset Portfolio Risk Analysis & VaR Engine

A Quantitative Risk Modeling Project in Python

This project builds a complete risk analytics engine for a 6-asset diversified portfolio using Python. It includes:

Portfolio construction

Return calculations

Performance visualization

Volatility and risk metrics

Historical VaR

Parametric (Variance–Covariance) VaR

Monte Carlo VaR

CVaR (Expected Shortfall)

Crisis Stress Testing (2008 crash, tech crash, rate shock)

Summary tables & visualizations

This project demonstrates practical quantitative finance skills including risk modeling, scenario analysis, and portfolio analytics—skills used in institutional asset management, risk teams, and treasury organizations.

Tools & Libraries

Python

NumPy

Pandas

yfinance

Matplotlib / Seaborn

SciPy

1. Portfolio Construction

The portfolio includes:

SPY – U.S. equities

QQQ – Nasdaq 100

AGG – U.S. bonds

GLD – Gold

EFA – Developed international equities

VNQ – U.S. real estate

Weights reflect an institutional-style diversified allocation.

2. Return Calculations

Daily asset returns

Portfolio returns (weighted sum)

Cumulative returns for $1 growth chart

3. Performance Visualization

A cumulative product chart shows how $1 would have grown over the sample period.

4. Risk Metrics
.Daily & Annualized Return
.Daily & Annualized Volatility

5. Value-at-Risk (VaR) Models
Historical VaR:

Uses real historical daily returns.

Parametric VaR:

Assumes normally distributed returns using mean + volatility.

Monte Carlo VaR:

Simulates 100,000 random return paths.

CVaR (Expected Shortfall):

Measures the average loss in the worst 5% of scenarios.

6. Crisis Stress Testing

Three custom macroeconomic crisis scenarios:

Equity Crash Scenario

Simulates a 2008-style U.S. stock market crash.

Tech Crash Scenario

Severe decline in QQQ and growth stocks.

Interest Rate Shock Scenario

Bond yields spike; rate-sensitive assets drop.

For each scenario, the project computes:

Portfolio % loss

Dollar loss (for any portfolio size)

Stress-test comparison chart

7. Summary Metrics Table

Portfolio Risk Summary

Annualized Return: 8.35%
Annualized Volatility: 11.07%
Historical VaR (95%): -1.00%
Historical CVaR (95%): -1.63%
Monte Carlo VaR (95%): -1.11%
Monte Carlo CVaR (95%): -1.41%

8. Key Insights

Portfolio shows strongest vulnerability to broad equity crashes.

Tech corrections are also damaging due to QQQ exposure.

Rate shocks produce more moderate losses thanks to diversification.

Historical and Monte Carlo VaR results are consistent.

Gold and bonds provide partial downside protection.


9. What This Project Demonstrates

This project showcases applied quantitative finance skills:

Portfolio risk modeling

Tail-risk analysis

Financial scenario simulation

Statistical modeling

Stress testing

Data engineering and visualization

Risk communication

These are core skills used in:

Asset management

Treasury & risk teams

Hedge funds

Quantitative research


10. How to Run This Project

Clone the repo

Install dependencies

Open the Jupyter notebook

Run cells in order



Author

Lydia Durunguma
• Economist
M.A. Applied Economics
