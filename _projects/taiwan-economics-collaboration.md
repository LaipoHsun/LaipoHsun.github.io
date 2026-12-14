---
layout: page
title: Taiwan economics collaboration map
description: "Interactive · Who writes papers and shares grants with whom among Taiwan's 520 economists, 2015–2026."
img: assets/img/projects/taiwan-econ/network.png
importance: 3
category: network
github: https://github.com/LaipoHsun/taiwan-economics-collaboration
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://laipohsun.github.io/taiwan-economics-collaboration/output/html/collaboration_map.html" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the interactive map</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/taiwan-economics-collaboration" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Who works with whom in Taiwan's economics research community, and how do those connections spread across institutions? The map follows two
kinds of collaboration from 2015 to 2026, **writing a paper together** and **working on the same NSTC research project**, and places both
networks on a map of the institutions where the researchers work. Part of my work at the Social Network Study Lab, NTU (with Chih-Sheng Hsieh).

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/taiwan-econ/network.png" title="collaboration network" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">The 2015–2025 co-authorship network among roster economists, coloured by institution (left) and by detected community (right).</div>

### Try it

The interface is in Traditional Chinese.

- Pick a year range within 2015–2026 and switch between co-authored papers and shared NSTC projects.
- Click a county to see its institutions, researchers and main partner regions, or click an institution to list its members.
- Open a researcher to see their co-authors grouped by institution, their papers and projects, and links to the original sources.
- Search for researchers, external co-authors, institutions (including those abroad) or counties.

### What went into it

- A roster of **520 researchers at 27 institutions**, built from Ministry of Education listings and department pages.
- **12,683 publication entries** and **5,375 NSTC project records** from NSTC researcher profiles, enriched with OpenAlex.
- Every author of the 5,092 papers from 2015–2026 was disambiguated, which adds **3,657 external co-authors** at **634 geocoded institutions**.
- The networks contain **9,679 distinct co-author pairs** and 145 researcher pairs linked by shared projects.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/taiwan-econ/over_time.png" title="collaboration over time" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">How collaboration changed from 2015 to 2025: papers per year, authors per paper and the share of papers with external co-authors.</div>
