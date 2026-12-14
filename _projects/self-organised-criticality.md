---
code: P2
line: physics
layout: page
title: Self-organised criticality
description: "Write-up: the same threshold dynamics simulated as sandpile avalanches, production-network cascades and Bak–Sneppen evolution."
img: assets/img/projects/soc/fig2_avalanche_dist.png
importance: 1
category: physics
github: https://github.com/LaipoHsun/Self-Organised-Criticality
toc:
  sidebar: left
---

<p class="action-row">
  <a class="btn btn-primary" role="button" href="{{ '/assets/pdf/projects/soc_term_paper.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Read the report (PDF)</a>
  <a class="btn" role="button" href="https://github.com/LaipoHsun/Self-Organised-Criticality" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Term paper for the graduate course _Introduction to Nonlinear Dynamics_ (NTU, A+), written with Pin-Ruei Huang. I wrote the sections on
the BTW sandpile and the production-network economy and the supplementary Bak–Sneppen model, including all of the figures on this page;
Pin-Ruei wrote the background on power laws and the section on the Manna model. The full paper is at the bottom of this page.

## Why power laws?

Earthquake magnitudes, cotton-price swings and extinction events all follow power laws: plotted on log–log axes, their size distributions
are straight lines, with no typical size. Ordinary critical phenomena only produce power laws when a parameter such as temperature is tuned
exactly to a critical point. **Self-organised criticality** (SOC), introduced by Bak, Tang and Wiesenfeld in 1987, proposes a different
route: a system that is driven slowly and relaxes quickly can settle into a critical, scale-free state _on its own_, with no tuning.

We simulate this mechanism in three settings: physics, economics and evolution. In each we check the same signatures: a stationary state
reached without tuning, avalanches spanning several orders of magnitude, finite-size scaling collapse, heavy-tailed aggregate
fluctuations, and long calm periods broken by sudden bursts.

## 1. Physics: the Bak–Tang–Wiesenfeld sandpile

Grains are dropped one at a time on a grid. A site holding four or more grains topples and passes one grain to each neighbour, and the
neighbours may topple in turn. Grains fall off the open edges. Each drop triggers an **avalanche**, and I record its size, area and
duration.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/soc/fig11_btw_setup.png" title="BTW setup" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">The BTW model: slow drive on a grid with open boundaries, the toppling rule, and the separation of time scales between driving and relaxation.</div>

Without tuning, the mean height settles at ⟨z⟩ ≈ 2.1. Avalanche size, area and duration follow power laws over about two decades, with
exponents τ ≈ 1.06–1.09. Rescaling by system size collapses the distributions for _L_ = 16, 32 and 64 onto one curve (τ ≈ 1.2,
_D_ ≈ 2.75). The collapse is consistent with a critical state; a straight line on one system size alone would not show this.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/soc/fig2_avalanche_dist.png" title="avalanche distributions" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/soc/fig3_fss_collapse.png" title="finite-size collapse" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: power-law distributions of avalanche size, area and duration. Right: raw distributions for three system sizes and their finite-size scaling collapse.</div>

## 2. Economics: cascades in a production network

Made directed, the same toppling rule becomes a layered production network (after Bak, Chen, Scheinkman and Woodford). Final demand
arrives at the top. A producer that runs out of stock orders from its two suppliers below and produces two units, so one demand shock can
cascade down the supply chain.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/soc/fig14_econ_setup.png" title="production network" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">The directed production network and the producer rule: orders flow down, goods flow up.</div>

A single shock produces cascades with an exponent near −1.25 (theory: −4/3). Summed into weekly output, the SOC economy shows rare large
crashes on a calm background. Its fluctuations have a heavy, Lévy-like tail that lies above the tail of an equilibrium economy with
Gaussian fluctuations (right panel below). In this model, **large downturns come from the economy's own dynamics** rather than from large
outside shocks.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/soc/fig15_gnp_series.png" title="GNP series" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/soc/fig7_levy_vs_gauss.png" title="Levy vs Gaussian" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: punctuated aggregate output and its rank–size plot. Right: the SOC economy's heavy tail against an equilibrium economy with Gaussian fluctuations.</div>

## 3. Evolution: the Bak–Sneppen model

Species sit on a ring, each with a fitness. At every step the least-fit species and its two neighbours receive new random fitnesses.
Without tuning, fitnesses self-organise above a threshold f<sub>c</sub> ≈ 0.667. Activity arrives in power-law avalanches, with long
periods of stasis broken by bursts of change, as in punctuated equilibrium.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/soc/fig9_bs_avalanches.png" title="Bak-Sneppen avalanches" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/soc/fig10_punctuated.png" title="punctuated equilibrium" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: the power-law distribution of coevolutionary avalanches. Right: space–time activity, with local stasis punctuated by global bursts.</div>

## Caveats

Exponents come from straight-line fits on log-binned histograms over a hand-chosen range. They are transparent diagnostics, not
maximum-likelihood estimates, and with two decades of scaling they support "consistent with a power law" rather than a precise exponent.

**Tools:** Python, NumPy, Matplotlib, Jupyter.

## Read the paper

<object class="pdf-reader" data="{{ '/assets/pdf/projects/soc_term_paper.pdf' | relative_url }}" type="application/pdf" width="100%">
  <p>Your browser cannot display the PDF here. <a href="{{ '/assets/pdf/projects/soc_term_paper.pdf' | relative_url }}">Download the paper</a> instead.</p>
</object>
