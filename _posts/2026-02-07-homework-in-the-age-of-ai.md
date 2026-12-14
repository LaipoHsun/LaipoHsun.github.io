---
layout: post
title: "Homework in the age of AI: a game-theoretic look at effort and detection"
date: 2026-02-07 12:00:00+0800
description: Should a professor install an AI detector, and should they tell students? A signalling model of homework, AI use and detection, written with 洪瑜謙 and 薛涵文.
tags: [game theory, AI, education]
categories: [notes]
---

This is a summary of a game theory homework paper I wrote with 洪瑜謙 and 薛涵文 at NTU. AI help with homework has
gone from optional to everywhere. We asked two strategic questions about it, and modelled the classroom as a game between students, who
choose how much effort to put in and whether to use AI, and a professor, who chooses whether to use an AI detector.

## The model

A student of ability α produces homework quality

$$Q = \alpha\sqrt{e} + \beta e,$$

where _e_ is effort and β > 0 is the extra output from using AI (β = 0 without AI). Effort costs _c<sub>e</sub>_ per unit, and using AI
costs a fixed fee plus a learning loss γ. If the professor runs a detector and catches AI use, the grade is discounted by a factor
(1 − _d_).

## Question 1: should the professor reveal whether they use a detector?

Suppose the professor cares about how much effort students actually put in. Students who do not know whether a detector is on hold a
belief _p_ that it is. Solving the students' problem gives an effective AI productivity ρ = 1 − _pd_, and two effects of a higher _p_:

- students who still use AI work **less**, because detection eats into the return on their effort; and
- the ability threshold above which students choose AI rises, so more students give up AI and work alone.

Under the interiority condition _c<sub>e</sub>_ > β, expected effort falls as _p_ rises, so it is highest at _p_ = 0. **Announcing that
there is no detector maximises effort.** A detector only pays off if the professor also values grade accuracy or academic integrity for
their own sake.

## Question 2: should a student use AI?

We then let students of high and low ability decide whether to use AI, and the professor decide, after seeing the work, whether to pay
for detection. The professor installs a detector only when the expected loss from grade inflation outweighs its cost, so monitoring is
**selective rather than universal**. Which equilibrium arises (only the high-ability student uses AI, only the low-ability student does,
both, or neither) depends on whose AI gain survives the detection penalty. A detection mechanism that cuts the high-ability student's gain
more than the low-ability student's leads to an equilibrium in which only the low-ability student uses AI. Keeping students unsure whether
the detector is on can work better than monitoring all the time.

## Could AI have done this analysis?

As a final experiment we asked an AI to analyse a third question on its own: which grading rule (linear, curved or threshold-based)
makes students' effort match how much they value the homework. Its answer was a list of plausible observations with no model behind
them, which was a useful reminder that careful game-theoretic reasoning is still hard to automate.
