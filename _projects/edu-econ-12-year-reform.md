---
layout: page
kind: paper
code: A2
line: applied
category: applied microeconomics
importance: 1
title: 十二年國教改革與教育代間傳遞
description: "Paper：十二年國教改變了高中入學方式，但家庭背景帶來的升學差距在改制前後沒有顯著變化。"
img: assets/img/projects/edu-econ/table5.png
github: https://github.com/LaipoHsun/Edu-Econ-education-reform-analysis
authors: "<strong>賴伯熏</strong>、羅聖祈"
venue: "Term paper, Education Economy, Fall 2026"
pdf: /assets/pdf/projects/edu-econ-12-year-reform.pdf
figure_caption: "論文表 5：家庭背景高一個標準差時，子女就讀普通高中與一般大學的機率高出幾個百分點，並比較改制前後的差異。括號內為標準誤。"
abstract: >-
  本文探討十二年國民基本教育（十二年國教）實施前後，家庭背景與子女升學機會的關聯是否改變。本文使用華人家庭動態資料庫（PSFD）的親子連結資料，比較1993–2003
  學年世代就讀普通高中與就讀一般大學的情形，並以父母教育、家戶收入排名及父母職業衡量家庭背景。結果顯示，改制前後與家庭背景相關的升學差距沒有顯著變化。將改制後分為頭兩屆（2014–15
  年升高中）與後三屆時，父母教育與就讀普通高中的關聯在頭兩屆較高、後三屆下降，父母職業的關聯則在後三屆上升；三項背景合計的升學差距在頭兩屆下降、後三屆上升，相對於改制前皆不顯著，熟悉制度的家庭在改制初期取得優勢的預期並未出現。就讀一般大學的升學差距在各時期皆無顯著變化。拆解升學差距後發現，改制後父母教育在就讀普通高中上的差距幾乎都可由會考成績解釋，一般大學的升學差距則大多經由是否就讀普通高中形成。家庭背景的影響在國中畢業以前已反映在學業成績上，十二年國教調整分發程序後，學生仍大致依成績分發，升學差距因此維持不變。這意味著入學規則一致不等於升學機會相近，評估教育機會是否更加平等，需要同時考量學生進入分發前累積的學業條件，以及高中分流對後續升學的影響。
---

<p class="paper-fulltitle">完整標題：十二年國教改革與教育代間傳遞：入學制度改變後，家庭背景的升學差距為何未見改變</p>

{% include paper_project.liquid %}

## 研究簡介

### 研究問題

2014 年上路的十二年國教，以免試入學、國中教育會考與志願序取代過去依基測分數分發的方式。改革前後，社會上一直有兩種相反的擔心與期待：一方認為規則變複雜了，熟悉制度、資訊較多的家庭會在志願選填上占便宜；另一方則期待考試的份量降低之後，靠密集補習累積的優勢會減弱。

我們想回答的不是整體升學率有沒有提高，而是**家庭背景帶來的升學差距有沒有改變**：在其他條件相同時，家庭背景好一個標準差的孩子，就讀普通高中或一般大學的機率高出多少，這個差距在改制前後是否不同。

### 資料與方法

- **資料**：華人家庭動態資料庫（PSFD）的親子連結資料。子女回報自己讀的高中類型與是否讀一般大學，父母回報自己的教育、收入與職業。分析範圍是 1993–2003 學年世代，共 778 位子女、503 個家戶；改制前 443 人，改制後 335 人。
- **家庭背景**：父母教育（父母兩人中較高者的教育年數）、家戶收入在同輩家庭中的排名，以及父母職業，三項都換算成標準差單位。
- **估計**：以線性機率模型比較改制前後的升學差距，控制學年世代與父母世代固定效果；再把改制後分成頭兩屆與後三屆，檢查是否有改制初期的適應期。
- **拆解**：用 Gelbach（2016）的方法，計算升學差距中有多少經由父母期望、會考成績，或是否就讀普通高中形成。

### 主要發現

**1. 升學差距本身很大。** 父母教育高一個標準差（約 2.6 年），子女就讀普通高中的機率高 13.2 個百分點，就讀一般大學高 13.3 個百分點。以樣本中約四成的普通高中就讀率來看，這大約是三分之一。

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/edu-econ/fig2_raw_rates.png" title="依父母學歷的升學比例" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">論文圖 2：依父母最高學歷分組的原始升學比例。父母為大學以上與高中職以下的子女，就讀普通高中的比例相差約 50 個百分點，改制前後都是如此。</div>

**2. 改制前後，差距沒有可辨識的變化。** 父母教育的普通高中差距由改制前的 14.0 個百分點變為改制後的 11.9 個百分點，差異 −2.1（標準誤 4.8），並不顯著；三項家庭背景的聯合檢定 p 值，普通高中為 .83，一般大學為 .89。我們也沒有看到熟悉制度的家庭在改制初期先取得優勢的跡象：三項背景合計的差距在頭兩屆反而下降，後三屆回升，兩者相對於改制前都不顯著。

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/edu-econ/fig3_cohorts.png" title="各世代的升學差距" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">論文圖 3：父母教育的升學差距在各世代組的變化，以 1997–98 世代為基準；虛線右側為改制後，線段為 95% 信賴區間。</div>

**3. 差距不變的原因在成績與分流。** 改制後，父母教育在就讀普通高中上的 9.9 個百分點差距中，有 9.6 個百分點可由會考成績解釋：會考成績相同的學生之間，父母教育與就讀普通高中幾乎不再相關。一般大學的差距則約八成經由是否就讀普通高中形成。換句話說，家庭背景的影響在國中畢業前就已經反映在成績上，十二年國教換了一套分發程序，但學生仍大致依成績分發，差距也就延續下去。

### 社會意涵

這份研究把十二年國教放回整條升學路徑中檢視：從國中的學習，到 15 歲的高中分流，再到大學入學。結果顯示，改革前後公共討論中的兩種看法，都可能高估了入學規則對教育不平等的作用。

- **入學規則對所有人一致，不等於升學機會相近。** 只要學生進入分發時的成績仍與家庭背景緊密相關，任何以成績為主要依據的分發方式，都會把這份差距延續下去。
- **不平等主要形成在分發之前。** 家庭背景的差異在國中階段就已轉化為會考成績的差距；等到填志願時，多數差距早已確定。
- **15 歲的分流影響後續的大學入學。** 一般大學的升學差距大多承接自高中分流，就讀高職的學生之後進入一般大學的機會明顯較少。

因此，若要縮小與家庭背景相關的升學差距，政策的重心或許不在於再調整一次入學規則，而在於改善弱勢學生在國中階段的學習條件，並讓高職學生在分流之後仍有進入一般大學的管道。

### 研究限制

會考、免試入學與志願序同時上路，我們無法分開各項措施的作用；資料沒有改制前的基測成績；樣本規模下的最小可偵測效果約為 13 到 14 個百分點，足以排除差距加倍或消失，但無法排除較小的變化；拆解結果是統計上的分配，不代表因果效果；我們也只比較學生進入哪一個軌道，沒有觀察同一軌道內學校層級的差異。

## English summary

**Question.** Taiwan's 12-Year Basic Education reform (2014) replaced score-based high-school allocation with test-free admission, the Comprehensive Assessment Program (CAP) for junior-high students and ranked school preferences. One side of the public debate expected well-informed families to gain from the new, more strategic rules; the other expected a smaller role for exams to narrow family-background gaps. We ask whether the gap in educational attainment associated with family background changed after the reform: how much more likely a child from a family one standard deviation higher in background is to attend an academic high school or a general university.

**Data and method.** We use parent–child linked data from the Panel Study of Family Dynamics (PSFD) for the 1993–2003 school-year cohorts (778 children in 503 households; 443 before and 335 after the reform). Family background is measured by parental education, household income rank and parental occupation. We estimate linear probability models with cohort and parent-cohort fixed effects, compare the first two reform cohorts with the next three, and use a Gelbach (2016) decomposition to see how much of each gap runs through parental expectations, CAP scores and academic-track high school.

**Findings.** A one-standard-deviation increase in parental education (about 2.6 years) raises the probability of attending an academic high school by 13.2 percentage points and a general university by 13.3 points. These gaps show no detectable change after the reform: the high-school gap for parental education moves from 14.0 to 11.9 points (difference −2.1, standard error 4.8), and joint tests across the three background measures give p = .83 for high school and p = .89 for university. We find no sign that families familiar with the system gained an early advantage: the combined gap fell in the first two reform cohorts and rose in the next three, neither significantly different from before. After the reform, CAP scores account for 9.6 of the 9.9-point high-school gap in parental education, and about 80% of the university gap runs through whether the child attended an academic high school.

**Why it matters.** Family background shapes test scores before students reach the allocation stage, and the reform changed the allocation procedure, not those scores. Identical admission rules therefore did not produce similar chances: inequality is largely formed before allocation and carried forward by tracking at age 15. Narrowing these gaps is more likely to depend on improving the learning conditions of disadvantaged junior-high students and keeping a route to general university open for students in the vocational track than on another round of admission-rule changes.

**Limitations.** The reform's components started together and cannot be separated; pre-reform test scores are not observed; the minimum detectable change is about 13 to 14 points, enough to rule out a doubling or disappearance of the gap but not smaller changes; and the decomposition is descriptive, not causal.

{% include paper_reader.liquid %}
