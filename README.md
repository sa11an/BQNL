# 🧬 BQNL — BioQuantum Neural Lattice
### *Simulation Code for "Quantum Mechanomorphics"*

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20580462.svg)](https://doi.org/10.5281/zenodo.20580462)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)

---

## 📄 Paper

> **Quantum Mechanomorphics: A Theoretical Framework for Protein-Scaffold Quantum Sensing Lattices with Cascaded Conformational Signaling**
>
> **Author:** Sajjan Kumar — Independent Researcher, Jamui, Bihar, India
> **ORCID:** [0009-0005-6818-6053](https://orcid.org/0009-0005-6818-6053)
> **DOI:** [10.5281/zenodo.20580462](https://doi.org/10.5281/zenodo.20580462)
> **Contact:** sajjank239@gmail.com

---

## 🔬 What Is This?

This repository contains the simulation code for the **BioQuantum Neural Lattice (BQNL)** theoretical framework, which proposes a new field called **Quantum Mechanomorphics**.

BQNL is a hypothetical engineered material — a 3D lattice of cryptochrome-derived proteins embedded in a DNA-origami scaffold — in which:

1. A **quantum spin-selective event** (radical-pair mechanism) fires at a source node
2. This triggers a **conformational change** in that protein
3. The change propagates as a **Q-wave** through mechanical allosteric coupling across the lattice
4. All without requiring macroscopic quantum coherence — only classical cascade after the initial quantum trigger

---

## 📊 Simulation Output

The simulator models Q-wave propagation across a 7×7×7 BQNL lattice using a discrete reaction-diffusion equation:

```
dθᵢ/dt = -γθᵢ + κ·∇²θᵢ + ξᵢ(t)
```

![BQNL Q-Wave Propagation](BQNL_qwave_simulation.png)

**Key result:** With coupling constant κ = 2.5 MHz and relaxation rate γ = 1.0 MHz:
- Propagation condition κ·Z/γ = **15.0** (well above threshold of 1.0)
- Each hop time: **0.4 μs** — much less than radical-pair lifetime of 5 μs ✅
- Q-wave reaches full lattice saturation within **~25 μs**

---

## 🚀 Quick Start

### Install dependencies
```bash
pip install numpy matplotlib scipy
```

### Run the simulation
```bash
python bqnl_simulator.py
```

### Output
- Prints numerical results table to terminal
- Saves `BQNL_qwave_simulation.png` — 6-panel scientific visualization
- Auto-opens the image

---

## 📁 Repository Structure

```
BQNL/
├── bqnl_simulator.py          # Main simulation code
├── BQNL_qwave_simulation.png  # Simulation output (Figure 1 of paper)
├── paper_draft.md             # Full research paper (preprint)
├── requirements.txt           # Python dependencies
├── LICENSE                    # MIT License
└── README.md                  # This file
```

---

## ⚙️ Parameters

You can tune the physical parameters in `bqnl_simulator.py`:

```python
class BQNLParameters:
    gamma = 1.0e6       # Conformational relaxation rate (s⁻¹)
    kappa = 2.5e6       # Allosteric coupling constant (s⁻¹)
    node_spacing = 20e-9  # Node-to-node distance (20 nm)
    noise_amplitude = 0.05  # Thermal noise strength
    radical_pair_lifetime = 5e-6  # Cryptochrome coherence time (5 μs)
```

**Propagation condition:** Q-wave propagates when `κ · Z / γ > 1`  
where Z = 12 (FCC coordination number)

---

## 🧪 Five Proposed Experiments

The paper proposes 5 experimental tests of BQNL, each independently achievable:

| # | Experiment | Cost Estimate | Timeline |
|---|---|---|---|
| 1 | Scaffold-enhanced coherence (EPR) | ~$3,000–8,000 | 6–12 months |
| 2 | Spin-selective conformational output (Cryo-EM) | ~$10,000–20,000 | 12–18 months |
| 3 | Two-node allosteric coupling (FRET) | ~$5,000–15,000 | 12–24 months |
| 4 | Q-wave propagation in 3×3 array | ~$20,000–50,000 | 2–4 years |
| 5 | Magnetic field-directed Q-wave | Included with #4 | 2–4 years |

---

## 🗺️ Roadmap

- [x] Theoretical framework (Q-wave equation, BQNL architecture)
- [x] Computational simulation (v1.0 — ideal lattice propagation)
- [ ] v1.1 — Decoherence effect on propagation length
- [ ] v1.2 — Magnetic field steering of Q-wave direction
- [ ] v1.3 — FRET signal prediction (Experiment 3 model)
- [ ] v2.0 — Full mechanoprotein stress-transfer model

---

## 📖 Citation

If you use this code or build on this framework, please cite:

```bibtex
@misc{kumar2026quantum,
  author       = {Kumar, Sajjan},
  title        = {Quantum Mechanomorphics: A Theoretical Framework for
                  Protein-Scaffold Quantum Sensing Lattices with
                  Cascaded Conformational Signaling},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.20580462},
  url          = {https://doi.org/10.5281/zenodo.20580462}
}
```

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🤝 Contact & Collaboration

**Sajjan Kumar**
- Email: sajjank239@gmail.com
- ORCID: [0009-0005-6818-6053](https://orcid.org/0009-0005-6818-6053)
- Zenodo: [doi.org/10.5281/zenodo.20580462](https://doi.org/10.5281/zenodo.20580462)

*Independent researcher seeking collaborations with biophysics and quantum biology labs.*  
*If you are working on cryptochrome quantum biology or DNA-origami protein systems, I would love to hear from you.*

---

*"The universe computes. Life computes. BQNL makes matter compute — and act on what it knows."*
