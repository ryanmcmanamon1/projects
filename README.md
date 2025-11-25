# Black–Scholes vs Monte Carlo Option Pricing (Error Scaling)

This project is a small Python sandbox that compares the **closed-form Black–Scholes price** of a European call option to a **Monte Carlo simulation price**, and shows how the **pricing error scales** as you increase the number of simulated paths.

The script produces a convergence table (`df_convergence`) with:
- Number of Monte Carlo paths `N`
- Monte Carlo price `MC_price`
- Absolute error vs. Black–Scholes `Error`

---

## Methodology

### Black–Scholes Pricing

For a European call and put, the script uses the standard Black–Scholes formulas:

- `black_scholes_call(S0, K, T, r, sigma)`
- `black_scholes_put(S0, K, T, r, sigma)`

It also implements **vega** to show sensitivity to volatility:

- `bs_vega(S0, K, T, r, sigma)`

The helper functions:

- `normal_pdf(x)` — standard normal density
- `normal_cdf(x)` — standard normal CDF using `math.erf`

### Monte Carlo Pricing

Monte Carlo pricing is done under the **risk-neutral measure** using geometric Brownian motion:

```python
ST = S0 * np.exp((r - 0.5 * sigma**2) * T + sigma * np.sqrt(T) * Z)
