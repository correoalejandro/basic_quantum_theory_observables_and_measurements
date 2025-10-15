# Quantum Systems — Chapter 4 Simulations

## 📘 Overview
This repository contains **Jupyter notebooks** implementing the programming exercises and examples from **Chapter 4 — Basic Quantum Theory**.  
All simulations are built with pure Python and require **no additional installations** beyond standard Jupyter.

Each notebook is clearly labeled by section:

| Notebook | Section | Content |
|-----------|----------|----------|
| `01_discrete_position_system.ipynb` | 4.1 | Particle confined to discrete positions on a line |
| `02_spin_system.ipynb` | 4.2 | Single-particle spin-½ system |
| `03_unitary_dynamics.ipynb` | 4.3 – 4.4 | Observables, Hermitian operators, and dynamics |
| `04_tensor_products.ipynb` | 4.5 | Composite systems, entanglement, separability |

---



## ⚙️ Requirements

- **Python ≥ 3.10**
- **Jupyter Notebook**
- No external libraries required. (Uses only `math` and built-in `typing`.)

Launch with:

```bash
jupyter notebook
```

Open the notebook of your choice and run cells from top to bottom.

---

## 🚀 How to run the exercises

### 4.1 · Discrete-Position System
1. Open **`01_discrete_position_system.ipynb`**  
2. Run the zero-typing demo to reproduce:
   - *Example 4.1.1* (probability at x₂ = 1/19)
   - *Exercise 4.1.1* (probability at x₃ = 1/20)
3. Explore **Exercise 4.1 – Build-your-own states** to define your own kets \(|ψ⟩,|φ⟩\) and compute:
   - position probabilities  
   - transition probability \(|⟨φ|ψ⟩|²\)

### 4.2 · Spin-½ System
1. Open **`02_spin_system.ipynb`**  
2. Run `run_spin_zero_typing_demo()` to see:
   - normalized spin states
   - Z-basis measurement probabilities  
   - transition amplitude consistency check

### 4.3–4.4 · Observables and Dynamics
- Check **`03_unitary_dynamics.ipynb`** for:
  1. Verification of Hermitian observables.  
  2. Mean and variance of an observable in a given state.  
  3. Eigenvalue-based transition probabilities.  
  4. Time evolution using a series of \(U_n\) unitary matrices.

### 4.5 · Tensor Products and Entanglement
- **`04_tensor_products.ipynb`** includes:
  - Examples 4.5.2 and 4.5.3 (entanglement vs separability).  
  - Code to build multi-spin states and verify factorization.

---

## 🧠 Programming Drills Covered (with notebook references)

| Drill | Description | Implemented in Notebook | Key Functions / Sections |
|--------|--------------|--------------------------|----------------------------|
| **4.1** | **Transition amplitude** — compute probability of transitioning from one ket to another after observation. | `01_discrete_position_system.ipynb` | `compute_transition_probability`, `run_zero_typing_demo()`, `run_build_your_own_demo()` |
| **4.2** | **Observable check** — given a matrix and ket, verify Hermitian property and compute mean and variance of the observable. | `03_unitary_dynamics.ipynb` | `check_hermitian()`, `compute_mean_variance()` |
| **4.3** | **Eigenvalue decomposition** — compute eigenvalues/eigenvectors of an observable and probabilities of collapsing to each eigenstate. | `03_unitary_dynamics.ipynb` | `compute_eigenvalues()`, `probabilities_after_measurement()` |
| **4.4** | **System dynamics** — evolve a state under a sequence of unitary matrices \(U_n\). | `03_unitary_dynamics.ipynb` | `apply_unitaries()`, `simulate_dynamics()` |
| **4.5** | **Entanglement and separability** — build multi-spin systems and verify whether a state factorizes. | `04_tensor_products.ipynb` | `build_tensor_state()`, `check_entanglement()`, `separable_example()` |
---

## 🧮 Mathematical reference

Each notebook includes inline LaTeX equations rendered through **MathJax**.  
If an equation fails to display, simply run the first cell titled  
> “Re-render MathJax (no installs)”.

---

## 🧭 Navigation

| Section | File | Key Functions |
|----------|------|----------------|
| 4.1 | `run_zero_typing_demo()` · `run_build_your_own_demo()` | `compute_position_probability`, `compute_transition_probability` |
| 4.2 | `run_spin_zero_typing_demo()` | `compute_basis_probabilities_z` |
| 4.3–4.4 | forthcoming | `check_hermitian`, `compute_mean_variance`, `apply_unitaries` |
| 4.5 | forthcoming | `build_tensor_state`, `check_entanglement` |

---

## ✍️ Notes for submission

- Push updates **weekly** (`git add .`, `git commit -m "update week N"`, `git push`).  
- Verify each notebook runs top-to-bottom without manual edits.  
- Keep outputs visible for graders.
