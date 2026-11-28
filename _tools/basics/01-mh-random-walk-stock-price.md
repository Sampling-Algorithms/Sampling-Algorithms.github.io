---
title: "Metropolis Hastings"
description: "A notebook tutorial on Bayesian financial modelling with random-walk Metropolis-Hastings."
order: 1
icon: "📈"
---

<div class="notebook-links" aria-label="Notebook links">
  <a class="notebook-link" href="https://github.com/Sampling-Algorithms/Sampling-Algorithms.github.io/raw/refs/heads/main/_notebooks/MH_random_walk_stock_price.ipynb" download target="_blank" rel="noopener">Download notebook (.ipynb)</a>
  <a class="notebook-link" href="https://colab.research.google.com/github/Sampling-Algorithms/Sampling-Algorithms.github.io/blob/main/_notebooks/MH_random_walk_stock_price.ipynb" target="_blank" rel="noopener">Open in Google Colab</a>
</div>

## **Application of Random-Walk Metropolis–Hastings to Financial Modelling**
In this notebook, we illustrates how Metropolis-Hastings (MH) algorithm can be used to estimate unknown parameters of a financial model and quantify uncertainty about future stock prices. 

The ojectives is to explain each part of the methodology, beginning with the financial problem of interest and progressing through Bayesian modelling, the MH algorithm, numerical simulation and interpretation of the results.

### **Modelling financial stock price with random walk**
Suppose an investor observes the daily price of a stock over one year. The investor would like to understand how the stock behaves and estimates its future performance. 

This are the questions we would like to anwser:
* What is the average daily return of the stock?
* How much do stock returns flutuate from one day to another?
* What can we say about the possible future values of the stock?

Anwsering these questions require constructing the mathematical model that describes how stock price evolve. Random walk is one possibility that is exploited in this notebook.

#### **Random-walk model**
Let $S_t$ denote the price of a stock at time $t$. A common way to model stock prices is through a geometric random walk
\begin{equation}
S_t = S_{t-1}\exp(\mu + \sigma \epsilon_t),
\end{equation}
where:
* $S_{t-1}$ is the stock price on the previous day.
* $\mu$ represents the expected daily logarithmic return, also called the drift.
* $\sigma>0$ represents the volatility of daily logarithmic returns.
* $\varepsilon_t\sim\mathcal N(0,1)$ is an independent Gaussian random variable representing an unpredictable financial shock.

```python
import numpy as np 
import torch
import math 
import matplotlib.pyplot as plt
```

Example of stock price, $S_0=100$ is the initial worth. For a long period of time, let say $T$ with $N$ timestep, the stock price simulation is 
\begin{equation}
S_t = S_0 \exp(\mu t/dt + \sigma (\sum_{t=0}^{t/dt}\epsilon_t))
\end{equation}

```python
mu = 0.0002
sigma=0.0125
T = 1.0
dt = 0.01

def generate_stock_price(S0, mu, sigma, T, dt):
    N = int(T/dt)  # Number of time steps
    t = np.linspace(0, T, N)  # Time vector
    W = np.random.standard_normal(size=N)  # Brownian motion
    W = np.cumsum(W)*np.sqrt(dt)  # Cumulative sum to simulate Brownian motion
    X = mu * t/dt + sigma * W  
    S = S0 * np.exp(X)  # Stock price simulation
    return S

stock_prices = []
for i in range(100):
    stock_price = generate_stock_price(100, mu, sigma, T, dt)
    stock_prices.append(stock_price)  
stack_array = np.stack(stock_prices, axis=0)  # Stack the stock prices into a single array
mean_stock_price = np.mean(stack_array, axis=0)  # Calculate the mean stock price across simulations
# Plotting the stock prices
plt.figure(figsize=(10, 6))
for stock_price in stock_prices:
    plt.plot(stock_price)
plt.plot(mean_stock_price, color='black', linewidth=2, label='Mean Stock Price')
plt.title('Simulated Stock Price using Geometric Brownian Motion')
plt.xlabel('Time Steps')
plt.ylabel('Stock Price')
plt.legend()
plt.grid()
plt.show()
```

<figure class="notebook-figure">
  <img src="{{ '/assets/images/notebooks/mh-random-walk-cell-05.png' | relative_url }}" alt="Saved plot output from notebook code cell 5" loading="lazy">
  <figcaption>Saved plot output from notebook code cell 5.</figcaption>
</figure>

It can seen from the plot that, even though $\mu>0$, the stock prices can increase or decrease because of the random market fluctuations. 

### **From stock prices to daily returns**
Instead of modelling stock prices directly, it is often convenient to work with logarithmic returns, defined as
\[
r_t=\log\left(\frac{S_t}{S_{t-1}}\right).
\]

Substituting the geometric random-walk model gives
\[
\begin{aligned}
r_t
&=\log\left(
\frac{S_{t-1}\exp(\mu+\sigma\varepsilon_t)}
{S_{t-1}}
\right)\\
&=\mu+\sigma\varepsilon_t.
\end{aligned}
\]

Since $\varepsilon_t\sim\mathcal N(0,1)$, we obtain
\begin{equation}
r_t\mid\mu,\sigma\sim\mathcal N(\mu,\sigma^2).
\end{equation}

This is important because it allows us to express the probability of observing a particular daily return as a function of the unknown parameters $\mu$ and $\sigma$.
We now have a statistical model that can be used to estimate these parameters from observed data.

```python
# simulate daily returns
daily_returns = []
for stock_price in stock_prices:
    returns = np.diff(stock_price) / stock_price[:-1]  # Calculate daily returns
    daily_returns.append(returns)

# Plotting the daily returns
plt.figure(figsize=(10, 6))
for returns in daily_returns:
    plt.plot(returns)
plt.title('Daily Returns of Simulated Stock Prices')
plt.xlabel('Time Steps')
plt.ylabel('Daily Returns')
plt.grid()
plt.show()
```

<figure class="notebook-figure">
  <img src="{{ '/assets/images/notebooks/mh-random-walk-cell-07.png' | relative_url }}" alt="Saved plot output from notebook code cell 7" loading="lazy">
  <figcaption>Saved plot output from notebook code cell 7.</figcaption>
</figure>

```python
# histogram of daily returns
plt.figure(figsize=(10, 6))
plt.hist(daily_returns[-1], bins=50, alpha=0.5, density=True)
plt.title('Histogram of Daily Returns')
plt.xlabel('Daily Returns')
plt.ylabel('Density')
plt.grid()
plt.show()
```

<figure class="notebook-figure">
  <img src="{{ '/assets/images/notebooks/mh-random-walk-cell-08.png' | relative_url }}" alt="Saved plot output from notebook code cell 8" loading="lazy">
  <figcaption>Saved plot output from notebook code cell 8.</figcaption>
</figure>

## **Bayesian estimation of the financial parameters**
### **Why do we need Bayesian inference?**
In the previous section, we assumed that the values of $\mu$ and $\sigma$ were known. However, in practical financial applications, these parameters are unknown and must be estimated from historical observations.

Let
\begin{equation}
\mathcal D=\{r_1,r_2,\ldots,r_T\}
\end{equation}

denote the observed daily logarithmic returns over $T$ trading days.

Our objective is to estimate
\begin{equation}
\theta=(\mu,\sigma).
\end{equation}

A classical approach would be to compute a single estimate of each parameter. For example, the maximum-likelihood estimate (MLE) of the drift is
\begin{equation}
\widehat{\mu}_{\mathrm{MLE}}
=\frac1T\sum_{t=1}^{T}r_t.
\end{equation}

However, a single estimate does not fully describe how `uncertain` we are about the true parameter values.

Bayesian inference addresses this limitation by treating the unknown parameters as `random variables` and constructing a probability distribution describing their `uncertainty` after observing the data. This distribution is called the posterior distribution.

### **Constructing the likelihood**
Under the assumption that daily logarithmic returns are conditionally independent given $\mu$ and $\sigma$, their joint probability density is
\begin{equation}
p(\mathcal D\mid\mu,\sigma)
=\prod_{t=1}^{T}p(r_t\mid\mu,\sigma).
\end{equation}

We recall that the logarithmic returns is defined as
\begin{equation}
r_t\mid\mu,\sigma\sim\mathcal N(\mu,\sigma^2),
\end{equation}

the likelihood becomes
\begin{equation}
p(\mathcal D\mid\mu,\sigma) = \prod_{t=1}^{T}
\frac{1}{\sqrt{2\pi\sigma^2}}
\exp\left(-\frac{(r_t-\mu)^2}{2\sigma^2}\right).
\end{equation}

The likelihood measures how compatible the observed financial returns are with a particular choice of $\mu$ and $\sigma$.

For instance, if most observed returns are close to zero, a proposed drift $\mu=0.10$ would be highly unlikely under a model with small daily volatility.

Conversely, parameter values that explain the observed returns well will tend to have a larger likelihood.

For numerical stability, it is convenient to work with the log-likelihood:
\begin{equation}
\log p(\mathcal D\mid\mu,\sigma) = -T\log\sigma
-\frac{T}{2}\log(2\pi)
-\frac{1}{2\sigma^2}
\sum_{t=1}^{T}(r_t-\mu)^2.
\end{equation}

This avoids evaluating products of many small probabilities, which can cause numerical underflow.

```python
# implement the log-likelihood of the daily returns.
# We work in log space: multiplying ~1000 densities directly overflows/underflows to inf/0 (-> nan).
def log_likelihood(returns, mu, sigma):
    n = len(returns)
    return -n * np.log(sigma) - 0.5 * n * np.log(2 * np.pi) - np.sum((returns - mu)**2) / (2 * sigma**2)
```

## **Choosing prior distributions**
Bayesian inference requires us to specify prior distributions that represent our believes about the unknown parameters before observing the data. For the drift, we choose
\begin{equation}
\mu\sim\mathcal N(0,0.01^2).
\end{equation}

This prior is centred at zero, reflecting the assumption that daily logarithmic returns are likely to be relatively small. For volatility, we must ensure that $\sigma>0$. To achieve this, we introduce the transformation
\begin{equation}
\eta=\log\sigma,
\qquad
\sigma=\exp(\eta).
\end{equation}

We then assign a Gaussian prior to $\eta$:
\begin{equation}
\eta\sim\mathcal N(\log(0.015),0.5^2).
\end{equation}

Since $\sigma=\exp(\eta)$, the volatility automatically remains positive. This transformation also makes it easier to construct Gaussian random-walk proposals, because the algorithm can explore the entire real line for $\eta$ without proposing invalid negative volatility values.

```python
# implement the log prior densities for mu and sigma
def log_prior_mu(mu):
    # mu ~ N(0, 0.01^2)
    return -0.5 * np.log(2 * np.pi * 0.05**2) - mu**2 / (2 * 0.05**2)

def log_prior_sigma(sigma):
    eta = np.log(sigma)
    return -0.5 * np.log(2 * np.pi * 0.5**2) - (eta - np.log(0.015))**2 / (2 * 0.5**2) - np.log(sigma)


# let plot the prior density for mu and sigma
mu_values = np.linspace(-0.04, 0.04, 400)
sigma_values = np.linspace(0.001, 0.06, 400)

fig, axes = plt.subplots(1, 2, figsize=(14, 5))
axes[0].plot(mu_values, np.exp(log_prior_mu(mu_values)))
axes[0].set_title(r'Prior density for $\mu$')
axes[0].set_xlabel(r'$\mu$')
axes[0].set_ylabel('Density')
axes[0].grid()

axes[1].plot(sigma_values, np.exp(log_prior_sigma(sigma_values)))
axes[1].set_title(r'Prior density for $\sigma$')
axes[1].set_xlabel(r'$\sigma$')
axes[1].set_ylabel('Density')
axes[1].grid()

plt.tight_layout()
plt.show()
```

<figure class="notebook-figure">
  <img src="{{ '/assets/images/notebooks/mh-random-walk-cell-13.png' | relative_url }}" alt="Saved plot output from notebook code cell 13" loading="lazy">
  <figcaption>Saved plot output from notebook code cell 13.</figcaption>
</figure>

### **Constructing the posterior distribution**
Bayes' theorem gives
\begin{equation}
p(\mu,\eta\mid\mathcal D)=\frac{
p(\mathcal D\mid\mu,e^\eta)p(\mu)p(\eta)}{p(\mathcal D)}.
\end{equation}

The denominator is the marginal likelihood:
\begin{equation}
p(\mathcal D)=\int_{\mathbb R^2}
p(\mathcal D\mid\mu,e^\eta)
p(\mu)p(\eta)
\,d\mu\,d\eta.
\end{equation}

Evaluating this integral may be difficult, particularly for more complicated financial models.

Fortunately, Metropolis–Hastings does not require us to compute this normalisation constant.

Indeed,
\begin{equation}
p(\mu,\eta\mid\mathcal D)
\propto p(\mathcal D\mid\mu,e^\eta)p(\mu)p(\eta).
\end{equation}

The algorithm only needs to evaluate the posterior density up to a multiplicative constant.

Our objective is therefore to generate samples
\begin{equation}
\theta^{(1)},\theta^{(2)},\ldots,\theta^{(N)}
\end{equation}

that approximately follow the posterior distribution, where
\begin{equation}
\theta^{(k)}=(\mu^{(k)},\eta^{(k)}).
\end{equation}

```python
# implement the (unnormalised) log posterior: log p(D | mu, sigma) + log p(mu) + log p(sigma)
def log_posterior(returns, mu, sigma):
    return log_likelihood(returns, mu, sigma) + log_prior_mu(mu) + log_prior_sigma(sigma)

def normalise(grid, log_values):
    log_values = np.asarray(log_values)
    values = np.exp(log_values - log_values.max())
    return values / (values.sum() * (grid[1] - grid[0]))

returns = daily_returns[-1]
n = len(returns)
mu_hat, sigma_hat = returns.mean(), returns.std()   # fix the other parameter at its MLE
mu_grid = np.linspace(mu_hat - 6 * sigma_hat / np.sqrt(n), mu_hat + 6 * sigma_hat / np.sqrt(n), 500)
sigma_grid = np.linspace(sigma_hat * (1 - 6 / np.sqrt(2 * n)), sigma_hat * (1 + 6 / np.sqrt(2 * n)), 500)

curves_mu = {
    'Prior': [log_prior_mu(m) for m in mu_grid],
    'Likelihood': [log_likelihood(returns, m, sigma_hat) for m in mu_grid],
    'Posterior': [log_posterior(returns, m, sigma_hat) for m in mu_grid],
}
curves_sigma = {
    'Prior': [log_prior_sigma(s) for s in sigma_grid],
    'Likelihood': [log_likelihood(returns, mu_hat, s) for s in sigma_grid],
    'Posterior': [log_posterior(returns, mu_hat, s) for s in sigma_grid],
}
styles = {'Prior': '-', 'Likelihood': '--', 'Posterior': ':'}

# plot prior, likelihood and posterior in the same figure
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
for ax, grid, curves, name, fixed in [
    (axes[0], mu_grid, curves_mu, r'$\mu$', rf'$\sigma = {sigma_hat:.4f}$'),
    (axes[1], sigma_grid, curves_sigma, r'$\sigma$', rf'$\mu = {mu_hat:.5f}$'),
]:
    for label, log_vals in curves.items():
        ax.plot(grid, normalise(grid, log_vals), styles[label], lw=2, label=label)
    ax.set_title(f'Prior, likelihood and posterior for {name} ({fixed} fixed)')
    ax.set_xlabel(name)
    ax.set_ylabel('Normalised density')
    ax.legend()
    ax.grid()

plt.tight_layout()
plt.show()
```

<figure class="notebook-figure">
  <img src="{{ '/assets/images/notebooks/mh-random-walk-cell-15.png' | relative_url }}" alt="Saved plot output from notebook code cell 15" loading="lazy">
  <figcaption>Saved plot output from notebook code cell 15.</figcaption>
</figure>

## **Applying the random-walk Metropolis–Hastings algorithm**
### **Why use Metropolis–Hastings?**
Although we have a mathematical expression for the posterior distribution, generating independent samples from it may not be straightforward. Metropolis–Hastings provides a way to sample from this distribution without computing its normalisation constant.

The main idea is simple: start from an initial estimate, propose a small random change, and decide whether to accept or reject that change according to the posterior density.

Repeating this procedure produces a Markov chain whose stationary distribution is the desired posterior, under the usual regularity conditions.

###  **Initialisation of the chain**
We start by selecting an initial state $\mu_0$ and $\sigma_0$.

```python
mu_0 = 0
eta_0 = np.log(0.015)
```

### **Generating a proposal**
After initialising the chain and at iteration $k$ with current state $\theta_k$, the random walk MH algorithm proposes a new candidate state by adding a gaussian pertubation 
\begin{equation}
\theta^*  = \theta_k + \epsilon_k, \quad \epsilon_k \sim \mathcal{N}(0, \Sigma) \quad \Sigma =\begin{pmatrix}
0.001^2&0\\
0&0.08^2
\end{pmatrix} 
\end{equation}
which can be decompose as follows
\begin{equation}
\begin{cases}
\mu^*  = \mu_k + \epsilon_k, \quad \epsilon_k \sim \mathcal{N}(0, 0.001^2)\\
\eta^*  = \eta_k + \epsilon'_k, \quad \epsilon'_k \sim \mathcal{N}(0, 0.08^2).
\end{cases}
\end{equation}

```python
def state_candidate(mu_current, eta_current, proposal_sd_mu=0.001, proposal_sd_eta=0.08):
    eps1 = np.random.normal(0, proposal_sd_mu)
    eps2 = np.random.normal(0, proposal_sd_eta)
    return mu_current + eps1, eta_current + eps2
```

### **Computing the acceptance probability**
The MH acceptance probability is 
\begin{equation}
\alpha(\theta_k, \theta^*) = \min\left(1,\frac{p(\theta^\star\mid\mathcal D)q(\theta_k\mid\theta^\star)}{p(\theta_k\mid\mathcal D)q(\theta^\star\mid\theta_k)
}\right),
\end{equation}
is the target posterior distribution and $q$ is the proposal density. Because the Gaussian random-walk proposal is symmetric,
\begin{equation}
q(\theta^\star\mid\theta_k)=q(\theta_k\mid\theta^\star),
\end{equation}

the proposal terms cancel. Therefore,
\begin{equation}
\alpha(\theta_k,\theta^\star)=\min\left(1,\frac{p(\theta^\star\mid\mathcal D)}{p(\theta_k\mid\mathcal D)}\right).
\end{equation}

This expression has a simple interpretation.
* If the proposed state has a higher posterior density than the current state, the ratio is greater than one, so the proposal is always accepted.
* If the proposed state has a lower posterior density, the ratio is less than one, so the proposal is accepted with a probability between zero and one.

```python
def log_posterior_eta(returns, mu, eta):
    # target in (mu, eta) coordinates: log p(D | mu, e^eta) + log p(mu) + log p(eta).
    # log_posterior uses the prior density of sigma, so we add the Jacobian log|d sigma / d eta| = eta.
    return log_posterior(returns, mu, np.exp(eta)) + eta

def acceptance_probability(returns, mu_current, eta_current, mu_candidate, eta_candidate):
    log_post_current = log_posterior_eta(returns, mu_current, eta_current)
    log_post_candidate = log_posterior_eta(returns, mu_candidate, eta_candidate)
    # min in log space first, so np.exp never overflows
    return np.exp(min(0.0, log_post_candidate - log_post_current))
```

### **Accepting or rejecting proposal**
Once the acceptance probability is computed, we generate 
$$u_k\sim \mathcal {U}(0,1).$$
Then the state is 
\begin{equation}
\theta_{k+1}=\begin{cases}
\theta^\star,&u_k\leq\alpha(\theta_k,\theta^\star),\\
\theta_k,&\text{otherwise}.
\end{cases}
\end{equation}
Notice that a rejected proposal does not mean that the algorithm has failed. Rejections are a normal part of the method and are necessary to preserve the target posterior distribution.

```python
def next_state(returns, mu_current, eta_current):
    mu_candidate, eta_candidate = state_candidate(mu_current, eta_current)
    alpha = acceptance_probability(returns, mu_current, eta_current, mu_candidate, eta_candidate)
    u = np.random.rand()
    if u <= alpha:
        return mu_candidate, eta_candidate, True    # accept
    else:
        return mu_current, eta_current, False       # reject
```

### **Random walk MH  Algorithm**
Putting everything together, the random walk MH algorithm is summarised below.

$$
\begin{array}{l}
\hline
\textbf{Algorithm: Random-walk Metropolis-Hastings for } \theta=(\mu,\eta),\ \sigma=e^{\eta}\\
\hline
\textbf{Input: } \text{observed returns } \mathcal D=\{r_1,\ldots,r_T\},\ \text{initial state } \theta_0=(\mu_0,\eta_0),\\
\qquad\quad\ \text{proposal covariance } \Sigma=\operatorname{diag}(0.001^2,\,0.08^2),\ \text{number of iterations } N.\\
\textbf{Output: } \text{samples } \theta_1,\ldots,\theta_N \text{ approximately distributed as } p(\mu,\eta\mid\mathcal D).\\
\hline
1.\ \ \textbf{for } k=0,1,\ldots,N-1 \textbf{ do}\\
2.\ \ \qquad \text{Propose a candidate: } \theta^\star=\theta_k+\epsilon_k,\quad \epsilon_k\sim\mathcal N(0,\Sigma).\\
3.\ \ \qquad \text{Evaluate the unnormalised log posterior at } \theta_k \text{ and } \theta^\star:\\
\qquad\qquad\quad \log\tilde p(\theta\mid\mathcal D)=\log p(\mathcal D\mid\mu,e^{\eta})+\log p(\mu)+\log p(\eta).\\
4.\ \ \qquad \text{Compute the acceptance probability: } \alpha(\theta_k,\theta^\star)=\min\left(1,\ \exp\left[\log\tilde p(\theta^\star\mid\mathcal D)-\log\tilde p(\theta_k\mid\mathcal D)\right]\right).\\
5.\ \ \qquad \text{Draw } u_k\sim\mathcal U(0,1).\\
6.\ \ \qquad \textbf{if } u_k\le\alpha(\theta_k,\theta^\star) \textbf{ then } \theta_{k+1}=\theta^\star \quad \text{(accept)}\\
7.\ \ \qquad \textbf{else } \theta_{k+1}=\theta_k \quad \text{(reject)}\\
8.\ \ \textbf{end for}\\
9.\ \ \textbf{return } \{(\mu_k,\ \sigma_k=e^{\eta_k})\}_{k=1}^{N}.\\
\hline
\end{array}
$$

```python
def metropolis_hastings(returns, mu_0, eta_0, n_samples=10000):
    samples = np.zeros((n_samples, 2))   # columns: mu, sigma
    mu_k, eta_k = mu_0, eta_0
    n_accepted = 0

    for k in range(n_samples):
        mu_k, eta_k, accepted = next_state(returns, mu_k, eta_k)
        samples[k] = [mu_k, np.exp(eta_k)]   # store sigma = exp(eta)
        n_accepted += accepted

    acceptance_rate = n_accepted / n_samples
    return samples, acceptance_rate


samples, acceptance_rate = metropolis_hastings(returns, mu_0, eta_0, n_samples=100000)
print(f'Acceptance rate: {acceptance_rate:.2f}')
```

<div class="notebook-output-text">
  <strong>Saved output</strong>
  <pre>Acceptance rate: 0.12</pre>
</div>

### **Plot trace**

```python
# plot trace plots for mu and sigma
burn_in = 1000   # early samples while the chain moves from (mu_0, sigma_0) towards the posterior

fig, axes = plt.subplots(2, 1, figsize=(10, 8))
for ax, col, name in [(axes[0], 0, r'$\mu$'), (axes[1], 1, r'$\sigma$')]:
    ax.plot(samples[:, col], lw=0.8)
    ax.axvspan(0, burn_in, color='grey', alpha=0.2, label=f'burn-in ({burn_in} samples)')
    ax.set_title(f'Trace plot for {name}')
    ax.set_xlabel('Sample')
    ax.set_ylabel(name)
    ax.legend(loc='upper right')
    ax.grid()

plt.tight_layout()
plt.show()
```

<figure class="notebook-figure">
  <img src="{{ '/assets/images/notebooks/mh-random-walk-cell-27.png' | relative_url }}" alt="Saved plot output from notebook code cell 27" loading="lazy">
  <figcaption>Saved plot output from notebook code cell 27.</figcaption>
</figure>

```python
# posterior distribution (after burn-in), exact posterior, posterior mean and 95% credible interval for mu and sigma
mu_samples = samples[burn_in:, 0]
sigma_samples = samples[burn_in:, 1]

# exact marginal posteriors, computed on a 2D grid from log_posterior and summed over the other parameter
mu_grid = np.linspace(mu_samples.min(), mu_samples.max(), 200)
sigma_grid = np.linspace(sigma_samples.min(), sigma_samples.max(), 200)
log_post_grid = np.array([[log_posterior(returns, m, s) for s in sigma_grid] for m in mu_grid])
post_grid = np.exp(log_post_grid - log_post_grid.max())
mu_marginal = post_grid.sum(axis=1)
mu_marginal /= mu_marginal.sum() * (mu_grid[1] - mu_grid[0])
sigma_marginal = post_grid.sum(axis=0)
sigma_marginal /= sigma_marginal.sum() * (sigma_grid[1] - sigma_grid[0])

fig, axes = plt.subplots(2, 1, figsize=(10, 8))
for ax, s, grid, marginal, name in [
    (axes[0], mu_samples, mu_grid, mu_marginal, r'$\mu$'),
    (axes[1], sigma_samples, sigma_grid, sigma_marginal, r'$\sigma$'),
]:
    lo, hi = np.percentile(s, [2.5, 97.5])
    ax.hist(s, bins=60, density=True, alpha=0.6, label='MH samples')
    ax.plot(grid, marginal, color='green', lw=2, label='Exact posterior (grid)')
    ax.axvline(s.mean(), color='red', linestyle='--', lw=2, label=f'Posterior mean = {s.mean():.5f}')
    ax.axvline(lo, color='blue', linestyle='--', lw=2, label=f'95% credible interval [{lo:.5f}, {hi:.5f}]')
    ax.axvline(hi, color='blue', linestyle='--', lw=2)
    ax.set_title(f'Posterior distribution for {name}')
    ax.set_xlabel(name)
    ax.set_ylabel('Density')
    ax.legend(loc='upper right', fontsize=9)
    ax.grid()

plt.tight_layout()
plt.show()
```

<figure class="notebook-figure">
  <img src="{{ '/assets/images/notebooks/mh-random-walk-cell-28.png' | relative_url }}" alt="Saved plot output from notebook code cell 28" loading="lazy">
  <figcaption>Saved plot output from notebook code cell 28.</figcaption>
</figure>

```python

```

<style>
.notebook-links { display: flex; flex-wrap: wrap; gap: 0.75rem; margin: 0 0 1rem; }
.notebook-link { display: inline-block; padding: 0.65rem 1rem; border-radius: 0.45rem; background: var(--brand); color: #fff !important; text-decoration: none; font-weight: 700; }
.notebook-link:hover { filter: brightness(0.92); }
.notebook-source-note { color: var(--text-muted); font-size: 0.95rem; margin-bottom: 2rem; }
.notebook-figure { margin: 1.5rem 0 2rem; text-align: center; }
.notebook-figure img { display: block; max-width: 100%; height: auto; margin: 0 auto; border: 1px solid var(--border); border-radius: 0.5rem; background: #fff; }
.notebook-figure figcaption { margin-top: 0.5rem; color: var(--text-muted); font-size: 0.9rem; }
.notebook-output-text pre { overflow-x: auto; padding: 1rem; border-radius: 0.5rem; background: #f1f5f9; color: #1a2b3c; }
@media (max-width: 600px) { .notebook-links { flex-direction: column; align-items: stretch; } .notebook-link { text-align: center; } }
</style>