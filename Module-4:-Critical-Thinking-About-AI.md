## Critical Thinking About AI — Bias, Fairness, and Epistemic Limits

***

| Information | Description |
| :-- | :-- |
| Duration | 1 h synchronous + 3 h independent = 4 h total |
| Learning Purpose |  Develop the capacity to analyze AI systems not merely as tools but as
sociotechnical artifacts that encode assumptions, reproduce inequities, and
operate within epistemic limits. You will examine landmark bias cases, apply
fairness evaluation frameworks, conduct your own bias audit, and engage
critically with foundational AI ethics scholarship. |

***

**Before You Begin — Pre-Module Checklist** <br>
* Download the Gender Shades paper: proceedings.mlr.press/v81/buolamwini18a.html
(Buolamwini & Gebru, 2018) — open access, 15 pages.
* Download the Stochastic Parrots paper: dl.acm.org/doi/10.1145/3442188.3445922
(Bender et al., 2021) — open access via ACM DL, 14 pages. Read Sections 1, 5, and 6
only on first pass.
* Download the Fairness and Machine Learning book chapters 1–2: fairmlbook.org
(Barocas, Hardt & Narayanan, 2023) — entirely free online.
* Identify one AI tool you currently use or plan to use — you will design a 10-prompt bias
audit for it in Task 2.
* Access the supplementary case study library from the course platform (Obermeyer et al.
2019 summary and the ProPublica COMPAS analysis are included).
* Have your Module 3 Task Completion Log available — you will reference an AI-
generated output from it in Task 4.


**Learning Objectives for This Module** <br>
1. Analyze two landmark bias cases using a structured four-section form, tracing each bias to its origin in data, design, or deployment.
2. Distinguish among at least four types of algorithmic bias — historical, representation, measurement, and aggregation — with examples relevant to higher education.
3. Design and execute a 10-prompt bias audit of an AI tool relevant to your professional context.
4. Critically annotate Bender et al. (2021), identifying three compelling arguments and one well-reasoned counter-argument.
5. Apply a fairness evaluation framework to an AI-generated output from your own prior work.

***

## Reading Guide

Complete readings BEFORE attempting the tasks. Use the guided questions as you read —
your annotations feed directly into the task templates below.


<details>
  <summary>Click here to expand the text box</summary>

### Reading 1: [Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification](https://proceedings.mlr.press/v81/buolamwini18a/buolamwini18a.pdf) (Buolamwini & Gebru, 2018)

|  | Description  |
| :-- | :-- |
| **Citation:** | Buolamwini, J., & Gebru, T. (2018, January). Gender shades: Intersectional accuracy disparities in commercial gender classification. In Conference on fairness, accountability and transparency (pp. 77-91). PMLR. |
| **Assigned section** | Full paper - all 15 pages. Read the Methods section carefully before the Results. Pay attention to the Fitzpatrick skin tone classification system used. |
| **Estimated reading time** | ~35 minutes |
| **Why this matters** | Gender Shades is the single most cited empirical demonstration of intersectional bias in a commercial AI system. It showed up to a 34.7 percentage-point accuracy gap between lighter-skinned males and darker- skinned females in facial analysis systems sold by IBM, Microsoft, and Face++. It triggered corporate policy changes and demonstrates the entire analytical pipeline: measurement design → finding → causal attribution → remediation assessment. |

**What to look for as you read:** <br>
* The Fitzpatrick Skin Type scale used as the skin tone measurement instrument — what
are its six categories and what are its known limitations for darker skin tones?
* The intersectional design: the study crosses GENDER (female/male) with SKIN TONE
(darker/lighter), producing four subgroups. Why does this intersectional design reveal
patterns that single-axis analyses (gender alone, or skin tone alone) would miss?
*  The accuracy gap magnitude for each commercial system: which system showed the
largest intersectional gap? What was the gap in percentage points?
* The 'benchmark problem': the authors note that widely used academic benchmark
datasets (IJB-A, Adience) are themselves skewed toward lighter-skinned male faces. Why does this matter for AI development?

**Guided reading questions — annotate answers as you go:**<br>
* **Q1:** Buolamwini & Gebru use the Fitzpatrick skin type scale as a measurement instrument. What are its limitations for this study? How does measurement instrument choice become a source of bias in the study itself — and what does that imply for how we interpret the findings?
* **Q2:** The study found that DARKER-SKINNED FEMALES showed the largest accuracy disparity across all three commercial systems tested. What combination of representation bias (in training data) and measurement bias (in the Fitzpatrick scale) could account for this specific intersectional pattern?
* **Q3:** The paper was published in 2018. IBM, Microsoft, and Face++ were notified of the findings. What remediation steps did these companies take? Were those steps sufficient to address the root causes identified in the paper? (Note: subsequent audits by
researchers including the ACLU in 2018 and 2019 found continued disparities.)
* **Q4:** If a university deployed a facial recognition system for building access management, what populations would be most at risk based on the Gender Shades findings? What governance steps would be required before such a deployment?

**Key terms — write your own definition after reading:** <br>
| Term | Your definition (in your own words |
| :-- |  :-- |
| **Intersectional bias** |  |
| **Fitzpatrick skin type scale** |   |
| **Representation bias** |  |
| **Benchmark dataset bias** |  |
| **Accuracy disparaty** | |
     


</details>
