---
layout: page
title: Sunk-cost experiment in oTree
description: "Short · A browser-based replication of a sunk-cost experiment: does paying more upfront make people work longer?"
# img: assets/img/projects/sunk-cost/task.png   # uncomment once a screenshot is added
importance: 3
category: experimental economics
github: https://github.com/LaipoHsun/Sunk-Cost-Paper-Reproduce-otree-Python
---

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/LaipoHsun/Sunk-Cost-Paper-Reproduce-otree-Python" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</p>

I implemented an experiment from Jain and Chen (2022), _Sunk Cost Bias and Time Inconsistency_ (Management Science), as a working
browser-based study in oTree. The research question and materials come from the published study; the implementation is mine. The
participant interface is in Traditional Chinese and uses TWD.

**Question.** Does a larger upfront payment create a stronger sunk-cost effect, so that people keep working longer on a task with a delayed
reward?

**Flow.**

1. Random assignment to paying 1 or 3 units upfront, and payment instructions.
2. A comprehension check.
3. Up to nine incentivised attention tasks: find the words in an English paragraph that match a letter pattern (for example, "e + any
   letter + vowel"). Each correct word earns 0.35 units, and participants may quit after any round.
4. A post-experiment survey on regret and time preferences, then a payoff summary.

{% comment %}
Screenshot: put the file at assets/img/projects/sunk-cost/task.png, then remove this comment block's markers.
<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/sunk-cost/task.png" title="task screen" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">The attention task as participants see it.</div>
{% endcomment %}

**What I built.**

- Participant-level random assignment and a multi-round oTree app with early exit.
- A scoring routine that accepts flexible input and gives credit for each valid occurrence of a word only once.
- Incentive and payoff calculation carried across apps, with participant feedback.
- Browser-side safeguards that discourage copying, switching windows and using outside tools during the task.

**Tools:** oTree, Python, HTML/JavaScript.
