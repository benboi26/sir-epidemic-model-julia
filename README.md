# SIR & SEIR Epidemic Models in Julia

How would an epidemic spread through an island of 50,000 people? This notebook models it with the **SIR** and **SEIR** compartmental models used by epidemiologists, in Julia. We made it during the COVID-19 pandemic for **Advanced Engineering Math with Numerical Methods (ENGG 27)** at Ateneo de Manila University (October 2020).

![SIR epidemic trajectory](images/sir-trajectory.png)

## What's inside

1. **SIR model from scratch.** Implements the differential equations step by step with Euler's method (no packages). The first iterations (S = 45,400 → 44,446.6 → 43,156.14) match our hand computation on paper.
2. **SIR model with `DifferentialEquations.jl`.** Solves the same system with Julia's ODE solver. The curves match the from-scratch version.
3. **SEIR model.** Adds an **Exposed** group, for people who are infected but not yet infectious, which fits a disease like COVID-19 better. It's plotted as both population curves and stacked proportions over time.

| SIR (S, I, R over 200 days) | SEIR dynamics |
|---|---|
| ![](images/sir-trajectory.png) | ![](images/seir-dynamics.png) |

## The model

- **S** (Susceptible) → **I** (Infected) → **R** (Recovered)
- dS/dt = −βSI, dI/dt = βSI − γI, dR/dt = γI
- β = infection rate, γ = recovery rate

## Run it

Open `sir_seir_epidemic_model.ipynb` in Jupyter with the Julia kernel (IJulia). The first cell installs the packages:

```julia
import Pkg
Pkg.add("DifferentialEquations")
Pkg.add("Plots")
```

GitHub also shows the notebook directly, outputs included.

## References

- [QuantEcon: Modeling COVID-19 with Differential Equations](https://julia.quantecon.org/continuous_time/seir_model.html)
- [ScienceDirect: SIR Model overview](https://www.sciencedirect.com/topics/mathematics/sir-model)

## Team

John Benedict Azarcon, with Deoferio and Manuel.
