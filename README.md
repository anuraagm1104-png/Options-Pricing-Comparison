# Options-Pricing-Comparison

Summary: Pricing European Options and computing the five Greeks (δ, 𝒱, ρ, γ, θ) using Binomial Method, Monte Carlo, Crank-Nicolson Finite Difference methods and comparing it against Black-Scholes benchmark. The project examines how close each numerical method gets. It also includes put-call parity checks and a short implied-volatility extension. 

Parameters:
S = K = 100, T = 1 year, r = 5%, sigma = 20%. European options with no dividends. Monte Carlo uses 1M antithetic paths, binomial tree uses 1k steps, Crank-Nicolson uses 400x400 grid. 

### Prices

| Option Type | Black-Scholes | Monte Carlo (95% CI) | Tree | Crank-Nicolson |
| :--- | :---: | :---: | :---: | :---: |
| **Call** | 10.4505 | 10.4284 (10.4080–10.4488) | 10.4485 | 10.4500 |
| **Put** | 5.5735 | 5.5576 (5.5446–5.5705) | 5.5715 | 5.5729 |

All four methods agree to within about 3 cents. The Monte Carlo interval narrowly misses the exact price. Over 2,000 independent runs the interval contained the exact price 94.8% of the time.
 
### Greek Table (Call)

| Greek | Black-Scholes | Monte Carlo | Tree | Crank-Nicolson |
| :--- | :---: | :---: | :---: | :---: |
| **$\delta$** | 0.6368 | 0.6368 | 0.6396 | 0.6368 |
| **$\gamma$** | 0.0187 | 0.0185 | 0.0187 | 0.0187 |
| **$\mathcal{V}$** (per 1.00 vol) | 37.52 | 37.39 | 37.51 | 37.51 |
| **$\Theta$** (per year) | -6.414 | -6.402 | -6.417 | -6.414 |
| **$\rho$** (per 1.00 rate) | 53.232 | 53.252 | 53.231 | 53.233 |


### Greek Table (Put)

| Greek | Black-Scholes | Monte Carlo | Tree | Crank-Nicolson |
| :--- | :---: | :---: | :---: | :---: |
| **$\delta$** | -0.3631 | -0.3630 | -0.3632 | -0.3631 |
| **$\gamma$** | 0.0187 | 0.0186 | 0.0187 | 0.0187 |
| **$\mathcal{V}$** (per 1.00 vol) | 37.524 | 37.4721 | 37.5115 | 37.5181 |
| **$\Theta$** (per year) | -1.6578 | -1.6537 | -1.6607 | -1.6582 |
| **$\rho$** (per 1.00 rate) | -41.8904 | -41.8699 | -41.8917 | -41.8899 |


### Convergence: Error Shrinkage

| Method | Price Error Slope | Greeks Slope |
| :--- | :---: | :---: |
| **Monte Carlo** | -0.54 | $\sim -0.5$ |
| **Binomial Tree** | -1.00 | $\sim -0.9$ to $-1.2$ |
| **Crank-Nicolson** | -1.99 | $\sim -2$ ($\mathcal{V} \sim -1.5$) |


 


