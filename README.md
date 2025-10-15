# Discrete-Position Quantum System (Section 4.1)

A minimal, **teaching-oriented** simulator and notebook for the first system in §4.1:  
> *Una partícula confinada a un conjunto discreto de posiciones en una línea.*

## Contents
- `simulator/discrete_quantum_simulator.py` — CLI simulator (cero tecleo por defecto).
- `notebooks/01_discrete_position_system.ipynb` — Jupyter con explicaciones, ejemplos y ejercicios.
- `requirements.txt` — dependencias mínimas para ejecutar el notebook.

## Quickstart (Zero Typing)
```bash
# 1) (Optional) Create and activate a virtual environment
python -m venv .venv && .venv/Scripts/activate  # Windows PowerShell
# source .venv/bin/activate                     # macOS/Linux

# 2) Install minimal tools
pip install -r requirements.txt

# 3) Run the CLI simulator (press Enter to accept defaults)
python simulator/discrete_quantum_simulator.py

# 4) Launch Jupyter and open the notebook
jupyter notebook notebooks/01_discrete_position_system.ipynb
```

## What you can do
- Specify number of positions `N` and amplitudes for \|\psi⟩ and \|\phi⟩.
- Compute position probabilities \( P(x_j) = |c_j|^2 / \sum_k |c_k|^2 \).
- Compute transition probability \( |\langle \phi | \psi \rangle|^2 \).
- Notebook includes scaling-invariance checks and small unit tests.

## Notes
- The simulator **auto-normalizes** for probability computations.
- Follows a **readable, explicit coding style** with `[DEBUG]` logs.
- No external physics libraries required.


---

## New: Observables & Dynamics (for 4.3–4.4–4.5)
- `simulator/quantum_observables_and_dynamics.py` — menu app for:
  1) Transition probability between two kets
  2) Hermitian check + expectation and variance
  3) Eigenvalues/eigenvectors + measurement probabilities
  4) Time evolution with a sequence of U_k

- `notebooks/02_observables_and_measurements.ipynb` — worked examples for §4.3 (incl. plotting distribution).

### Run
```bash
python simulator/quantum_observables_and_dynamics.py
jupyter notebook notebooks/02_observables_and_measurements.ipynb
```
