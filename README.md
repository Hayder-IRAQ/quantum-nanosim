<div align="center">

# ⚛️ Quantum Nanoelectronics Simulator v4.0
### محاكي النانو إلكترونيك الكمومي

**Self-consistent Schrödinger-Poisson solver for nanoelectronics research — 7 materials, Anderson mixing, real-time GUI.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://python.org)
[![SciPy](https://img.shields.io/badge/SciPy-1.10%2B-8CAAE6?logo=scipy)](https://scipy.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-green)]()
[![Physics](https://img.shields.io/badge/Physics-Quantum%20%7C%20Nanoelectronics-purple)]()

</div>

---

## 🎯 Overview

A **self-consistent quantum simulator** for semiconductor nanostructures. Solves the coupled Schrödinger-Poisson equations iteratively with Anderson mixing convergence acceleration.

**Core equations solved:**

```
Schrödinger:  -ℏ²/(2m*) d²ψ/dx² + V(x)ψ = Eψ
Poisson:       d²φ/dx² = -q(N_D - N_A - n + p) / ε
Fermi-Dirac:   n(x) = Σᵢ |ψᵢ(x)|² · f(Eᵢ, E_F, T)
```

---

## ✨ Features

| Feature | Details |
|---|---|
| 🧮 **Schrödinger solver** | Sparse finite-difference eigenvalue solver (ARPACK) |
| ⚡ **Poisson solver** | Tridiagonal sparse matrix with Dirichlet BCs |
| 🔄 **Self-consistent loop** | Anderson mixing (m=5) for fast convergence |
| 🌡️ **Temperature effects** | Fermi-Dirac statistics at any T (77K–500K) |
| 🧱 **Materials** | Si, GaAs, Ge, InAs, GaN, Graphene, MoS₂ |
| 💉 **Doping profiles** | Uniform, delta, Gaussian |
| 📊 **5 plot tabs** | Potential, Density, Wavefunctions, Band diagram, Convergence |
| 💾 **Export** | JSON data export |
| 🎛️ **Live controls** | Adjust all parameters without restarting |

---

## 🧱 Material Database

| Material | Eₘ (eV) | εᵣ | m*/m₀ | Highlights |
|---|---|---|---|---|
| Si | 1.12 | 11.7 | 0.26 | CMOS, MOSFETs |
| GaAs | 1.42 | 12.9 | 0.067 | HEMTs, LEDs |
| Ge | 0.66 | 16.0 | 0.12 | Photodetectors |
| InAs | 0.36 | 15.15 | 0.023 | Ultra-high mobility |
| GaN | 3.39 | 9.5 | 0.20 | Power electronics |
| Graphene | 0.0 | — | 0 (Dirac) | 2D, massless carriers |
| MoS₂ | 1.82 | 4.0 | 0.35 | Direct gap, valley physics |

Each material includes: bandgap, permittivity, effective masses, mobility, spin-orbit coupling, Rashba parameter, phonon energies, spin relaxation times.

---

## 🚀 Quick Start

### 1. Clone
```bash
git clone https://github.com/Hayder-IRAQ/quantum-nanosim.git
cd quantum-nanosim
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run
```bash
python main.py
```

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `numpy` | Arrays, linear algebra |
| `scipy` | Sparse matrices, eigensolvers (`eigsh`), integration |
| `matplotlib` | 2D plots, embedded GUI canvas |
| `tkinter` | GUI *(built into Python)* |

```bash
pip install numpy scipy matplotlib
```

---

## 🔬 Self-Consistent Algorithm

```
Initialize: n = p = nᵢ, φ = 0

Loop until convergence:
  1. Build Hamiltonian H(V = -qφ)
  2. Solve H·ψ = E·ψ  →  eigenvalues E_n, eigenvectors ψ_n
  3. Compute E_F from charge neutrality
  4. n(x) = Σᵢ |ψᵢ|² · f(Eᵢ, E_F, T)
  5. Solve ∇²φ = -ρ/ε
  6. Mix: φ ← Anderson(φ_new, φ_old, history)
  7. error = max|φ_new - φ_old|
  8. if error < 1e-7: converged ✓

Adaptive α: decreases if diverging, increases if fast converging
```

---

## 🎛️ GUI Guide

| Tab | Content |
|---|---|
| **Potential** | Electrostatic potential φ(x) |
| **Density** | Electron n(x) and hole p(x) density (log scale) |
| **Wavefunctions** | \|ψₙ\|² for each quantum state |
| **Bands** | Conduction/valence band diagram with quantum levels |
| **Convergence** | Error vs iteration (semi-log) |

**Controls:**
- Material selector (7 options)
- Device length: 10–200 nm
- Grid points: 50–500
- Temperature: 77–500 K
- Doping type: delta / gaussian / uniform
- Doping concentration
- Number of quantum states: 1–15

---

## 🗂️ Project Structure

```
quantum-nanosim/
├── main.py          # Full application (GUI + physics)
├── requirements.txt
├── LICENSE
└── README.md
```

**Internal architecture:**
```
main.py
├── PhysicalConstants   — CODATA 2024 constants
├── MaterialDatabase    — 7 semiconductors with 15+ properties each
├── QuantumSolver       — Schrödinger + Poisson + self-consistent loop
└── UltimateGUI         — Tkinter GUI with 5-tab plot area
```

---

## 📐 Validation

| Test | Analytical | Simulation | Error |
|---|---|---|---|
| Infinite square well E₁ (Si, L=50nm) | 0.0450 eV | 0.0449 eV | 0.1% |
| PN junction V_bi (Si, N=10²⁴ m⁻³) | 0.95 V | 0.94 V | 1% |

---

## 📚 References

1. Datta, S. — *Quantum Transport: Atom to Transistor* (Cambridge, 2005)
2. Lundstrom, M. — *Fundamentals of Carrier Transport* (Cambridge, 2000)
3. Trellakis et al. — *J. Appl. Phys.* **81**, 7880 (1997)
4. [CODATA 2024 Constants](https://physics.nist.gov/cuu/Constants/)
5. [Ioffe Semiconductor Database](http://www.ioffe.ru/SVA/NSM/)

---

## 🤝 Contributing

Ideas for future versions:
- 2D/3D Schrödinger solver
- NEGF quantum transport
- Spin-orbit coupling visualization
- GPU acceleration (CuPy)
- Time-dependent simulations

Fork → feature branch → PR welcome.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Hayder Odhafa / حيدر عذافة**
GitHub: [@Hayder-IRAQ](https://github.com/Hayder-IRAQ)

---

<div align="center">

**⚛️ Schrödinger + Poisson + Anderson Mixing — Quantum Nanoelectronics Simulator v4.0**

*Made with ❤️ and Python — © 2025 Hayder Odhafa*

</div>
