---
# Copy this file to _projects/<short-name>.md (for example _projects/education-econ.md) and fill in every line.
# Lines starting with # are notes; you can delete them.
layout: page
kind: paper
code: A2                                  # station code: A2, A3, ... for applied micro
line: applied                             # applied | physics | economics
category: applied microeconomics          # must match a line on the projects page
importance: 1                             # order inside the line: 1 first, 2 second
title: Short title shown on the card and page
description: "Paper: one sentence on the question and the main finding."
img: assets/img/projects/<short-name>/main.png      # main figure (PNG, at least 1600 px wide)
github: https://github.com/LaipoHsun/<repo-name>    # the paper's own repository
authors: "<strong>Po-Hsun Lai</strong>"             # add co-authors after it, e.g. "<strong>Po-Hsun Lai</strong> and A. Chen"
venue: "Term paper, Labor Economics II, National Taiwan University, 2026."
pdf: /assets/pdf/projects/<short-name>.pdf          # the paper itself
figure_caption: "One sentence on what the main figure shows."
abstract: >-
  Paste the abstract here. Keep every line indented by two spaces.
  It can run over several lines.
---

{% include paper_project.liquid %}

{% include paper_reader.liquid %}
