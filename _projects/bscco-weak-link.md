---
layout: page
title: Transitions in a BSCCO superconducting weak link
description: "Short · Threshold-free detection of a BKT transition and a dynamical crossover in one Bi-2212 device. Best Summer Research Award."
img: assets/img/projects/bscco/fig4_concordance.png
importance: 2
category: physics
github: https://github.com/LaipoHsun/BSCCO-superconducting-2D-material-analysis-
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/BSCCO-superconducting-2D-material-analysis-/blob/main/main.pdf" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Manuscript (PDF)</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/BSCCO-superconducting-2D-material-analysis-" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Summer research at the Institute of Atomic and Molecular Sciences, Academia Sinica (with Wei-Hua Wang), 2025. Awarded the **Best Summer
Research Award**.

**What I did.** I built a reproducible Python pipeline that takes the current–voltage curves of a single hBN-encapsulated Bi-2212 weak link,
measured at 27 temperatures between 2 and 110 K (131 sweeps, 17,946 points), and finds where its behaviour changes, without relying on a
voltage threshold. Each candidate transition gets a bootstrap uncertainty and is then audited against the analysis choices that could have
produced it.

**What I found.** Two characteristic temperatures of different kinds:

- **T<sub>BKT</sub> = 86.7 ± 0.3 K**, a Berezinskii–Kosterlitz–Thouless phase transition, from Halperin–Nelson fits of R(T) at four bias
  currents.
- **T\* = 45–50 K**, a dynamical crossover where three independently built observables (the supercurrent collapse rate, the
  switching–retrapping hysteresis and the supercurrent nonreciprocity) all peak, so T\*/T<sub>BKT</sub> ≈ 0.55. A hot-spot self-heating
  model reproduces the hysteresis.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/bscco/fig1_iv_overview.png" title="IV overview" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Current–voltage curves across temperatures, switching and retrapping branches at 45 K, and the resistive transition near T<sub>BKT</sub>.</div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/bscco/fig4_concordance.png" title="concordance" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Three observables built in different ways peak together at 45–50 K (shaded), which argues against a single measurement artefact.</div>

**Tools:** Python, PCA, bootstrap, change-point detection.
