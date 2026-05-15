# Optimization Methods Lab

Hand-derived, numerically verified walkthroughs of classical nonlinear optimization methods, implemented from scratch in Python with step-by-step output and matplotlib visualizations.

Every iteration is printed, every intermediate quantity is shown, and every final answer is cross-checked against the values from the source lecture notes. Nothing is hidden behind `scipy.optimize.minimize`.

## Contents

| Notebook | Problem | Methods |
|---|---|---|
| `unconstrained_optimization.ipynb` | minimize f(x, y) = x² + y² from x₀ = [4, 2] | Gradient Descent, Steepest Descent, Newton's Method, Quasi-Newton (BFGS) |
| `constrained_optimization.ipynb` | minimize quadratic objectives with linear constraints | Lagrange Multipliers (2-var, 3-var, matrix form), KKT Conditions, Equality + Inequality constraints |

## What each notebook covers

### Unconstrained Optimization
Four methods compared on the same quadratic bowl, starting from the same point, so the differences in convergence behavior are visible directly:

- **Gradient Descent** — fixed step size η = 0.1, three iterations shown.
- **Steepest Descent** — exact line search; converges in a single step (α = 0.5).
- **Newton's Method** — uses the exact Hessian inverse; converges in a single step.
- **Quasi-Newton BFGS** — starts from H₀ = I and applies the BFGS update; also converges in one step on this problem.

The final cell plots all four trajectories on the contour map of f side by side.

### Constrained Optimization
Three solution techniques applied to closely related quadratic programs:

- **Lagrange Multipliers** — symbolic derivation with SymPy in three flavors: two variables / one constraint, three variables / two constraints, and the matrix form x = (λ/2) A⁻¹c.
- **KKT Conditions** — full case analysis over which inequality constraints are active, dual feasibility checks, and identification of the global minimum.
- **Equality + Inequality Constraints** — candidate comparison across the interior Lagrange point and the two boundary points.

A combined visualization shows the feasible region, contour lines of the objective, and each method's solution.

## Requirements

```
python >= 3.9
numpy
sympy
matplotlib
jupyter
```

Install with:

```bash
pip install numpy sympy matplotlib jupyter
```

## Running

```bash
jupyter notebook
```

then open either notebook and run all cells. Each section is self-contained — you can run them independently.

## Who this is for

Students working through a numerical optimization course who want to see every method executed by hand alongside the math, and anyone who wants a clean reference implementation of these classical methods without library black boxes.

## License

MIT
```
