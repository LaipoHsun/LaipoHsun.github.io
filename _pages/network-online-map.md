---
layout: page
permalink: /network-online-map/
title: network online map
description: Interactive websites you can open and explore. Each one runs in the browser; the interfaces are in Traditional Chinese.
nav: true
nav_order: 2
---

<style>
  .map-entry { padding: 0.5rem 0 1.5rem; border-bottom: 1px solid var(--global-divider-color); margin-bottom: 1.5rem; }
  .map-entry:last-child { border-bottom: none; }
  .map-entry .btn { margin: 0 0.4rem 0.4rem 0; }
</style>

<div class="map-entry" markdown="1">

## Taiwan economics collaboration map

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://laipohsun.github.io/taiwan-economics-collaboration/output/html/collaboration_map.html" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the map</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/taiwan-economics-collaboration" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Who works with whom in Taiwan's economics research community? The map follows two kinds of collaboration from 2015 to 2026, writing a
paper together and working on the same NSTC project, among **520 economists at 27 institutions**, and places both networks on a map of
their institutions. Part of my work at the Social Network Study Lab, NTU (see [Research](/research/#work-in-progress)).

{% include figure.liquid loading="eager" path="assets/img/projects/taiwan-econ/network.png" title="collaboration network" class="img-fluid rounded z-depth-1" %}

<div class="caption">The 2015–2025 co-authorship network among roster economists, coloured by institution (left) and by detected community (right).</div>

**What you can do:** pick a year range and switch between co-authored papers and shared projects; click a county or an institution to see
its researchers and partners; open a researcher to see their co-authors, papers, projects and source links; search for people,
institutions or counties.

</div>

<div class="map-entry" markdown="1">

## NTU transfers, double majors and minors

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://laipohsun.github.io/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU/" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the page</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Which NTU departments do students try to leave, and where do they want to go? **2,320 application records** (academic years 91–114) for
department transfers, double majors and minors, collected from the PTT DoubleMajor board and a voluntary sharing form, form a directed
network of 62 departments: each edge runs from a student's home department to the department they applied to.

<div class="row">
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ntu-flow/network.png" title="department network" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ntu-flow/college_flow.png" title="college flows" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: the department network; grey circles mark communities of departments with dense application traffic. Right: application flows between colleges.</div>

**What you can do:** choose a department to see where its applicants come from and where its students apply; click a path to read each
application's year, outcome, GPA, related courses and notes.

</div>

<div class="map-entry" markdown="1">

## Network Online Lab

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://laipohsun.github.io/Network_Online_Lab/" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the lab</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Network_Online_Lab" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

An interactive course that teaches the mathematics of social networks, and what it means for economics and sociology, through scenes from
NTU student life, animated characters and real research data. Nine chapters: degree, bipartite networks, triadic closure, small worlds,
the friendship paradox, the strength of weak ties, centrality, communities and contagion.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/network-lab/ch6.jpg" title="weak ties chapter" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/network-lab/ch4.jpg" title="small world chapter" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: the weak-ties chapter. Right: the small-world chapter, where rewiring a ring lattice shortens the average path length.</div>

</div>
