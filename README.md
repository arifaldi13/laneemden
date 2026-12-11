# Lane-Emden Equation Plotter

A small Python 3 script that numerically solves the **Lane-Emden equation** and plots the dimensionless density profile $\theta(\xi)$ of a self-gravitating polytropic sphere, such as a simple model of a star.

![Solutions of the Lane-Emden equation for n = 0 to 5](plot.png)

---

## Table of Contents

1. [Background](#1-background)
2. [Simplification of the Equation](#2-simplification-of-the-equation)
3. [Numerical Solution Approach](#3-numerical-solution-approach)
4. [Implementation in Python 3](#4-implementation-in-python-3)
5. [Installation and Usage](#5-installation-and-usage)
6. [Interpreting the Results](#6-interpreting-the-results)
7. [Limitations and Possible Improvements](#7-limitations-and-possible-improvements)
8. [References](#8-references)

---

## 1. Background

In astrophysics, a star can be approximated as a sphere of gas in **hydrostatic equilibrium**: at every point, the inward pull of gravity is balanced by the outward pressure gradient. If the pressure $P$ and density $\rho$ follow a **polytropic** relation

$$
P = K \rho^{1 + \frac{1}{n}},
$$

where $K$ is a constant and $n$ is the **polytropic index**, then combining hydrostatic equilibrium with Poisson's equation for gravity gives the Lane-Emden equation:

$$
\frac{1}{\xi^{2}} \frac{d}{d\xi} \left( \xi^{2} \frac{d\theta}{d\xi} \right) + \theta^{n} = 0
$$

where

| Symbol | Meaning |
|--------|---------|
| $\xi$  | Dimensionless radius, $r = \alpha \xi$ for a scale length $\alpha$ |
| $\theta$ | Dimensionless variable related to density, $\rho = \rho_c \theta^{n}$ |
| $\rho_c$ | Central density |
| $n$    | Polytropic index |

Different values of $n$ describe different physical objects. For example, $n = 1.5$ approximates fully convective stars and low-mass white dwarfs, while $n = 3$ approximates the Sun and relativistic white dwarfs (the Eddington standard model).

## 2. Simplification of the Equation

The Lane-Emden equation is a second-order ordinary differential equation. To solve it numerically, it is split into two first-order equations by introducing a new variable

$$
\varphi \equiv -\xi^{2} \frac{d\theta}{d\xi}.
$$

The system then becomes

$$
\frac{d\theta}{d\xi} = -\frac{\varphi}{\xi^{2}}
$$

$$
\frac{d\varphi}{d\xi} = \theta^{n} \xi^{2}
$$

with the boundary conditions at the center of the sphere

$$
\theta(0) = 1, \qquad \varphi(0) = 0.
$$

The first condition sets the density at the center equal to the central density $\rho_c$. The second means the density gradient vanishes at the center, so the profile is smooth there.

With this system, the value of $\theta$ can be obtained at every $\xi$ for a chosen value of $n$.

## 3. Numerical Solution Approach

The equations are integrated step by step from the center outward using the **forward Euler method**:

$$
\theta_{i+1} = \theta_i + \frac{d\theta}{d\xi}\bigg|_i \Delta\xi, \qquad
\varphi_{i+1} = \varphi_i + \frac{d\varphi}{d\xi}\bigg|_i \Delta\xi, \qquad
\xi_{i+1} = \xi_i + \Delta\xi
$$

The step size $\Delta\xi$ stands in for the infinitesimal $d\xi$. A smaller step gives a more accurate solution at the cost of more iterations. By default the script uses $\Delta\xi = 0.1$ and integrates $\xi$ from 0 to 10.

At $\xi = 0$, the expression $-\varphi/\xi^{2}$ is a $0/0$ form. The script sets $d\theta/d\xi = 0$ there, which matches the boundary condition and avoids a division by zero.

## 4. Implementation in Python 3

All of the code lives in [`laneemdenplotter.py`](laneemdenplotter.py).

| Function | Purpose |
|----------|---------|
| `dtheta_dxi(phi, xi)` | Returns $d\theta/d\xi = -\varphi/\xi^{2}$ (0 at the center) |
| `dphi_dxi(theta, xi, n)` | Returns $d\varphi/d\xi = \theta^{n}\xi^{2}$ |
| `laneemden(xi0, phi0, theta0, dxi, ximax, n)` | Runs the Euler iteration and returns the lists `xi` and `theta` |

The parameters at the top of the script control the run:

```python
n      = 1     # polytropic index
phi0   = 0     # boundary condition phi(0)
theta0 = 1     # boundary condition theta(0)
xi0    = 0     # starting radius
dxi    = 0.1   # step size
ximax  = 10    # final radius
```

After the integration, the script plots $\theta$ against $\xi$ with Matplotlib.

## 5. Installation and Usage

### Requirements

- Python 3
- [Matplotlib](https://matplotlib.org/)

### Setup

```bash
git clone https://github.com/arifaldi13/laneemden.git
cd laneemden
pip install matplotlib
```

### Run

```bash
python laneemdenplotter.py
```

A window opens with the plot of $\theta(\xi)$ for the value of `n` set in the script. To try another polytropic index, edit `n` and run the script again. To make the curve smoother or more accurate, lower `dxi` (for example `0.01`).

### Plotting several indices at once

The script plots one value of `n` at a time. The figure at the top of this README (`plot.png`) shows $n = 0$ to $5$ together. A loop like this produces a similar figure:

```python
colors = ["r", "g", "b", "c", "m", "y"]
plt.figure(figsize=(7, 7))
for n, c in zip(range(6), colors):
    xi, theta = laneemden(xi0, phi0, theta0, dxi, ximax, n)
    plt.plot(xi, theta, c + "-", lw=0.7, label=f"n = {n}")
plt.legend()
plt.xlim(0, 10)
plt.ylim(-0.5, 1)
plt.xlabel(r"$\xi$", size=15)
plt.ylabel(r"$\theta$", size=15)
plt.show()
```

## 6. Interpreting the Results

- Every curve starts at $\theta = 1$ with zero slope, as set by the boundary conditions.
- The first point where $\theta$ reaches zero, $\xi_1$, marks the **surface** of the star, where the density drops to zero. Only the part of each curve from $\xi = 0$ to $\xi_1$ is physically meaningful.
- A larger $n$ gives a more centrally concentrated star with a larger radius $\xi_1$.
- For $n = 5$ the solution never reaches zero, so the polytrope has infinite radius (though finite mass).

Three cases have exact analytic solutions and are useful for checking the numerical result:

| $n$ | Analytic solution | First zero $\xi_1$ |
|-----|-------------------|--------------------|
| 0 | $\theta = 1 - \dfrac{\xi^{2}}{6}$ | $\sqrt{6} \approx 2.449$ |
| 1 | $\theta = \dfrac{\sin \xi}{\xi}$ | $\pi \approx 3.142$ |
| 5 | $\theta = \left(1 + \dfrac{\xi^{2}}{3}\right)^{-1/2}$ | $\infty$ |

Other known values of $\xi_1$ include about 3.654 for $n = 1.5$, 4.353 for $n = 2$, 6.897 for $n = 3$ and 14.97 for $n = 4$.

## 7. Limitations and Possible Improvements

- **Accuracy.** Forward Euler is first order, so the error shrinks only in proportion to the step size. A higher-order method such as fourth-order Runge-Kutta, or `scipy.integrate.solve_ivp`, gives much better accuracy for the same step.
- **Center of the sphere.** Starting exactly at $\xi = 0$ needs the special case for $d\theta/d\xi$. A common alternative is to start at a small $\xi$ using the series expansion $\theta \approx 1 - \xi^{2}/6 + n\xi^{4}/120$.
- **Non-integer $n$ past the surface.** Once $\theta$ becomes negative, $\theta^{n}$ is not a real number for non-integer $n$ (for example $n = 1.5$). Stopping the integration at the first zero avoids this.
- **Legend.** The script calls `plt.legend()` without a labeled line, so Matplotlib prints a warning. Adding `label=f"n = {n}"` to `plt.plot` fixes it.
- **Repeated work.** `laneemden(...)` is called twice to get `xi` and `theta`. Unpacking a single call (`xi, theta = laneemden(...)`) halves the run time.

## 8. References

- S. Chandrasekhar, *An Introduction to the Study of Stellar Structure*, Dover, 1958.
- R. Kippenhahn, A. Weigert and A. Weiss, *Stellar Structure and Evolution*, 2nd ed., Springer, 2012.
- [Lane-Emden equation on Wikipedia](https://en.wikipedia.org/wiki/Lane%E2%80%93Emden_equation)
