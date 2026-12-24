# PMF & PDF Assignment — Bernoulli Distribution

This repository contains the solutions and Python implementations for the **Bernoulli Distribution** assignment covering real-world probability problems, analytical derivations, simulations, and visualizations.

## Overview

The notebook is organized into two main parts:
1. **Theoretical & Analytical Problems (Questions 7–15):** Step-by-step derivations of Probability Mass Functions (PMF), mean, variance, and standard deviation across domains like Healthcare, E-commerce, Education, and Machine Learning, plus advanced parameter-solving exercises.
2. **Python Implementations & Visualizations (Questions 16–20):** Random sampling, trial simulation, exact PMF computation using SciPy, and comparative bar plots using Matplotlib.

## Contents

### Analytical Problems
| Question | Topic / Domain | Key Task | Final Answer |
| :--- | :--- | :--- | :--- |
| **Q7** | Healthcare | Mean and variance for recovery ($p = 0.9$) | Mean = `0.9`, Variance = `0.09` |
| **Q8** | E-commerce | Probability of not clicking an ad ($p = 0.35$) | `0.65` |
| **Q9** | Education | Wrong answer probability and variance ($p = 0.7$) | $q = 0.3$, Variance = `0.21` |
| **Q10** | Machine Learning | Spam email $P(X=1)$, $P(X=0)$, mean, and variance ($p = 0.65$) | `0.65`, `0.35`, Mean = `0.65`, Variance = `0.2275` |
| **Q11** | Advanced | Find $p$ given variance $= 0.21$ | $p = 0.3$ or $p = 0.7$ |
| **Q12** | Advanced | Variance and standard deviation given mean $= 0.6$ | Variance = `0.24`, Std Dev $\approx$ `0.4899` |
| **Q13** | Advanced | Distribution table and mean given failure $q = 0.25$ | $P(0)=0.25, P(1)=0.75$, Mean = `0.75` |
| **Q14** | Advanced | Server failure distribution ($p = 0.20$), mean, and variance | $P(0)=0.80, P(1)=0.20$, Mean = `0.20`, Variance = `0.16` |
| **Q15** | Advanced | Success and failure probabilities given mean $= 0.8$ | $p = 0.8$, $q = 0.2$ |

### Coding & Visualization Exercises
- **Q16:** Generate a single Bernoulli random variable ($n=1, p=0.7$) using `numpy.random.binomial`.
- **Q17:** Simulate 100 Bernoulli trials ($p=0.7$) and count the total number of successes (recorded run yielded `65` successes).
- **Q18:** Calculate exact PMF values $P(X=0) = 0.60$ and $P(X=1) = 0.40$ for $p=0.4$ using `scipy.stats.bernoulli.pmf`.
- **Q19:** Visualize the PMF of a Bernoulli distribution ($p=0.6$) with a labeled Matplotlib bar chart.
- **Q20:** Create a side-by-side bar chart comparing two Bernoulli distributions ($p=0.3$ vs. $p=0.8$).

## Key Formulas

For a Bernoulli random variable $X \sim \text{Bernoulli}(p)$:
- **Probability Mass Function (PMF):** $P(X = 1) = p$, $P(X = 0) = q = 1 - p$
- **Mean:** $\mu = p$
- **Variance:** $\sigma^2 = p(1 - p)$
- **Standard Deviation:** $\sigma = \sqrt{p(1 - p)}$

## Requirements & Setup

To run the notebook locally, you need Python 3.x (developed on Python 3.13) with the following libraries:
- `numpy`
- `scipy`
- `matplotlib`

Install the dependencies via pip:
```bash
pip install numpy scipy matplotlib
