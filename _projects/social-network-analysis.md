---
layout: page
title: Statistical models of social networks
description: "Short · Four analyses with spatial peer-effect models, ERGMs, latent-space models and SAOMs, revised after the course."
img: assets/img/projects/sna/dolphin.png
importance: 7
category: network
github: https://github.com/LaipoHsun/Social-Network-Analysis
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Social-Network-Analysis" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code and four reports</a>
</p>

Four analyses from the graduate course _Econ 7217, Social Network Analysis_ (NTU, 2026; A+). The instructor set the questions and data; the
data preparation, model specification, estimation, diagnostics and interpretation are mine. I revised the reports after the course to
remove claims the models could not support and to add the missing diagnostics.

| Analysis           | Question                                                      | Models                                    | Main result                                                         |
| ------------------ | ------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------- |
| 1. Descriptives    | How is a 16,706-author co-authorship network structured?      | Centrality, components, assortativity     | Giant component holds 88.9% of authors; degree assortativity +0.235 |
| 2. Peer effects    | Does a student's GPA move with their friends' GPA?            | SAR, spatial Durbin, impact decomposition | ρ̂ = 0.49–0.54, but not identified as influence                      |
| 3. Tie formation   | Do dolphin ties come from latent proximity or other ties?     | Latent space, latent cluster, ERGM        | Strong closure (GWESP +1.03); the model misses geodesic distances   |
| 4. Co-evolution    | Do adolescents pick similar friends, or become like them?     | Stochastic actor-oriented models (RSiena) | Selection detected; influence not detected, and underpowered        |

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/sna/dolphin.png" title="dolphin network" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/sna/latent.png" title="latent positions" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Analysis 3. Left: the Lusseau dolphin network coloured by Louvain community. Right: latent positions from a three-cluster latent space model.</div>

The thread through all four: observations on a network are not independent, and each model class handles that dependence differently.
Spatial models treat the network as fixed, ERGMs model how ties form, and only the co-evolution model can try to separate selection from
influence, which needs far more data than a single classroom.

**Tools:** R (igraph, statnet, latentnet, RSiena, spatialreg).
