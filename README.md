# Black–Scholes vs Monte Carlo Option Pricing (Error Scaling)

This project is a small Python sandbox that compares the **closed-form Black–Scholes price** of a European call option to a **Monte Carlo simulation price**, and shows how the **pricing error scales** as you increase the number of simulated paths.

The script produces a convergence table (`df_convergence`) with:
- Number of Monte Carlo paths `N`
- Monte Carlo price `MC_price`
- Absolute error vs. Black–Scholes `Error`

# Overview

Monte Carlo methods are flexible but noisy. Black–Scholes is exact (for European options) but only applies in specific settings.  
This project shows:

How Monte Carlo pricing is implemented  
How it converges toward the Black–Scholes price  
That the error decreases roughly like **1 / √N**

The end result is a pandas table (`df_convergence`) that tracks:

- `N` — number of Monte Carlo paths
- `MC_price` — simulated option price
- `Error` — absolute difference from Black–Scholes

# Methodology

## Black–Scholes Pricing

The Black–Scholes model provides a **closed-form, analytical price** for European call and put options. It is built on assumptions such as no arbitrage, continuous trading, constant volatility, a constant risk-free rate, and a stock price that follows geometric Brownian motion.

Within this framework, the option payoff can be **perfectly replicated** by continuously adjusting a portfolio of the underlying asset and a risk-free bond. Because this replicating strategy eliminates risk, the option must have a **single, exact value** equal to the cost of maintaining that hedge. The Black–Scholes formula expresses that value in terms of:

- Current stock price  
- Strike price  
- Time to maturity  
- Volatility  
- Risk-free interest rate  

Once these parameters are set, the model outputs a **deterministic price** with no randomness or simulation involved. In this project, that price serves as the **theoretical benchmark** against which Monte Carlo estimates are measured.

## Monte Carlo Pricing

Monte Carlo pricing approaches the problem from a simulation perspective. Instead of solving for the option price analytically, it **models many possible future outcomes** for the underlying asset. Each simulated path is generated under the risk-neutral assumption that the stock evolves randomly according to geometric Brownian motion.

For each path, the terminal stock price at maturity determines the option’s payoff. By:

1. Simulating a large number of possible outcomes  
2. Calculating the payoff for each outcome  
3. Discounting those payoffs back to the present  
4. Averaging them  

Monte Carlo produces an **estimate** of the option’s fair value.

Because the method relies on randomness, the result is not exact—there is inherent statistical error. That error shrinks at a rate proportional to:

**1 / sqrt(N)**

where \( N \) is the number of simulated paths. This means accuracy improves as simulations increase, but only gradually. In this project, Monte Carlo is applied to a simple European option specifically so its estimates can be compared directly to the “true” Black–Scholes value, illustrating how the estimate converges as \( N \) grows.

# Results

The project produces a convergence plot showing how the Monte Carlo estimate approaches the Black–Scholes price as the number of simulated paths increases. Each point on the graph represents a Monte Carlo price computed with a different value of **N**, the number of simulated paths.

## Key Observations

- **Monte Carlo prices fluctuate** noticeably for small N due to high variance.
- As N increases, the estimates **stabilize and cluster** around the Black–Scholes benchmark.
- The **absolute error decreases consistently** as N grows, reflecting improved accuracy.
- The convergence is **slow and nonlinear**—large reductions in error require large increases in N.

## Error Behavior

The graph highlights a fundamental property of Monte Carlo methods:

> Accuracy improves at a rate proportional to **1 / sqrt(N)**.

This means:
- Doubling the number of simulations does **not** halve the error.
- Achieving significantly higher precision requires **rapidly increasing** the number of paths.
- Black–Scholes provides a useful “ground truth” that the Monte Carlo estimates gradually approach.

  <img width="702" height="375" alt="image" src="https://github.com/user-attachments/assets/e28a8637-a852-4b54-9f01-1f48be87e6b9" />


# Interpretation

Overall, the results confirm that:
- Monte Carlo is **unbiased but noisy**, especially for small sample sizes.
- The method **does converge** to the theoretical Black–Scholes price.
- Monte Carlo is reliable, but **computationally expensive** for high-accuracy pricing.

This experiment visually demonstrates why Monte Carlo is powerful for complex derivatives, but also why closed-form solutions like Black–Scholes are preferred when available.
