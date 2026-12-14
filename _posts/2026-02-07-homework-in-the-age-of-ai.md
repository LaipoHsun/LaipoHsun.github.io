---
layout: post
title: "Homework in the age of AI: a game-theoretic model of effort and detection"
date: 2026-02-07 12:00:00+0800
description: Should a professor use an AI detector, and should students be told? A signalling model of homework, AI use and detection, written with 洪瑜謙 and 薛涵文.
tags: [game theory, AI, education]
categories: [notes]
---

This post summarises a game theory homework paper I wrote with 洪瑜謙 and 薛涵文 at NTU. The full paper is at the bottom of the page, with
our student IDs blacked out. We model a class as a game: each student chooses how much effort to put in and whether to use AI, and the
professor chooses whether to use an AI detector.

## The model

A student of ability α produces homework of quality

$$Q = \alpha\sqrt{e} + \beta e,$$

where _e_ is effort and β > 0 is the extra output from using AI (β = 0 without AI). Effort costs _c<sub>e</sub>_ per unit. Using AI costs
a fixed fee plus a learning loss γ. If the professor runs a detector and catches AI use, the grade is multiplied by (1 − _d_).

## Question 1: should the professor reveal whether a detector is in use?

Suppose the professor cares about how much effort students put in. Students who do not know whether a detector is on hold a belief _p_
that it is. Solving the students' problem gives an effective AI productivity ρ = 1 − _pd_. A higher _p_ has two effects:

- students who still use AI work **less**, because detection lowers the return on their effort; and
- the ability threshold above which students choose AI rises, so more students work without AI.

Under the interiority condition _c<sub>e</sub>_ > β, expected effort falls as _p_ rises and is highest at _p_ = 0. In this model,
**announcing that there is no detector maximises effort**. A detector pays off only if the professor also values grade accuracy or
academic integrity in its own right.

## Question 2: should a student use AI?

Next, students of high and low ability decide whether to use AI, and the professor decides whether to pay for detection. The professor
installs a detector only when the expected loss from grade inflation exceeds its cost, so in equilibrium monitoring is **selective rather
than universal**. Which equilibrium arises depends on whose AI gain survives the detection penalty: only the high-ability student uses AI,
only the low-ability student does, both do, or neither does. If detection cuts the high-ability student's gain by more than the
low-ability student's, the equilibrium in which only the low-ability student uses AI is preferred. Keeping students unsure whether the
detector is on can be more efficient than monitoring all the time.

## Could AI have done this analysis?

Finally, we asked an AI to analyse a third question on its own: which grading rule (linear, curved or threshold-based) makes students'
effort match how much they value the homework. It returned a list of plausible observations without a model behind them. In our
assignment, the game-theoretic analysis was the part the AI could not do.

<p class="action-row">
  <a class="btn btn-primary" role="button" href="{{ '/assets/pdf/blog/homework_in_the_age_of_ai.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Open the paper (PDF)</a>
</p>

<object class="pdf-reader" data="{{ '/assets/pdf/blog/homework_in_the_age_of_ai.pdf' | relative_url }}" type="application/pdf" width="100%">
  <p>Your browser cannot display the PDF here. <a href="{{ '/assets/pdf/blog/homework_in_the_age_of_ai.pdf' | relative_url }}">Download the paper</a> instead.</p>
</object>
