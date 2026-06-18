# Geometry for Bioprinting — From Zero to Expert

**A hands-on primer in 8 Jupyter notebooks.**  
*No PhD required. Built for Diana, readable by a 3-year-old, usable at MIT.*

---

## What Is This?

This repo is your personal tutor for all the math and code behind the `geodesic-currents` project.  
Each notebook explains one key concept — from scratch, with diagrams, with runnable code, with intuition.  
By the end, you will be able to explain every part of the pipeline to Prof. Solomon.

---

## The Learning Path

| # | Notebook | Concepts | Time |
|---|----------|----------|------|
| 00 | `00_what_is_a_surface.ipynb` | Point clouds, meshes, implicit functions | ~20 min |
| 01 | `01_normals_and_curvature.ipynb` | Normal vectors, tangent planes, curvature | ~25 min |
| 02 | `02_vector_fields_and_biot_savart.ipynb` | Vector fields, the Biot-Savart trick for boundaries | ~30 min |
| 03 | `03_neural_implicit_surfaces.ipynb` | RFF encoding, Softplus activation, spectral bias | ~35 min |
| 04 | `04_geometric_measure_theory.ipynb` | Currents, mass norm, anisotropic metric | ~30 min |
| 05 | `05_deep_currents_explained.ipynb` | Full DeepCurrents algorithm + minimal working example | ~40 min |
| 06 | `06_geodesics_and_heat_method.ipynb` | Heat Method for geodesics + our implicit extension | ~35 min |
| 07 | `07_full_bioprinting_pipeline.ipynb` | End-to-end: wound scan → toolpaths | ~45 min |

**Total: ~4 hours for the full primer. Do 2 notebooks per day and you're an expert in 4 days.**

---

## Installation

```bash
git clone https://github.com/dianisay/geometry-for-bioprinting.git
cd geometry-for-bioprinting
pip install numpy scipy matplotlib torch jupyter
```

No GPU needed. Everything runs on CPU in a few minutes per notebook.

---

## Running the Notebooks

```bash
cd geometry-for-bioprinting
jupyter notebook
```

Then open the `notebooks/` folder and start with `00_what_is_a_surface.ipynb`.

Or run one directly:

```bash
jupyter notebook notebooks/00_what_is_a_surface.ipynb
```

---

## How the Notebooks Are Structured

Each notebook has the same format:

1. **The 3-year-old version** — plain English intuition, no equations
2. **The concept** — formal definition with equations
3. **The code** — working, runnable, with plots
4. **The bioprinting connection** — why this matters for your research
5. **Summary table** — key takeaways in 30 seconds
6. **What's next** — pointer to the next notebook

---

## The Big Picture

The research project you are building:

```
Patient Wound (depth camera scan)
         │
         ▼
DeepCurrents (neural implicit surface with boundary)
   notebooks 02-05
         │
         ▼
Implicit Heat Method (geodesic distances on the implicit field)
   notebook 06
         │
         ▼
Geodesic Iso-Contours (boundary-parallel toolpaths)
   notebook 07
         │
         ▼
Robotic Bioprinting (G-code / ROS)
```

---

## Related Repositories

| Repo | What it is |
|------|-----------|
| [deep-currents](https://github.com/dianisay/deep-currents) | Standalone DeepCurrents with visual demo |
| [geodesic-currents](https://github.com/dianisay/geodesic-currents) | Our innovation: geodesics on implicit currents |
| [diana-bioprinting-pipeline](https://github.com/dianisay/diana-bioprinting-pipeline) | Full bioprinting codebase (thesis) |

---

## Reference Map

| Paper | Why it matters |
|-------|---------------|
| Palmer & Solomon, CVPR 2022 — *DeepCurrents* | The foundation: neural surfaces with boundaries |
| Crane et al., ACM TOG 2013 — *Geodesics in Heat* | The heat method we extend to implicit surfaces |
| Tancik et al., NeurIPS 2020 — *Fourier Features* | Why RFF encoding is needed for fine detail |

---

*Built for the MIT-Tec research stay with Prof. Justin Solomon.*
