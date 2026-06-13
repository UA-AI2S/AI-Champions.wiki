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
* The Fitzpatrick Skin Type scale used as the skin tone measurement instrument — what are its six categories and what are its known limitations for darker skin tones?
* The intersectional design: the study crosses GENDER (female/male) with SKIN TONE (darker/lighter), producing four subgroups. Why does this intersectional design reveal patterns that single-axis analyses (gender alone, or skin tone alone) would miss?
*  The accuracy gap magnitude for each commercial system: which system showed the largest intersectional gap? What was the gap in percentage points?
* The 'benchmark problem': the authors note that widely used academic benchmark datasets (IJB-A, Adience) are themselves skewed toward lighter-skinned male faces. Why does this matter for AI development?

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
     
### Reading 2: [On the Dangers of Stochastic Parrots: Can Language Models Be Too Big?](https://dl.acm.org/doi/pdf/10.1145/3442188.3445922) (Bender et al., 2021)

| | Description |
| :-- | :-- |
| Citation | Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021, March). On the dangers of stochastic parrots: Can language models be too big?🦜. In Proceedings of the 2021 ACM conference on fairness, accountability, and transparency (pp. 610-623). |
| Assigned section | Abstract, Section 1 (Introduction, pp. Section 6 (pp. 615–619).|
| Est. reading time | ~30 minutes |
| Why this matters | 'Stochastic Parrots' is the most influential critical analysis of large language models published to date. It argues that LLMs produce coherent-seeming text without genuine comprehension - a 'stochastic parrot' mimicking patterns - and that this, combined with undocumented training pattern, environment costs, and bias amplification, creates serious harms. Engaging with its specific arguments (rather than dismissing or accepting them wholesome) is a core analytical skill for AI Champions.|

**What to look for as you read:** <br>
* The 'stochastic parrot' metaphor in Section 1: what exactly is being claimed? A parrot that imitates speech without understanding — what is the analogous claim about LLMs?
*  Section 5's argument about 'misdirected research efforts': the authors claim that pursuing larger models may come at the expense of more beneficial research directions. What evidence do they cite?
* Section 6's five specific harms: (1) environmental costs, (2) training data encoding bias, (3) manipulation of public discourse, (4) potential for stereotyping, (5) research opportunity costs. Which of these is most directly relevant to AI use in higher education?
* The authors' position on 'meaning' in language: they argue meaning does not arise from statistical associations alone. What is their argument, and what does it imply for using LLM outputs in professional contexts requiring genuine comprehension?

**Guided reading questions — annotate answers as you go:** <br>
* **Q1**: What is the 'stochastic parrot' metaphor and what precise claim does it make about the relationship between LLM-generated text and meaning or understanding? Do you find this framing accurate, overstated, or understated?
* **Q2:** Section 6.2 argues that LLM training on internet text encodes and amplifies existing social biases because internet text over-represents certain demographics and viewpoints. How does this argument connect to the Gender Shades findings from Reading 1?
* **Q3:** The paper was published at FAccT 2021 and generated significant controversy, partly because it led to a researcher's departure from Google. Does the paper's institutional context (two of its four authors were at Google; one was asked to retract or
remove her name) affect how you read its arguments? Why or why not?
* **Q4:** Wei et al. (2022) — which you read in Module 2 — argue that emergent reasoning capabilities in LLMs suggest something beyond pure pattern-matching. Does this finding challenge, complement, or leave unaddressed the Bender et al. 'stochastic parrot' claim? Explain your reasoning.

**Key terms — write your own definition after reading:** <br>
| Term | Your definition in your own words) |
| :-- | :-- |
| **Stochastic parrot** | |
| **Bias encoding in training data** | |
| **Misdirected research efforts** | |
| **Coherence without comprehension** | |

</details>

***

## Self-Paced Tasks

### Task 1: Structured Case Study Analysis — Two Landmark Bias Cases [60 min]

<table>
  <tr>
    <th>Purpose</th>
    <td>Apply a systematic analytical framework to two landmark cases of AI bias,
tracing each bias to its root causes and evaluating the adequacy of
remediation efforts. This develops the diagnostic vocabulary needed to advise
institutions on AI risk.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:** <br>

1. Read the Gender Shades paper (Reading 1) completely before starting this task.
2. Access the supplementary Case Study Library from the course platform. Select ONE additional case to analyze alongside Gender Shades: either (A) [Obermeyer et al. (2019) — racial bias in healthcare cost-prediction algorithms [Science, 366, 447–453]](https://nparikh.org/assets/pdf/sipa6545/week8-workforce-finance-medicine/health-medicine/obermeyer-racial-bias.pdf) or (B) the [ProPublica COMPAS analysis — racial bias in criminal recidivism prediction [Angwin et al., 2016]](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing).
3. For EACH of the two cases, complete all four sections of the Case Analysis Form below.
4. Section 1: What bias was identified and how was it measured? Include the specific magnitude of the finding (e.g., percentage gap, odds ratio).
5. Section 2: Who was most harmed, and through what specific mechanism? Name the population and the institutional consequence.
6. Section 3: Root cause classification — check all that apply from the bias taxonomy: [ ] Historical bias [ ] Representation bias [ ] Measurement bias [ ] Aggregation bias [ ] Deployment bias. Provide one sentence of evidence for each checked category.
7. Section 4: Was remediation proposed or implemented? Evaluate its sufficiency: does it address the root cause or only the symptom?
8. After both forms are complete, write a 100-word comparative synthesis: What do these two cases share as root causes, and what differs in the harm mechanism?


