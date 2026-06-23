# Monte Carlo Pi Estimation

![Convergence](convergence.png)

## Objective

This project uses a Monte Carlo simulation to estimate the value of π and investigate the statistical convergence behavior of Monte Carlo methods.

Beyond estimating π, the project explores concepts fundamental to scientific computing and particle transport simulations, including random sampling, uncertainty quantification, convergence analysis, and statistical error evaluation.

---

## Background

Consider a quarter circle of radius 1 inscribed inside a unit square.

The area ratio between the quarter circle and the square is:

**π / 4**

By randomly generating points inside the square and counting how many fall within the quarter circle, π can be estimated statistically.

---

## Methodology

Random points `(x, y)` are generated inside a unit square:

- `0 ≤ x ≤ 1`
- `0 ≤ y ≤ 1`

A point is considered inside the quarter circle when:

```text
x² + y² ≤ 1
```

The value of π is estimated as:

```text
π ≈ 4 × (Points Inside Circle / Total Points)
```

---

## Tools

- Python
- NumPy
- Matplotlib
- SciPy

---

## Simulation Workflow

### 1. Random Sampling

Random points are generated inside the unit square.

### 2. Point Classification

Each point is classified as:

- Inside the quarter circle
- Outside the quarter circle

### 3. Pi Estimation

The fraction of points inside the circle is used to estimate π.

### 4. Convergence Analysis

The simulation is repeated using the following sample sizes:

```text
100
300
500
1000
3000
5000
10000
30000
50000
100000
```

The estimation error is defined as:

```text
Error = |π_estimated − π|
```

### 5. Statistical Analysis

For each sample size:

- 100 independent Monte Carlo simulations are performed.
- The mean absolute error is calculated.
- Convergence behavior is analyzed.

---

## Statistical Distribution of Estimates

To evaluate statistical variability, 100 independent simulations were performed.

The resulting estimates form a distribution centered around the true value of π.

![Histogram](histogram.png)

---

## Random Point Distribution

Points inside and outside the quarter circle are visualized below.

![Random Points](random_points.png)

This figure illustrates the geometric basis of the Monte Carlo method.

---

## Monte Carlo Convergence

The mean absolute error decreases as the number of samples increases.

![Convergence](convergence.png)

The convergence behavior follows a power-law relationship:

```text
Error = a · N^(-b)
```

where:

- `N` = number of samples
- `a` and `b` = fitted parameters

---

## Convergence Analysis

A log-log regression was performed on the simulation results.

### Fitted Model

```text
Error = 1.3103 · N^(-0.5015)
```

### Goodness of Fit

```text
R² = 0.9901
```

The fitted exponent differs from the theoretical Monte Carlo convergence rate by only:

```text
|0.5015 − 0.5000| = 0.0015
```

This result demonstrates excellent agreement with the theoretical convergence law:

```text
Error ∝ N^(-1/2)
```

---

## Statistical Interpretation

The simulation confirms one of the fundamental properties of Monte Carlo methods:

```text
Error ∝ 1/√N
```

This means that reducing statistical error becomes increasingly expensive:

| Desired Error Reduction | Additional Samples Required |
|-------------------------|----------------------------|
| 2× smaller error | 4× more samples |
| 3× smaller error | 9× more samples |
| 10× smaller error | 100× more samples |

This behavior is characteristic of Monte Carlo simulations and is widely encountered in particle transport and reactor physics calculations.

---

## Engineering Relevance

Monte Carlo methods are extensively used in:

- Reactor physics
- Neutron transport simulations
- Radiation shielding calculations
- OpenMC simulations
- MCNP simulations
- Uncertainty quantification
- Statistical modeling

This project provides a simple demonstration of the statistical principles underlying these advanced applications.

---

## Skills Demonstrated

- Monte Carlo simulation
- Random sampling techniques
- Statistical analysis
- Convergence studies
- Power-law fitting
- Log-log regression
- Scientific visualization
- Numerical computing with Python
- Data analysis
- Git and GitHub workflow

---

## Key Findings

- Successfully estimated π using Monte Carlo sampling.
- Performed 100 independent simulations for each sample size.
- Quantified statistical uncertainty.
- Verified Monte Carlo convergence behavior.
- Obtained an experimental convergence exponent of **0.5015**.
- Confirmed excellent agreement with the theoretical **N^(-1/2)** convergence law.
- Achieved **R² = 0.9901** in the convergence fit.

---

## Future Improvements

Potential extensions include:

- Importance sampling
- Variance reduction techniques
- Higher-dimensional Monte Carlo integration
- Confidence interval estimation
- Parallel Monte Carlo simulations
- Particle transport applications
- Neutron random walk simulations

---

## References

- NumPy Documentation
- SciPy Documentation
- Monte Carlo Method Theory
- OpenMC Documentation
- MCNP User Manual