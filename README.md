# Empirical Asset Pricing  
**Market Efficiency, Seasonality, and Return Predictability**

This repository contains an empirical analysis of market efficiency and return predictability using portfolio-level return data.

The project examines whether expected returns are related to past returns and calendar-based seasonal patterns, following classical methodologies in empirical asset pricing.

---

## 📖 Overview

The analysis focuses on well-documented anomalies in financial markets, including:

- Seasonal return patterns (January and December effects)
- The relation between past returns and expected returns
- Cross-sectional predictability across size- and return-sorted portfolios

The goal is to evaluate whether these patterns provide evidence for or against market efficiency, and how they can be interpreted within standard asset pricing frameworks.

---

## 🔍 Key Questions

- Do portfolio returns exhibit statistically significant January or December seasonality?
- How do returns from February–December compare to January returns across portfolios?
- Is there systematic predictability in returns based on past 1-month, 12-month, and 60-month performance?
- Are the observed patterns consistent with or contradictory to the Efficient Markets Hypothesis?

---

## 🛠 Methodology

The project employs standard empirical asset pricing techniques and follows a structured empirical workflow:

1. **Seasonality Analysis**  
   Portfolio excess returns are regressed on calendar dummy variables to estimate January- and December-specific seasonal effects.  
   This allows mean returns in January and December to be compared against returns in other months.

2. **Return Predictability Analysis**  
   The relation between past returns and expected returns is examined using the Fama–MacBeth (1973) methodology.  
   Monthly cross-sectional regressions are run using lagged returns measured over 1-month, 12-month, and 60-month horizons, with coefficients averaged over time and evaluated using time-series t-statistics.

3. **Portfolio Strategy Construction**  
   The empirical findings are combined to construct trading strategies that exploit documented seasonal and return-based patterns.  
   Strategy performance is summarized using time-series means and standard deviations of excess returns.

All returns are analyzed in excess of the risk-free rate.

---

## 📊 Analysis Summary

- January seasonality is pronounced for certain portfolios, particularly small and past-losing portfolios
- December effects differ in magnitude and direction from January effects
- Past returns exhibit both short-term continuation and long-term reversal patterns
- These findings highlight empirical deviations from strict market efficiency, while remaining subject to statistical, economic, and transaction-cost-based explanations

---

## 📂 Repository Structure

```text
├── data/              # Portfolio return data
├── notebooks/         # Empirical analysis and regressions
├── figures/           # Tables and visualizations
├── results/           # Regression outputs and summary statistics
├── README.md
