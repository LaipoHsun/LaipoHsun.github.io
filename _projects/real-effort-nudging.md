---
code: E3
line: economics
layout: page
title: Does the tone of a reminder change effort?
description: "Short: a pilot real-effort experiment (N = 92) comparing harsh, neutral and warm reminders."
img: assets/img/projects/real-effort/manipulation.png
importance: 2
category: experimental economics
github: https://github.com/LaipoHsun/Real-Effort-Game-Analysis
---

<p class="action-row">
  <a class="btn btn-primary" role="button" href="https://github.com/LaipoHsun/Real-Effort-Game-Analysis/blob/main/real-effort_nudging.pdf" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Summary slide (PDF)</a>
  <a class="btn" role="button" href="https://github.com/LaipoHsun/Real-Effort-Game-Analysis" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

A practice project in which I ran an economics experiment from start to finish: design in Qualtrics, recruitment, cleaning and analysis.

**Question.** Much work is repetitive and dull. Can the tone of a reminder raise performance cheaply?

**Design.** On each page, subjects counted the zeros in a list of 0s and 1s. After every page they saw a reminder whose tone depended on
their randomly assigned group: **harsh** (H: "careless and irresponsible"), **neutral** (N: "recorded as incorrect") or **warm**
(W: "perform at your best"). The outcome is the total score. The pilot had 92 subjects.

**What I did.** I cleaned and scored the raw Qualtrics export in Stata. In Stata I also ran descriptive statistics, manipulation checks,
ANOVA with pairwise comparisons, and regressions with controls. The figures and the power analysis (analytic and Monte Carlo) are in
Python.

**Result.** The manipulation checks moved in the intended direction. Subjects rated the harsh reminder as more threatening,
guilt-inducing and pressuring, and the warm reminder as more encouraging. The overall ANOVA was marginal (F = 2.86, p = 0.063). The warm
group scored about one point more than the neutral group (p = 0.009). With 92 subjects, the pilot informs the sample size of a main study;
it does not settle the question.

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
