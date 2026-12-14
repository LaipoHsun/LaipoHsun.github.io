---
layout: page
permalink: /network-online-map/
title: network online map
description: The orange line. Interactive websites that run in the browser; their interfaces are in Traditional Chinese.
nav: true
nav_order: 2
---

<div class="map-entry" markdown="1">

<h2 class="section-sign" id="taiwan-economics-collaboration-map"><span class="station line-maps">O1</span> Taiwan economics collaboration map</h2>

<p class="action-row">
  <a class="btn btn-primary" role="button" href="https://laipohsun.github.io/taiwan-economics-collaboration/output/html/collaboration_map.html" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the map</a>
  <a class="btn" role="button" href="https://github.com/LaipoHsun/taiwan-economics-collaboration" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

The map covers **520 economists at 27 institutions** in Taiwan and two kinds of collaboration between 2015 and 2026: co-authoring a paper
and working on the same NSTC project. It places both networks on a map of the researchers' institutions. I built it at the Social Network
Study Lab, NTU; the underlying study is listed under [Work in Progress](/research/#work-in-progress).

<a class="shot" href="https://laipohsun.github.io/taiwan-economics-collaboration/output/html/collaboration_map.html" target="_blank" rel="noopener"><img src="{{ '/assets/img/projects/taiwan-econ/map_screenshot.jpg' | relative_url }}" alt="Network view of National Taiwan University in the collaboration map" loading="lazy"></a>

<div class="caption">The network view for National Taiwan University. Its 63 faculty members form the inner ring, grouped by department; partner institutions form the outer ring, with institutions abroad in orange.</div>

**What you can do.** Pick a year range and switch between co-authored papers and shared projects. Click a county or an institution to see
its researchers and partners. Open a researcher to see their co-authors, papers, projects and source links. Search by person,
institution or county.

</div>

<div class="map-entry" markdown="1">

<h2 class="section-sign" id="ntu-transfers-double-majors-and-minors"><span class="station line-maps">O2</span> NTU transfers, double majors and minors</h2>

<p class="action-row">
  <a class="btn btn-primary" role="button" href="https://laipohsun.github.io/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU/" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the page</a>
  <a class="btn" role="button" href="https://github.com/LaipoHsun/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

The page shows which NTU departments students apply to leave and where they apply to go. It is built from **2,320 application records**
for department transfers, double majors and minors (academic years 91–114), collected from the PTT DoubleMajor board and a voluntary
sharing form. Each edge of the directed network runs from a student's home department to the department applied to.

<a class="shot" href="https://laipohsun.github.io/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU/" target="_blank" rel="noopener"><img src="{{ '/assets/img/projects/ntu-flow/page_screenshot.jpg' | relative_url }}" alt="Overview of the NTU application network" loading="lazy"></a>

<div class="caption">The overview of all application types: 2,153 records on 797 paths between departments, coloured by college.</div>

**What you can do.** Filter by application type and direction. Choose a department to see where its applicants come from and where its
students apply. Click a path to read each application's year, outcome, GPA, related courses and notes.

</div>

<div class="map-entry" markdown="1">

<h2 class="section-sign" id="network-online-lab"><span class="station line-maps">O3</span> Network Online Lab</h2>

<p class="action-row">
  <a class="btn btn-primary" role="button" href="https://laipohsun.github.io/Network_Online_Lab/" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the lab</a>
  <a class="btn" role="button" href="https://github.com/LaipoHsun/Network_Online_Lab" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

An interactive course on the mathematics of social networks and its uses in economics and sociology. Each chapter is set in NTU student
life, with animated characters and real research data. The nine chapters cover degree, bipartite networks, triadic closure, small
worlds, the friendship paradox, the strength of weak ties, centrality, communities and contagion.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/network-lab/ch6.jpg" title="weak ties chapter" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/network-lab/ch4.jpg" title="small world chapter" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: the weak-ties chapter. Right: the small-world chapter, in which rewiring a ring lattice shortens the average path length.</div>

</div>
