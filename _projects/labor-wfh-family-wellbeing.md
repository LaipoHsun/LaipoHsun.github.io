---
layout: page
kind: paper
code: A3
line: applied
category: applied microeconomics
importance: 2
title: "Flexible Work, Happier Families?"
description: "Paper：在家工作的人比通勤者快樂，但同一個人換成在家工作後，幸福感幾乎沒有改變，較明確的只有下班後比較不累。"
img: assets/img/projects/labor-econ/fig2_methods.png
# github: https://github.com/JiangShiangHu/labor_term_paper  (repo is private; uncomment once public)
authors: "Jiang-Shiang Hu, <strong>Po-Hsun Lai</strong>, Seng-Tong Sio, Kuang-Lin Tung"
venue: "Term paper, Labor Economics II, Fall 2026"
pdf: /assets/pdf/projects/labor-wfh-family-wellbeing.pdf
figure_caption: "論文圖 2：四種估計方法下，在家工作與各項結果的關聯（以結果的標準差為單位，線段為 95% 信賴區間）。空心符號比較的是不同的人，實心圓點（個人固定效果）比較的是同一個人在家工作前後。"
abstract: >-
  We study how working at one's own residence relates to subjective well-being and work–family conflict in Taiwan,
  using five waves of the Panel Study of Family Dynamics (2016–2024). In 2024 propensity score comparisons, home
  workers report greater happiness, higher job satisfaction, and less work-to-family conflict than matched
  commuters. The job satisfaction gap narrows and loses statistical significance when we match within
  employment-type groups. With individual fixed effects, estimates for all four measures of well-being are close to
  zero, and neither conflict index changes significantly. This pattern suggests that stable differences between
  workers contribute to the gaps observed in the matched comparisons. There is suggestive evidence of less
  after-work fatigue, and family-life satisfaction rises modestly around first entry into home-based work. Switching
  to working from home is also associated with shorter commutes, more housework, and lower monthly income.
---

<p class="paper-fulltitle">完整標題：Flexible Work, Happier Families? The Effects of Work Flexibility on Family Conflict and Well-Being（彈性工作讓家庭更幸福嗎？工作彈性對家庭衝突與幸福感的影響）</p>

{% include paper_project.liquid %}

## 研究簡介

### 研究問題

在聯合國永續發展目標 8（尊嚴勞動與經濟成長）的框架下，工作時間與地點的彈性常被視為改善勞工福祉的方式。台灣近年也新增國定假日，並訂定在事業場所外工作的工時指引。這些政策背後有一個常被當成前提的問題：**在家工作，真的會讓人過得比較好嗎？**

國外的證據並不一致。單一公司的實驗發現工作或生活滿意度提高，觀察性研究（包括疫情期間的遠距工作）看到的變化則較小，也較不穩定。台灣關於工作與家庭衝突的研究，多半以單一時點的樣本討論工時與性別角色，還沒有追蹤同一批勞工、看他們開始或停止在家工作時發生什麼變化的研究。

我們想分開兩種解釋：在家工作的人比較快樂，是因為**在家工作本身**帶來好處，還是因為**本來就比較快樂、或從事某類工作的人**比較容易在家工作。

### 資料與方法

- **資料**：華人家庭動態資料庫（PSFD）2016、2018、2020、2022、2024 五波。我們把「在自己的住處工作」定義為在家工作，因此包含受僱者、自營作業者與家庭工作者。2024 年的 4,346 位勞工中，有 271 人（6.2%）在家工作。
- **結果變數**：快樂程度、生活品質、工作滿意度與家庭生活滿意度四項主觀幸福感（五波都有）；以及兩個方向的工作家庭衝突：工作干擾家庭、家庭干擾工作（只有 2020 與 2024 年有問）。
- **比較不同的人**：用 2024 年資料做傾向分數配對，讓每位在家工作者對應一位性別、年齡、教育與居住地區相近的通勤者；再進一步限定在相同受僱類型或相同家庭結構內配對。
- **比較同一個人**：用個人固定效果模型，比較同一位勞工在家工作與通勤時的差異，排除不隨時間改變的個人特質。約 20,600 筆觀察值、5,260 位勞工，其中 602 人在期間內改變過工作地點。
- **開始在家工作前後**：以差異中之差異比較 387 位第一次轉為在家工作的人與一直通勤的人，並檢查時間使用、所得與健康等可能管道。

### 主要發現

**1. 台灣的在家工作者多半不是受僱者。** 2024 年只有 1.7% 的受僱者在家工作，自營作業者與雇主則有 25.4%，家庭工作者有 21.4%；在家工作者中，超過一半（54.9%）是自營作業者或雇主。這個比例在 2016 到 2024 年間大致穩定在 6% 到 9%，2020 年也沒有上升。

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/labor-econ/fig1_wfh_share.png" title="在家工作比例" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">論文圖 1：各波調查中在家工作的比例，依受僱類型區分。自營作業者與家庭工作者約有兩到四成在家工作，受僱者始終不到 3%。</div>

**2. 比較不同的人時，在家工作者確實過得比較好。** 與條件相近的通勤者配對後，在家工作者的快樂程度高 0.352 分（1 到 7 分），工作滿意度高 0.164 分（1 到 4 分），工作干擾家庭的衝突低 0.298 分，其中主要來自「下班後太累，沒力氣做家事」這一項（低 0.443 分）。不過只要限定在相同受僱類型內比較，工作滿意度的差距就降到 0.052，不再顯著。

**3. 比較同一個人時，幸福感的差距幾乎消失。** 加入個人固定效果後，四項幸福感的估計值都接近零（快樂程度為 −0.001，95% 信賴區間 −0.089 到 0.087），信賴區間的上限低於不同人之間的差距，所以可以排除「在家工作帶來同樣大的效果」。開始在家工作的人，在轉換之前就已經比一直通勤的人稍微快樂、工作滿意度也較高。這顯示前面的差距主要反映的是誰會選擇在家工作。

**4. 比較明確的好處在家庭這一側。** 「下班後太累」這一項在固定效果下仍有 −0.222 分（10% 水準顯著），保留了不同人之間差距的四分之三；開始在家工作時，家庭生活滿意度也小幅上升 0.068 分。兩種衝突指標則都沒有顯著變化，而且衝突問卷只在兩波調查中出現，估計的精確度有限。

**5. 在家工作同時帶來得與失。** 轉為在家工作時，每天通勤時間少了 33.5 分鐘，每週家務多了 0.86 小時，月所得約減少 6%。女性轉為在家工作時，家務時間比男性多增加 0.99 小時（10% 水準顯著）。省下的通勤時間可以解釋為何下班後比較不累，但家務增加與所得下降可能抵銷了整體幸福感的改善。

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/labor-econ/table10_channels.png" title="轉為在家工作時的變化" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">論文表 10：轉為在家工作時，通勤、工時、家務、陪孩子讀書、所得與自評健康的變化。第 (2) 欄為個人固定效果估計，第 (3) 欄為女性相對於男性的差異。括號內為以個人為群集的標準誤。</div>

### 社會意涵

- **「在家工作的人比較快樂」不等於「在家工作讓人比較快樂」。** 橫斷面資料裡的幸福感差距，大多來自選擇在家工作的人原本就不同。如果政策以這類差距作為推動彈性工作的依據，可能高估它對整體幸福感的作用。
- **可以期待的好處比較具體，也比較有限。** 我們看到最一致的改變是下班後比較不累，這和每天少掉約半小時通勤相符。對勞工而言，彈性地點的價值或許主要在於把通勤時間還給生活，而不是全面提高對人生或工作的評價。
- **彈性不是免費的。** 轉為在家工作常伴隨離開受僱工作、所得下降，以及更多家務；女性增加的家務又比男性多。在推動彈性工作的同時，也需要留意它是否把家務責任進一步推向在家的那一方，特別是女性。
- **台灣的在家工作以自營與家庭事業為主。** 這些結果描述的是長期、自願在家工作的人，不能直接套用到企業提供的混合辦公。要評估雇主端的遠距工作政策，還需要能區分正式遠距安排與工作頻率的資料。

### 研究限制

調查只記錄是否在住處工作，無法得知在家工作的頻率或是否有正式的遠距安排；樣本中的在家工作者多為自營作業者與家庭工作者；固定效果只能排除不隨時間改變的差異，與轉換同時發生的變化（例如受僱類型改變）仍可能影響估計；工作家庭衝突只在兩波調查中出現，固定效果估計只依賴 115 位改變工作地點的人，而且這部分樣本以受僱者為主。

## English summary

**Question.** Flexible work is often promoted as a way to improve workers' welfare, and Taiwan has recently issued guidelines on working hours outside the workplace. We ask whether working from home (WFH) actually makes workers better off, or whether people who are already happier, or who hold certain kinds of jobs, are simply more likely to work from home.

**Data and method.** We use five waves (2016–2024) of Taiwan's Panel Study of Family Dynamics (PSFD) and define WFH as working at one's own residence, so the self-employed and family workers are included. In 2024, 271 of 4,346 workers (6.2%) worked from home. We first compare home workers with similar commuters using propensity score matching, then follow the same workers over time with individual fixed effects (about 20,600 worker-years, 602 of 5,260 workers switching work location) and a difference-in-differences comparison of 387 workers who start working from home with workers who always commute.

**Findings.** Home workers in Taiwan are mostly self-employed: only 1.7% of employees work from home, against 25.4% of the self-employed and employers. Compared with matched commuters, home workers report 0.352 points higher happiness (1–7 scale), 0.164 points higher job satisfaction (1–4) and 0.298 points less work-to-family conflict, but the job satisfaction gap falls to 0.052 and loses significance within employment type. Once each worker is compared with themselves, all four well-being estimates are close to zero (happiness −0.001, 95% CI −0.089 to 0.087), and workers who later switch were already somewhat happier before switching. The clearest remaining effect is less after-work fatigue (−0.222, significant at 10%), along with a modest 0.068-point rise in family-life satisfaction at entry. Switching to WFH goes with 33.5 fewer minutes of daily commuting, 0.86 more hours of weekly housework and about 6% lower monthly income; women's housework rises by 0.99 hours more than men's.

**Why it matters.** The well-being advantage of home workers in cross-sectional data mostly reflects who chooses to work from home, so policies justified by that gap may overstate what flexibility does for overall well-being. The more dependable gain is concrete and limited: time returned from commuting and less fatigue after work. That gain comes with lower earnings and more housework, and the extra housework falls more on women. Because WFH in Taiwan is concentrated among the self-employed and family businesses, these results speak to long-standing home-based work rather than employer-provided hybrid arrangements.

**Limitations.** The survey records only whether people work at home, not how often or under what formal arrangement; changes that coincide with the switch, such as leaving paid employment, can still affect the estimates; and the conflict questions appear in just two waves, so the conflict results rest on 115 switchers, mostly employees.

{% include paper_reader.liquid %}
