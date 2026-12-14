---
layout: page
title: Does the tone of a reminder change effort?
description: "Short · A pilot real-effort experiment comparing harsh, neutral and warm reminders, from Qualtrics to Stata and Python."
img: assets/img/projects/real-effort/manipulation.png
importance: 3
category: experimental economics
github: https://github.com/LaipoHsun/Real-Effort-Game-Analysis
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Real-Effort-Game-Analysis/blob/main/real-effort_nudging.pdf" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Summary slide (PDF)</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Real-Effort-Game-Analysis" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

A practice project for running an economics experiment end to end: design in Qualtrics, recruitment, cleaning and analysis.

**Question.** Much work is repetitive and dull. Can the tone of a reminder raise performance cheaply?

**Design.** On each page, subjects counted the zeros in a list of 0s and 1s. After every page they saw a reminder whose tone depended on
their randomly assigned group: **harsh** (H: "careless and irresponsible"), **neutral** (N: "recorded as incorrect") or **warm**
(W: "perform at your best"). The outcome is the total score. The pilot had 92 subjects.

**What I did.** I cleaned and scored the raw Qualtrics export in Stata, ran descriptive statistics, manipulation checks, ANOVA with
pairwise comparisons and regressions with controls, and used Python for the figures and an analytic and Monte Carlo power analysis.

**Result.** The manipulation worked: the harsh reminder was rated more threatening, guilt-inducing and pressuring, and the warm one more
encouraging. The overall ANOVA was marginal (F = 2.86, p = 0.063), but the warm group scored about one point more than the neutral group
(p = 0.009). With a pilot this small, the result guides the sample size for a main study rather than settling the question.

<div class="row">
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/real-effort/boxplot.png" title="scores by group" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/real-effort/manipulation.png" title="manipulation check" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: total score by group. Right: manipulation checks, showing perceived threat, guilt, pressure and encouragement by group.</div>

**Tools:** Qualtrics, Stata, Python.
