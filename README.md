# Undergraduate-Thesis-Project
This work was about exploring the scotogenic paradigm, in the case of two scalar fields: delta and omega and vector like fermions which are not bounded by Higgs mechanism. 
Also we included a CP violation-phase which enriches the phenomenology.

# LanHEP Model — *"scotogenic Model"*

This repository contains the complete **LanHEP** implementation of an extended Standard Model featuring new scalar and fermionic fields.  
The model was designed to explore **vector–scotogenic–like mechanisms** and extended scalar sectors that can generate neutrino masses radiatively.

---

##  Overview

The model extends the Standard Model gauge structure **SU(3)×SU(2)×U(1)** and introduces:

- **New scalar triplets:**
  - `Δ` (charged multiplet)
  - `Ω` (neutral triplet with real–imaginary mixing)
- **New vector-like fermions:** `~f⁰`, `~f⁺`
- **Scalar mixing angles:** defined through `theta`, `psi0`, `psi1`
- **Yukawa interactions** with leptons (`yD_i`, `yO_i`)
- **Extended scalar potential** including quartic terms (`LD1`, `LHD1`, `LHO`, etc.)

---

##  Requirements

- **LanHEP** ≥ 3.3  
- **CalcHEP** (optional, for vertex generation)  
- **GNU g++** or compatible compiler  

---

##  Running the model

To generate the model output in LanHEP format:

```bash
cd model
lhep modelo_matias.lh

