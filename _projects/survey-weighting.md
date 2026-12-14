---
layout: page
title: Weighting a non-probability online panel
description: "Write-up · PAPP-BART weights bring a 17-wave online panel in line with Taiwan's TEDS survey, cutting party-ID error by 62%."
img: assets/img/projects/survey-weighting/fig01_factorial.png
importance: 6
category: network
github: https://github.com/LaipoHsun/Non-prob-survey-integration
toc:
  sidebar: left
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Non-prob-survey-integration/blob/main/report/NTUWS_midterm_report_en.pdf" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Full report (PDF)</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Non-prob-survey-integration" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Research assistant project at the Social Network Study Lab, NTU (with Chih-Sheng Hsieh), August 2026 to present. This page summarises the
midterm report from October 2026.

## The problem

The NTU Web Survey (NTUWS) is an online panel that people choose to join. Online panels are fast, cheap and easy to repeat, which suits
tracking political attitudes over time, but the people who join them are not a random draw from the population. Respondents aged 60 or
older make up about **7.2%** of NTUWS but about **30.0%** of Taiwan's probability-based Election and Democratization Study (TEDS 2025).
Worse, people who differ in political leaning also differ in their willingness to take part. When selection is correlated with the outcome,
no sample size is large enough to remove the bias (Meng's "big data paradox").

So the question is: can we **weight** NTUWS so that it looks like the population, and can we show that the weights help on outcomes they
were not built to fix?

## Data

- **NTUWS:** 17 questionnaire waves from 2022 to 2026 with 14,870 panel members. I harmonised them into one row per person, reconciling
  party feeling-thermometer scales and party-identification wordings that changed across waves. The weighting sample has 10,888 rows
  (10,806 members).
- **TEDS 2025:** 2,607 respondents, used as the population benchmark.
- **Auxiliary variables:** sex, age, region and feeling thermometers toward the KMT, DPP and TPP. Party identification and presidential
  vote are **outcomes**, never used to build the weights.

## Method

I compare two weighting methods, each with two sets of auxiliary variables, in a 2×2 design:

- **Raking** adjusts weights until every variable's margin matches TEDS.
- **PAPP-BART** (Rafei, Flannagan & Elliott, 2020) uses Bayesian additive regression trees in two stages to estimate each person's
  probability of being in NTUWS, and weights by its inverse. Weights are bounded to 0.1–10 times the mean.

Accuracy is measured as the **total variation distance (TVD)** between the weighted NTUWS distribution and TEDS, in percentage points.

## Results

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/survey-weighting/fig01_factorial.png" title="2x2 comparison" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/survey-weighting/fig03_party_distribution.png" title="party identification" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: party-ID TVD against TEDS 2025 for each method and set of auxiliary variables (unweighted: 17.16). Right: party identification in TEDS, unweighted NTUWS and PAPP-BART-weighted NTUWS.</div>

| Specification                           | Party-ID TVD | Gap closed | Effective _n_ |
| --------------------------------------- | -----------: | ---------: | ------------: |
| Unweighted                              |        17.16 |          — |        10,888 |
| Raking (demographic)                    |        13.59 |      20.8% |         5,376 |
| Raking (demographic + political)        |        10.44 |      39.2% |         4,659 |
| PAPP-BART (demographic)                 |        13.87 |      19.2% |         5,415 |
| **PAPP-BART (demographic + political)** |     **6.59** |  **61.6%** |         4,139 |

**Political information matters more than the algorithm.** With demographics alone the two methods perform about the same. Adding the three
party thermometers helps both, and helps PAPP-BART most.

**The gains carry over to outcomes the weights never saw.** The TVD of the 2024 presidential vote against TEDS falls from 25.29 to 8.03,
and the 2020 vote from 9.77 to 5.39. Re-estimating with one thermometer left out, the held-out thermometer still moves closer to TEDS
(by 4.30, 1.66 and 1.39 points for the KMT, DPP and TPP).

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/survey-weighting/fig05_vote2024.png" title="2024 vote" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/survey-weighting/fig07_holdout.png" title="held-out thermometers" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: 2024 presidential vote before and after weighting. Right: TVD reduction for each thermometer when it is left out of the weighting model.</div>

**The result is stable.** For party ID and both presidential votes, the 95% interval for the TVD reduction stays above zero under a
fixed-weight bootstrap, BART posterior draws and a bootstrap that re-estimates the weights. A simulation study with three selection
mechanisms shows when each method helps.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/survey-weighting/fig09_simulation.png" title="simulation" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Simulation: party-ID TVD when selection depends on demographics only, also on thermometers, or also on party ID itself.</div>

## Limits and next steps

- **Cost in precision.** The effective sample size drops to 4,139, and weight dispersion raises standard errors by about 6% compared with
  raking on the same variables.
- **Remaining bias.** KMT and DPP identifiers are still under-represented after weighting (DPP by 4.1 points).
- **Uneven gains by age.** The TVD for respondents aged 60+ falls from 20.76 to 8.77, but for ages 20–29 it rises from 6.76 to 9.85.
- **Benchmark year.** TEDS 2024 and 2025 differ by 14.2 points in party ID on their own, so the choice of benchmark year may matter more
  than the method. Comparing the two years is the next step.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/survey-weighting/figA2_age_party.png" title="party ID by age" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Party identification by age group in TEDS, unweighted NTUWS and weighted NTUWS.</div>

The individual-level data are not public; the repository contains the code, aggregate figures and reports.
