---
layout: page
title: NTU transfers, double majors and minors
description: "Interactive · A directed network of 2,320 applications between NTU departments: where students come from and where they go."
img: assets/img/projects/ntu-flow/network.png
importance: 4
category: network
github: https://github.com/LaipoHsun/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://laipohsun.github.io/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU/" target="_blank" rel="noopener"><i class="fa-solid fa-play"></i> Open the interactive page</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Directed-Network-Graph-Double-Majors-Minors-and-Transfers-at-NTU" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

Which NTU departments do students try to leave, and where do they want to go? I collected **2,320 application records** (academic years
91–114) for department transfers, double majors and minors from the PTT DoubleMajor board and a voluntary sharing form, and turned them into
a directed network: each department is a node, and each edge runs from a student's home department to the department they applied to,
weighted by the number of applications.

### Try it

The page is in Traditional Chinese.

- Choose a department to see which departments its applicants come from and where its own students apply.
- Click a path to read each application: year, outcome, GPA, related courses and the applicant's notes.

<div class="row">
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ntu-flow/network.png" title="department network" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ntu-flow/college_flow.png" title="college flows" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Left: the department network, where grey circles mark communities of departments with dense application traffic. Right: application flows between colleges.</div>

### The network

| Network            | Departments | Directed edges | Applications |
| ------------------ | ----------: | -------------: | -----------: |
| All                |          62 |            797 |        2,153 |
| Department transfer |          58 |            345 |          768 |
| Double major       |          61 |            476 |          871 |
| Minor              |          52 |            317 |          514 |
