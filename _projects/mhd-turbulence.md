---
code: P3
line: physics
layout: page
title: Coherent structures in MHD turbulence
description: "Short: 3D magnetohydrodynamic simulations on an HPC cluster and a Python tool that extracts coherent structures from density fields."
img: assets/img/projects/mhd/density.jpg
importance: 2
category: physics
---

Research assistant at the Institute of Astronomy and Astrophysics, Academia Sinica (with Seamus Clarke), July to December 2024.

**What I did.**

- Ran three-dimensional magnetohydrodynamic (MHD) simulations of turbulent gas in C++ on a high-performance computing cluster. The
  runs differ in their simulation conditions (labelled B5, B10 and B15 in the figure), and I followed how coherent structures such as
  dense filaments emerge from the turbulence in each.
- Wrote a Python algorithm that identifies coherent substructures in the 3D density fields. I then compared the runs by applying
  principal component analysis to the structure-level features.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/mhd/density.jpg" title="density snapshots" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Gas density in three simulations (B5, B10, B15) at the moment the first particle forms, and 0.3 and 0.6 Myr later. Each panel spans about 0.6–0.7 pc.</div>

**Tools:** C++, high-performance computing, Python, PCA.
