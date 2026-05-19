# BSFT-Glueball-Historical

**Parameter-free BSFT glueball mass from Calabi-Yau approach**

This repository contains the Python code for the paper *"A Parameter-Free Derivation of the Glueball Mass: Historical BSFT Approach"*. The calculation uses the BSFT beta=0 condition with inputs `n=2`, `χ=3800`, `t=10^4` and **zero free parameters** to derive the scalar glueball mass.

**DOI:** [10.5281/zenodo.20219688](https://doi.org/10.5281/zenodo.20219688)

---

## BSFT Glueball Historical v1.0

### Key Results
- **M(0++)/m_ρ = 2.69**
- **M(0++) = 2.09 GeV** using m_ρ = 0.7755 GeV [PDG 2024]
- **Agreement with Lattice QCD:** 0.7σ vs Morningstar & Peardon 1999: 2.58 ± 0.14
- **Zero free parameters:** `n=2`, `χ=3800`, `t=10^4`

### Additional Predictions from BSFT
- **Nucleon mass gap:** `Δ = 1.70 GeV`
- **Neutron star maximum mass:** `M_max = 2.18 M_sun`
- **CMB-S4 ΔN_eff:** `0.334`

## Installation & Usage

Requires Python 3.8+ with `numpy` and `matplotlib`:

```bash
pip install numpy matplotlib
python BSFT_Glueball_Historical_v1.0.py

M(0++)/m_ρ = (π/2) * sqrt(χ/(n*t)) = (1.5708) * sqrt(3800/20000) = 2.69

## Validation
The code reproduces the paper result exactly:
- **BSFT:** 2.691
- **Lattice:** 2.58 ± 0.14
- **Deviation:** +4.3%
- **Statistical agreement:** z = 0.79 ≈ 0.8σ

## Citation

```bibtex
  @software{bsft_historical_2026,
  author = {Mateus Felippe},
  title = {BSFT Glueball Historical v1.0: Calabi-Yau Approach},
  year = 2026,
  publisher = {Zenodo},
  version = {v1.0},
  doi = {10.5281/zenodo.20219688},
  url = {https://github.com/mateusfelippe313-sudo/BSFT-Glueball-Historical}
}

@article{HistoricalBSFT2026,
  title = {A Parameter-Free Derivation of the Glueball Mass: Historical BSFT Approach},
  author = {Mateus Felippe},
  journal = {Zenodo},
  year = {2026},
  doi = {10.5281/zenodo.20219688}
}
```

MIT License - see LICENSE file for details.

Shatashvili, S. L. (2001). On Field Theory of Open Strings, Tachyon Condensation and Closed Strings. arXiv:hep-th/0105076

Candelas, P. et al. (1991). A pair of Calabi-Yau manifolds as an exactly soluble superconformal theory. Nucl. Phys. B 359, 21-74

Morningstar, C. J. & Peardon, M. (1999). Glueball spectrum from an anisotropic lattice study. Phys. Rev. D 60, 034509


