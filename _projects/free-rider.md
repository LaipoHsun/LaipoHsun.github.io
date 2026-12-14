---
layout: page
title: Free riding under group incentives
description: "Write-up · An online real-effort experiment (N = 201): does Best-Shot or Weakest-Link scoring change how hard people work?"
img: assets/img/projects/free-rider/group_comparison.png
importance: 1
category: experimental economics
github: https://github.com/LaipoHsun/Free-Rider-Project
toc:
  sidebar: left
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Free-Rider-Project/blob/main/Free_Rider_Behavior.pdf" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Full report (PDF)</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Free-Rider-Project" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Course project for _ECON 5234, Introduction to Experimental Economics I_ (NTU, 2026; A+), as a team project. I led the experimental
implementation in Qualtrics, recruitment on Prolific, the data pipeline and the analysis.

## Question

People tend to put in less effort when they work in a group than when they work alone ("social loafing"). Does the way a group's
performance is scored change that? Earlier experiments compared scoring rules mostly in **public goods games**, where subjects contribute
money. We asked the same question with a **real-effort task**, where subjects contribute work.

Following Sheremeta (2011), we compared two rules:

- **Best-Shot (Max group):** everyone in the group is paid according to the **highest** score in the group. Prediction: a polarised,
  bimodal distribution of effort, since some try hard and others free ride.
- **Weakest-Link (Min group):** everyone is paid according to the **lowest** score. Prediction: a concentrated, unimodal distribution,
  since everyone has to pull their weight.

## Design

- **Task:** 90 seconds to type binary digit strings shown on screen, starting at 4 digits and growing to 18. Each correct answer earns one
  point.
- **Treatment:** subjects were randomly assigned to the Max or Min rule, then grouped at random into groups of five after the experiment.
- **Pay:** £0.30 for completing, plus £0.10 × the group's highest (Max) or lowest (Min) score as a bonus for every member.
- **Sample:** 201 subjects recruited on Prolific completed the main task, after a pilot session.
- **Analysis:** balance tests, OLS with and without controls, manipulation checks, quantile regressions, a Levene test for differences in
  spread (the hypothesis is about the shape of the distribution, not only the mean), distribution fits and a Monte Carlo power analysis.

## Results

The two treatments produced almost identical score distributions.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/free-rider/group_comparison.png" title="score distributions" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Scores in the Min (blue) and Max (red) groups: mirrored histograms (top) and overlapping densities (bottom).</div>

- Neither the baseline regression nor the model with education fixed effects (the only covariate that was imbalanced, p ≈ 0.012) shows a
  significant treatment effect, and the quantile regressions find none at any part of the distribution.
- Neither distribution shows the bimodality predicted for Best-Shot.
- The manipulation checks show that subjects did not perceive the scoring rule as salient.

**Power.** The effect size is small (Cohen's _d_ ≈ 0.14), and with this sample the study had only about 20% power to detect it. About
**766 subjects per group** would be needed for 80% power.

<div class="row justify-content-sm-center">
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/free-rider/power.png" title="power analysis" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Simulated power against total sample size, assuming normal or chi-square score distributions.</div>

## Why no effect?

We think two features of the design explain the null result. The experiment was **one-shot**, so subjects never learned how their
teammates performed and had no reason to adjust. And in a **real-effort task**, attention goes to doing the task rather than to strategy,
so the scoring rule may simply not register. A repeated design with feedback between rounds would be the natural next step.

**Tools:** Qualtrics, Prolific, Python (pandas, statsmodels, SciPy).
