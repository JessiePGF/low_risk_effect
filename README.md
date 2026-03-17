# Low Risk Effect Replication (BAC, BAV)

## Overview
This project replicates the Betting Against Correlation (BAC) and Betting Against Volatility (BAV) factors using Taiwan equity data.

## Data
- Taiwan stock data (daily)  
- Fama-French factors (monthly)  
**Source:** TEJ (Taiwan Economic Journal)  
**Time Period:** 2000-01-01 to 2024-12-31

## Procedure

### 1. Volatility, Correlation
- Rolling volatility (1-year window)
- Rolling correlation (5-year window, 3-day overlapping returns)

### 2. Beta
$$
\begin{aligned}
\hat{\beta}_{i}^{TS} = \hat{\rho}_{i, m} \frac{\hat{\sigma}_{i}}{\hat{\sigma}_{m}} \\\\
\hat{\beta}_{i} = w_{i} \hat{\beta}_{i}^{TS} + (1 - w_{i}) \beta^{XS}
\end{aligned}
$$
- TS: beta estimated for each stock using its time series of returns
- XS: the cross-sectional mean beta
- shrinkage factor $wi = 0.6$ and cross-sectional mean $\beta^{XS} = 1$

### 3. Formation Date
### 4. Calculate BAC, BAV

**BAC**
- vol rank
  - stocks are ranked based on the volatility at the end of the previous month 
  - The ranked stocks are assigned to one of five quintiles

- corr rank
  - Within each quintile, stocks are ranked based on the correlation at the end of the previous month 
  - assigned to one of two portfolios: low correlation and high correlation
  - $z^{q}$ is the correlation ranks within each volatility quantile, q = 1, 2, 3, 4, 5
  - $\bar{z^{q}}$ is the average rank in each quantile

- rank weighting
  - $w_{H}^{q} = k^{q} (z^{q} - \bar{z^{q}})^{+}$
  - $w_{L}^{q} = k^{q} (z^{q} - \bar{z^{q}})^{-}$
  - $k^{q}$ is a normalizing constant, $k^{q} = 2/1^{'}_{n(q)} |z^{q} - \bar{z^{q}}|$

- portfolio return  
$$
\begin{aligned}
r^{L, q}_{t + 1} = r^{q^{'}}_{t + 1} w^{q}_{L} \\\\
r^{H, q}_{t + 1} = r^{q^{'}}_{t + 1} w^{q}_{H}
\end{aligned}
$$

- beta scaling  
$$
\begin{aligned}
\beta^{L,q}_{t} = \beta^{q^{'}}_{t} w^{q}_{L} \\\\
\beta^{H,q}_{t} = \beta^{q^{'}}_{t} w^{q}_{H} \\\\
r^{BAC(q)}_{t + 1} = \frac{1}{\beta^{L,q}_{t}} (r^{L,q}_{t + 1} - r^{f}) - \frac{1}{\beta^{H,q}_{t}} (r^{H,q}_{t + 1} - r^{f}) \\\\
r^{BAC}_{t + 1} = \frac{1}{5} \sum^{5}_{q=1} r^{BAC(q)}_{t + 1}
\end{aligned}
$$

**BAV**
- BAV is constructed similarly to BAC, only stocks are first sorted into quintiles based on correlation instead of volatility

## Result

### Cumulative Return
![cum_result](figure/cumulative_ret.png)

### Factor Regression
![bac_result](figure/BAC_table.png)
![bav_result](figure/BAV_table.png)

## Reference
Cliff Asness, Andrea Frazzini, Niels Joachim Gormsenb, Lasse Heje Pedersen, Betting against correlation: Testing theories of the low-risk effect, Journal of Financial Economics 135 (2020) 629-652