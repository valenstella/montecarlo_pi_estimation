# Monte Carlo Pi Estimation

## Objective

This project uses a Monte Carlo simulation to estimate the value of π and investigate the statistical convergence behavior of Monte Carlo methods.

While estimating π is a classic example, the primary goal of this project is to explore concepts that are fundamental to scientific computing and particle transport simulations, including random sampling, uncertainty, convergence, and statistical error analysis.

---

## Background

Consider a quarter circle of radius 1 inscribed inside a unit square.

The area ratio between the quarter circle and the square is:

\[
\frac{\pi r^2 / 4}{r^2}
=
\frac{\pi}{4}
\]

For \(r = 1\):

\[
\frac{\text{Area of Quarter Circle}}{\text{Area of Square}}
=
\frac{\pi}{4}
\]

By randomly generating points inside the square and counting how many fall within the quarter circle, π can be estimated statistically.

---

## Methodology

## Random Point Distribution

The Monte Carlo method estimates π by generating random points inside a unit square and determining whether they fall within a quarter circle.

![Random Points](random_points.png)

Random points \((x,y)\) are generated inside a unit square:

\[
0 \le x \le 1
\]

\[
0 \le y \le 1
\]

A point is considered inside the quarter circle when:

\[
x^2 + y^2 \le 1
\]

The value of π is then estimated using:

\[
\pi \approx 4 \times
\frac{\text{Points Inside Circle}}
{\text{Total Points}}
\]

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

The simulation is repeated using different sample sizes:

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

The estimation error is evaluated as:

\[
Error =
|\pi_{estimated} - \pi|
\]

### 5. Statistical Analysis

For each sample size:

- 100 independent Monte Carlo simulations are performed.
- The mean absolute error is calculated.
- The convergence behavior is analyzed.

## Statistical Distribution of Estimates

To evaluate the variability of the Monte Carlo method, 100 independent simulations were performed.

The resulting estimates form a statistical distribution centered around the true value of π.

![Histogram](histogram.png)

---

## Results

### Random Point Distribution

![Random Points](figures/random_points.png)

Points inside and outside the quarter circle are visualized to illustrate the geometric basis of the Monte Carlo method.

---

### Monte Carlo Convergence

![Convergence](figures/convergence.png)

As the number of samples increases, the estimation error decreases.

The convergence behavior follows a power-law relationship:

\[
Error = aN^{-b}
\]

where:

- \(N\) = number of samples
- \(a\) and \(b\) are fitted parameters

---

## Convergence Analysis

A log-log regression was performed on the simulation results.

The fitted model was:

\[
Error = 1.3103 \cdot N^{-0.5015}
\]

Goodness of fit:

\[
R^2 = 0.9901
\]

The fitted exponent differs from the theoretical Monte Carlo convergence rate by only:

\[
|0.5015 - 0.5000|
=
0.0015
\]

This result demonstrates excellent agreement with the theoretical convergence law:

\[
Error \propto N^{-1/2}
\]


![Convergence](convergence.png)

---

## Statistical Interpretation

The simulation confirms one of the fundamental properties of Monte Carlo methods:

\[
Error \sim \frac{1}{\sqrt{N}}
\]

This means that reducing the statistical error becomes increasingly expensive:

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

This project provides a simple demonstration of the statistical principles underlying those advanced applications.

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
- Obtained an experimental convergence exponent of 0.5015.
- Confirmed excellent agreement with the theoretical \(N^{-1/2}\) convergence law.

---

## Future Improvements

Potential extensions include:

- Importance sampling techniques
- Variance reduction methods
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