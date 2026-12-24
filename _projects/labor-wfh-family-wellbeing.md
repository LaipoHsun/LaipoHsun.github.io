---
layout: page
kind: paper
code: A3
line: applied
category: applied microeconomics
importance: 2
title: "Flexible Work, Happier Families?"
description: "Paper: home workers in Taiwan are happier than commuters, but the same worker's well-being barely changes after switching to working from home."
img: assets/img/projects/labor-econ/fig3_methods.png
github: https://github.com/JiangShiangHu/labor_term_paper
authors: "Jiang-Shiang Hu, <strong>Po-Hsun Lai</strong>, Seng-Tong Sio, Kuang-Lin Tung"
venue: "Term paper, Labor Economics II, Fall 2026"
pdf: /assets/pdf/projects/labor-wfh-family-wellbeing.pdf
figure_caption: "Figure 3 of the paper: the estimated association between working from home and each outcome under four methods, in standard deviations of the outcome with 95% confidence intervals. Hollow markers compare different workers; the solid dots (individual fixed effects) compare the same worker over time."
abstract: >-
  We study how working at one's own residence relates to work–family conflict and subjective well-being in Taiwan.
  Using five waves of the Panel Study of Family Dynamics (2016–2024), we find some suggestive evidence that working
  from home does reduce work–family conflicts and increase subjective well-being causally. With propensity score
  comparisons, home workers report greater happiness, higher job satisfaction, and less work-to-family conflict than
  matched commuters. With individual fixed effects, estimates for all four measures of well-being are close to zero,
  and neither conflict index changes significantly. However, using a difference-in-difference design, we do find the
  first entry of working from home do decrease the fatigue of work and increase the family-life satisfaction. We
  discuss the mechanisms, the heterogeneous effect, and the limitations in our paper.
---

<p class="paper-fulltitle">Full title: Flexible Work, Happier Families? The Effects of Work Flexibility on Family Conflict and Well-Being</p>

{% include paper_project.liquid %}

## Overview

### Research question

Flexible working arrangements are often presented as a way to improve workers' welfare, for example under Sustainable Development Goal 8 (decent work and economic growth), and Taiwan has recently issued guidelines on working hours outside the workplace. The evidence behind this view is mixed. Single-firm experiments find gains in job or life satisfaction, while observational studies, including those from the pandemic, find smaller and less stable changes. Existing Taiwanese work on work–family conflict uses cross-sectional samples and does not study flexible work.

We ask a narrower question: when Taiwanese workers report higher well-being while working from home, does that reflect **working from home itself**, or the kind of people, and the kind of jobs, that **select into** home-based work?

### Data and method

- **Data.** Five biennial waves (2016–2024) of the Panel Study of Family Dynamics (PSFD). We define working from home (WFH) as working at one's own residence, so the sample includes employees, the self-employed and family workers. In 2024, 271 of 4,346 workers (6.2%) worked from home.
- **Outcomes.** Four measures of subjective well-being asked in every wave (happiness, quality of life, job satisfaction, family-life satisfaction), and two directions of work–family conflict, work-to-family and family-to-work, asked in 2020 and 2024.
- **Comparing different workers.** Propensity score matching in 2024 pairs each home worker with a commuter of similar gender, age, education and region; we then repeat the matching within employment-type and family-structure cells.
- **Comparing the same worker.** Individual fixed-effects models use about 20,600 worker-years from 5,260 workers, 602 of whom change work location during the panel. A difference-in-differences comparison follows 387 workers around their first move into WFH against workers who always commute, and we test commuting time, working hours, housework, income and health as channels.

### Main findings

**1. Home workers in Taiwan are mostly not employees.** In 2024 only 1.7% of employees work from home, against 25.4% of the self-employed and employers and 21.4% of family workers; the self-employed and employers make up 54.9% of all home workers. The overall share stays between 6% and 9% from 2016 to 2024 and does not rise in 2020.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/labor-econ/fig1_wfh_share.png" title="Share of workers working from home" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Figure 1 of the paper: share of workers working from home by survey wave and employment type.</div>

**2. Compared with similar commuters, home workers look better off.** Matched home workers report 0.352 points higher happiness (1–7 scale), 0.164 points higher job satisfaction (1–4 scale) and 0.298 points less work-to-family conflict, most of it from being "too tired after work to do family duties" (−0.443). Within the same employment type, however, the job satisfaction gap falls to 0.052 and is no longer significant.

**3. Within the same worker, the well-being gaps disappear.** With individual fixed effects, all four well-being estimates are close to zero (happiness −0.001, standard error 0.045), and the 95% confidence intervals for happiness, job satisfaction and family-life satisfaction have upper bounds below the gaps between workers. Workers who later move into WFH were already somewhat happier and more satisfied with their jobs while still commuting. An event study around entry shows no diverging trend beforehand and no rise in happiness, quality of life or job satisfaction afterwards, which points to selection into home-based work.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/labor-econ/fig4_event_study.png" title="Event study around entry into WFH" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Figure 4 of the paper: event study around entry into WFH, with individual, year and region fixed effects; the reference period is two years before entry. Bars are 95% confidence intervals. Only family-life satisfaction rises at entry.</div>

**4. The clearest change on entry is on the family side.** Being too tired after work falls by 0.222 points within workers (significant at the 10% level), about three quarters of the gap between workers. Comparing the 32 workers who moved into WFH between 2020 and 2024 with always-commuters, after-work fatigue falls by 0.548 points and the work-to-family and family-to-work conflict indices by 0.431 and 0.225; these entrants reported no less conflict than commuters before switching. Family-life satisfaction rises by 0.068 points at entry (0.089 in the event study). The conflict results rest on two waves and few switchers, so they are suggestive rather than conclusive.

**5. Working from home brings gains and costs together.** Switching to WFH goes with 33.5 fewer minutes of daily commuting, 0.86 more hours of weekly housework and about 6% lower monthly income. For women, housework rises by 0.99 hours more than for men (significant at the 10% level). The shorter commute fits the drop in after-work fatigue; more housework and lower income may offset gains in overall well-being.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/labor-econ/table10_channels.png" title="What changes when workers move to WFH" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Table 10 of the paper: changes in commuting, working hours, housework, tutoring, income and self-rated health when workers move to WFH. Column (2) is the individual fixed-effects estimate; column (3) is the difference between women and men. Standard errors clustered by individual.</div>

### Implications

- **Happier home workers do not imply that working from home makes people happier.** Most of the cross-sectional well-being gap reflects who chooses to work from home. Policies justified by that gap may overstate what flexibility does for overall well-being.
- **The dependable gain is concrete and limited.** The most consistent change is less fatigue after work, in line with about half an hour of commuting saved each day. Flexibility in location may matter mainly by returning commuting time to family life.
- **Flexibility is not free.** Moving into WFH often coincides with leaving paid employment, lower earnings and more housework, and the extra housework falls more on women. Policies promoting flexible work should watch whether it shifts household work onto whoever stays at home.
- **Home-based work in Taiwan is mostly self-employment and family business.** The results describe long-standing, voluntary home-based work and do not transfer directly to employer-provided hybrid arrangements, which would need data on formal arrangements and frequency.

### Limitations

The survey records whether people work at their residence, not how often or under what formal arrangement. Most home workers are self-employed or family workers. Fixed effects remove only stable differences between workers, so changes that coincide with the switch, such as a change in employment type, can still affect the estimates. The conflict questions appear in two waves only, the fixed-effects conflict estimates rely on 115 switchers, and the conflict module consists mainly of employees.

## Author contributions

This is a four-author group project, with authors listed alphabetically. All four of us discussed the research design and the results together.

- **Jiang-Shiang Hu** managed the project and wrote the abstract, introduction and conclusion.
- **Po-Hsun Lai** prepared the data, wrote the code, ran the analysis and wrote up the results (Sections 4–6).
- **Seng-Tong Sio** wrote the literature review (Section 2) and the data section (Section 3).
- **Kuang-Lin Tung** prepared the appendix (available in the [GitHub repository](https://github.com/JiangShiangHu/labor_term_paper)) and revised the manuscript.

Jiang-Shiang Hu and Po-Hsun Lai chose the empirical strategy (matching, fixed effects and difference-in-differences) together.

## 中文摘要

- **研究問題**：在家工作的人比較快樂，是在家工作本身的效果，還是本來就比較快樂、或從事特定工作的人比較會選擇在家工作？
- **資料與方法**：華人家庭動態資料庫（PSFD）2016–2024 五波資料；以傾向分數配對比較條件相近的人，再以個人固定效果與差異中之差異比較同一個人在家工作前後。
- **主要結果**：與相近的通勤者相比，在家工作者較快樂、工作滿意度較高；但比較同一個人時，四項幸福感的變化都接近零。較明確的改變是下班後比較不累，同時伴隨通勤時間減少、家務增加與所得下降，女性增加的家務又比男性多。
- **社會意涵**：橫斷面上的幸福感差距主要反映選擇效果，以此推估彈性工作的效益可能過於樂觀；彈性工作的好處較具體也較有限，同時帶有所得與家務分工的代價。台灣的在家工作以自營與家庭事業為主，結果不宜直接套用到企業的混合辦公。
- **分工**：本文為四人分組報告，研究設計與結果由全體共同討論。Jiang-Shiang Hu 負責專案統籌，並撰寫摘要、引言與結論；賴伯熏負責資料處理、程式與分析，並撰寫結果（第 4–6 節）；實證策略（配對、固定效果、差異中之差異）由兩人討論後決定；Seng-Tong Sio 撰寫文獻回顧與資料說明（第 2–3 節）；Kuang-Lin Tung 負責附錄與修稿。

{% include paper_reader.liquid %}
