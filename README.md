<div align="center">

# Thermodynamic Modeling of the Sb–Bi Binary Phase Diagram

### Gibbs Free Energy Minimization & Common Tangent Construction

Computational thermodynamics project focused on modeling the **Sb–Bi binary alloy system** using fundamental phase equilibrium principles and scientific computing techniques.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-orange?style=for-the-badge)
![SciPy](https://img.shields.io/badge/SciPy-Numerical_Methods-green?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)

</div>

---

# Overview

This project demonstrates the computational construction of the **Antimony–Bismuth (Sb–Bi) binary phase diagram** using:

- Gibbs free energy calculations
- Ideal solution thermodynamics
- Common tangent construction
- Numerical equilibrium solving
- Scientific visualization techniques

The notebook models equilibrium behavior between solid and liquid phases across varying temperatures and compositions, providing a thermodynamics-driven approach to phase diagram generation.

---

# Key Concepts Covered

- Gibbs Free Energy
- Phase Stability
- Ideal Solution Model
- Entropy of Mixing
- Chemical Potential Equilibrium
- Common Tangent Construction
- Solidus & Liquidus Curves
- Computational Phase Diagram Modeling

---

# Thermodynamic Foundation

The thermodynamic stability of a phase is governed by Gibbs free energy:

\[
G = H - TS
\]

The Gibbs free energy of mixing for an ideal binary solution is given by:

\[
G_{mix} =
xG_A + (1-x)G_B
+
RT
\left[
x\ln x + (1-x)\ln(1-x)
\right]
\]

Equilibrium compositions are determined using the **common tangent criterion**, where chemical potentials of coexisting phases become equal.

---

# Features

- Thermodynamic modeling of the Sb–Bi alloy system
- Temperature-dependent Gibbs energy calculations
- Solid and liquid phase analysis
- Numerical common tangent solver using `scipy.optimize.fsolve`
- Equilibrium composition prediction
- Automated phase boundary construction
- High-quality scientific visualizations
- Computational phase diagram generation

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical computations |
| SciPy | Nonlinear equation solving |
| Pandas | Data handling |
| Matplotlib | Plotting & visualization |
| Seaborn | Scientific styling |
| Jupyter Notebook | Interactive computational workflow |

---
