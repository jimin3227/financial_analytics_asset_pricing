# Empirical Asset Pricing  
**Seasonality, Return Predictability, and Cross-Sectional Evidence**

This repository presents an empirical analysis of asset pricing anomalies using portfolio-level return data.  

The project investigates whether expected returns exhibit **calendar-based seasonality** and **predictable cross-sectional patterns**, following classical methodologies in empirical asset pricing.

The analysis is conducted at the **portfolio level**, allowing systematic patterns to be evaluated across size- and return-sorted portfolios.

---

## 📖 Overview

The analysis focuses on well-documented empirical phenomena in financial markets, including:

- **Seasonal return patterns**, with particular emphasis on January and December effects  
- **Return predictability** based on past performance over multiple horizons  
- **Cross-sectional variation in expected returns** across portfolios  

The objective is to assess whether these patterns provide evidence for deviations from strict market efficiency and how they can be interpreted within standard asset pricing frameworks.

---

## 🔍 Key Questions

- Do portfolio excess returns exhibit statistically significant **January or December seasonality**?
- How do January and December returns compare to returns during non-seasonal months (Feb–Nov)?
- Is there systematic **cross-sectional predictability** in returns based on lagged returns measured over short-, medium-, and long-term horizons?
- Are the observed patterns consistent with, or challenging to, the **Efficient Markets Hypothesis (EMH)**?

---

## 🛠 Methodology

The project follows a structured empirical asset pricing workflow:

### 1. Seasonality Tests (Calendar Effects)
- Monthly **excess returns** are constructed by aligning portfolio returns with the risk-free rate.
- Portfolio-by-portfolio **dummy regressions** are estimated to test for January and December effects:

\[
R^e_{i,t} = \alpha_i + \beta_i \cdot Jan_t + \gamma_i \cdot Dec_t + \varepsilon_{i,t}
\]

- The coefficients on the dummy variables represent **seasonal “extra” mean returns**, with statistical significance assessed using t-statistics and p-values.

### 2. Return Predictability (Fama–MacBeth Regressions)
- Cross-sectional return predictability is examined using the **Fama–MacBeth (1973)** two-step procedure.
- Monthly cross-sectional regressions relate portfolio excess returns to lagged returns measured over:
  - 1-month (short-term)
  - 12-month (momentum)
  - 60-month (long-term reversal)
- Coefficients are averaged over time and evaluated using time-series t-statistics to assess economic and statistical significance.

### 3. Portfolio-Level Interpretation
- Results are analyzed across different portfolio groups to identify:
  - Which portfolios exhibit the strongest seasonal effects
  - How predictability varies across short-term, momentum, and long-term horizons
- Emphasis is placed on **interpretability and economic intuition**, rather than purely mechanical significance.

All analyses are conducted using excess returns to maintain consistency with asset pricing theory.

---

## 📊 Key Findings

- January effects are more pronounced for certain portfolios, particularly those associated with smaller size or weaker past performance.
- December effects differ in magnitude and direction from January effects, suggesting distinct seasonal mechanisms.
- Lagged returns exhibit both **short-term continuation** and **long-term reversal**, consistent with established empirical asset pricing evidence.
- Overall, the findings document systematic deviations from strict market efficiency, while remaining subject to alternative explanations such as risk compensation, data-snooping concerns, and transaction costs.