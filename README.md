# Double Pendulum Simulation

**PH1050 — Two-Body Pendulum Motion**  
Indian Institute of Technology, Madras

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-scientific-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualization-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

---

## Overview

This project simulates the dynamics of a **double pendulum**, a mechanical system of two pendulums connected end-to-end, using analytical and numerical methods. Despite being fully deterministic, the double pendulum exhibits extreme sensitivity to initial conditions, making it a canonical example of **deterministic chaos**.

The simulation is derived from first principles using Lagrangian mechanics and solved numerically using a second-order Runge-Kutta scheme.

---

## Physics

### Equations of Motion

Applying the Euler-Lagrange equations to the system yields two coupled, nonlinear second-order ODEs for the angular accelerations:

$$\ddot{\theta}_1 = \frac{-g(2m_1+m_2)\sin\theta_1 - m_2 g\sin(\theta_1-2\theta_2) - 2\sin(\theta_1-\theta_2)\,m_2\left(\dot{\theta}_2^2 L_2 + \dot{\theta}_1^2 L_1\cos(\theta_1-\theta_2)\right)}{L_1\left(2m_1+m_2-m_2\cos(2\theta_1-2\theta_2)\right)}$$

$$\ddot{\theta}_2 = \frac{2\sin(\theta_1-\theta_2)\left(\dot{\theta}_1^2 L_1(m_1+m_2)+g(m_1+m_2)\cos\theta_1+\dot{\theta}_2^2 L_2 m_2\cos(\theta_1-\theta_2)\right)}{L_2\left(2m_1+m_2-m_2\cos(2\theta_1-2\theta_2)\right)}$$

### Numerical Method

The second-order ODEs are reduced to a system of four first-order ODEs using the state vector $\mathbf{y} = [\theta_1, \omega_1, \theta_2, \omega_2]^T$, then integrated using the **RK2 Midpoint Method**:

$$\mathbf{y}_{n+1} = \mathbf{y}_n + h\,\mathbf{k}_2, \qquad \mathbf{k}_2 = f\!\left(\mathbf{y}_n + \frac{h}{2}\mathbf{k}_1\right), \qquad \mathbf{k}_1 = f(\mathbf{y}_n)$$

---

## Getting Started

### Requirements

```bash
pip install -r requirements.txt
```

### Running the Notebook

```bash
git clone https://github.com/diyaansh-kr24/double-pendulum.git
cd double-pendulum
jupyter notebook PH1050_Double-Pendulum_Project.ipynb
```

The notebook accepts system parameters interactively at runtime:

| Parameter | Description |
|-----------|-------------|
| `m1`, `m2` | Masses of the two bobs (kg) |
| `L1`, `L2` | Lengths of the two rods (m) |
| `theta1_0`, `theta2_0` | Initial angles as multiples of π (rad) |

---

## Repository Structure

```
double-pendulum/
├── PH1050_Double-Pendulum_Project.ipynb        # Simulation notebook
├── PH1050_Double-Pendulum_Project_Report.pdf   # Project report
├── requirements.txt                            # Python dependencies
└── README.md
```

---

## Notebook Contents

| Section | Description |
|---------|-------------|
| Configuration | Library imports; user-defined physical parameters |
| Simulation | RK2 solver implementation; state-vector propagation |
| Animation | Matplotlib `FuncAnimation` rendering of pendulum motion |
| Graphical Analysis | Angular displacement, velocity, and phase-space diagrams |
| Sensitivity to Initial Conditions | Trajectory divergence under small perturbations (Δθ = 0.01 rad) |
| Small-Angle Approximation | Linearised solution benchmarked against the full nonlinear result |

---

## Results

For the configuration m₁ = 1 kg, m₂ = 5 kg, L₁ = 0.5 m, L₂ = 1 m, θ₁ = π/3, θ₂ = π, the system enters a highly chaotic regime. Selected observations:

- Phase-space portraits show complex, non-repeating trajectories characteristic of deterministic chaos.
- A perturbation of Δθ = 0.01 rad causes exponential trajectory divergence within seconds, confirming sensitivity to initial conditions.
- The small-angle approximation holds to within ~2–3° for small initial angles but diverges completely at large angles.

---

## References

1. [myPhysicsLab — Double Pendulum](https://www.myphysicslab.com/pendulum/double-pendulum-en.html)
2. [Diego Assencio — Lagrangian Formulation of the Double Pendulum](https://diego.assencio.com/?index=1500c66f7921e4c61e525a9fa9d70a0d)
3. Chaos: The Science of the Butterfly Effect — Derek Muller (Veritasium)
4. [Matplotlib Animation API](https://matplotlib.org/stable/api/animation_api.html)

---

**Author:** Diyaansh Kantareddy (EP25B011)  
**Course:** PH1050, IIT Madras — November 2025