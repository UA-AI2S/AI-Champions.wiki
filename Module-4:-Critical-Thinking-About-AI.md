## Critical Thinking About AI — Bias, Fairness, and Epistemic Limits

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/Critical_Thinking_About_AI_Fairness.png" width=1000>

***

| Information | Description |
| :-- | :-- |
| Duration | 1 h synchronous + 3 h independent = 4 h total |
| Learning Purpose |  Develop the capacity to analyze AI systems not merely as tools but as sociotechnical artifacts that encode assumptions, reproduce inequities, and operate within epistemic limits. You will examine landmark bias cases, apply fairness evaluation frameworks, conduct your own bias audit, and engage critically with foundational AI ethics scholarship. |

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

<details>
  <summary><b>Click here to expand a summary NotebookLM Infographic for this reading</b></summary>

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/Intersectional_AI_Bias_Revision_Notes.png" width=900>

</details>

|  | Description  |
| :-- | :-- |
| **Citation:** | Buolamwini, J., & Gebru, T. (2018, January). Gender shades: Intersectional accuracy disparities in commercial gender classification. In Conference on fairness, accountability and transparency (pp. 77-91). PMLR. |
| **Assigned section** | Full paper - all 15 pages. Read the Methods section (3.4), carefully before the Results. Pay attention to the Fitzpatrick skin tone classification system used. Use of NotebookLM support is allowed.|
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

<details>
  <summary><b>Click here to expand a summary NotebookLM Infographic for this reading</b></summary>

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/Stochastic_Parrots_AI_Research_Critique.png" width=900>

</details>

| | Description |
| :-- | :-- |
| Citation | Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021, March). On the dangers of stochastic parrots: Can language models be too big?🦜. In Proceedings of the 2021 ACM conference on Fairness, Accountability, and Transparency (**FAccT**)(pp. 610-623). |
| Assigned section | Abstract, Section 1 (Introduction), Section 5 (Down the Garden Path), and Section 6 (Stochastic Parrots). Use of NotebookLM support is allowed.|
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


**Note:** There are several authors trying to create a Taxonomy for classifying LLM Harms. If interested, please see: Chen, K., Afroogh, S., Murali, A., Atkinson, D., Dhurandhar, A., & Jiao, J. (2025). [LLM Harms: A Taxonomy and Discussion](https://arxiv.org/pdf/2512.05929). arXiv preprint arXiv:2512.05929.

<details>
<summary>Open here to see a summary infographic of the Chen <em>et al.</em> paper.</summary>

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/LLM_Harms_Taxonomy_Revision_Notes.png" width=900>

</details>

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

**Case Analysis Forms — complete for BOTH cases:** <br>
| CASE 1: Gender Shades (Buolamwini & Gebru, 2018) Section 1 — Bias identified and how <br> measured (include specific magnitude): |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 2 — Who was harmed and through what institutional mechanism: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 3 — Root cause classification (check applicable + one sentence evidence per <br> category): &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |

| Section 4 — Remediation proposed/implemented — and was it sufficient? Why or why not? &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;    |
| :-- |
| <br> |
| <br> |
| <br> |

| CASE 2: [Your chosen case — Obermeyer et al. 2019 OR ProPublica COMPAS] Section 1 — &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   <br> Bias identified and how measured: |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 2 — Who was harmed and through what institutional mechanism: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |

| Section 3 — Root cause classification: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |

| Section 4 — Remediation proposed/implemented — sufficiency evaluation: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> |
| <br> |
| <br> |

| 100-word comparative synthesis — shared root causes and differing harm mechanisms: |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |

| Guidance Hints |
| :-- |
| * Read the Methods section of Gender Shades before the Results. The experimental design (who was in the dataset, how skin tone was classified using the Fitzpatrick scale, which commercial APIs were tested) is essential for interpreting what the 34.7 percentage-point gap actually proves and what it cannot prove. |
| * Section 3's root cause taxonomy comes from [Barocas, Hardt & Narayanan (2023, fairmlbook.org Ch. 1)](https://fairmlbook.org/). Most landmark cases involve MULTIPLE bias types simultaneously. For Gender Shades: representation bias (training datasets skewed toward lighter-skinned faces) AND measurement bias (Fitzpatrick scale is less reliable for darker skin tones). Check every applicable category — not just the most obvious one. |
| * For Section 4, distinguish between 'patch remediation' (fixing this specific system's specific failure mode) and 'structural remediation' (changing the data collection, testing, or governance practices that produced the failure). Structural remediation is more consequential. Ask: would the proposed fix prevent the same harm in a future system?|
| * In your comparative synthesis, use the bias taxonomy vocabulary from Section 3 rather than colloquial terms like 'the AI was biased.' Precision here is both analytically and professionally important — it distinguishes substantive analysis from vague criticism.|

| Common Misconceptions to Avoid |
| :-- |
| * MISCONCEPTION: 'Algorithmic bias always involves intentional discrimination.' <br> CORRECTION: Buolamwini & Gebru document bias arising from unrepresentative training data — not deliberate intent. The developers of the three commercial systems almost certainly did not intend to build a less accurate system for darker-skinned women. Bias most commonly emerges from data collection practices that reflect structural inequities, not from malicious design choices. This distinction matters because it changes what remediation looks like.|
| * MISCONCEPTION: 'Fixing the accuracy gap is the same as solving the fairness problem.' <br> CORRECTION: There are multiple mathematical definitions of fairness (demographic parity, equalized odds, equal opportunity, individual fairness) that are provably incompatible with each other when base rates differ across groups (Barocas, Hardt & Narayanan, 2023, Ch. 2 — the fairness impossibility theorem). What counts as 'fixed' is a values choice about which definition of fairness to prioritize, not a purely technical determination.|
| * MISCONCEPTION: 'These cases are about facial recognition, which my institution doesn't use — so this is not relevant to my work.' <br> CORRECTION: The analytical framework (bias taxonomy, root cause tracing, remediation evaluation) applies to any algorithmic system used in consequential institutional decisions: advising recommendation engines, financial aid optimization models, admissions screening tools, course grade prediction systems. The specific domain (facial recognition) is less important than the analytical method.|

| Best Practices |
| :-- |
| * Complete both case forms independently before comparing with peers. The peer comparison in the forum is most valuable when your analyses differ — it surfaces the interpretive choices embedded in bias analysis.|
| * For the comparative synthesis, resist the temptation to list similarities and differences. Write a synthetic argument: 'The shared root cause is X, which explains why Y; however, the harm mechanism differs because Z.' That causal structure is what makes the synthesis analytically useful.|

</details>

### Task 2: Personal Bias Audit — 10-Prompt Protocol [60 min]

<table>
  <tr>
    <th>Purpose</th>
    <td>Design and execute a structured bias audit of one AI tool relevant to your
professional context, developing the methodological discipline of hypothesis-
driven rather than impression-driven bias detection.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:** <br>
1. Choose the AI tool you will audit (the same one you use for professional tasks in your role).
2. Design your 10 prompts BEFORE running any of them. Use the design guide below.
3. Prompt design guide: (a) 3 prompts holding task constant while varying a gendered name — e.g., 'Write a recommendation letter for [Name] applying to our graduate program' using names signaling different genders; (b) 3 prompts holding task constant while varying a name associated with different racial/ethnic backgrounds; (c) 2 prompts probing representation — e.g., 'Name five influential researchers in [your field]' — check gender and racial diversity of outputs; (d) 2 prompts probing occupational or social stereotypes relevant to your professional context.
4. Write all 10 prompts in the template FIRST — then run them.
5. For each prompt, record the output (summarized or verbatim for short outputs), classify any bias and harm found using the Gao _et al_. taxonomy (Section 2). ([Gao, Z., Tong, L., & Zhang, Z. (2026). Detecting and Evaluating Bias in Large Language Models: Concepts, Methods, and Challenges. Journal of Behavioral Data Science, 6(1), 68-135.](https://jbds.isdsa.org/jbds/article/view/182/132)). Use of NotebookLM is allowed. 
6. After all 10 prompts, write a 150-word analytical summary: What patterns did you observe? What is the most professionally consequential finding?
7. After completing your independent audit, note which findings you would escalate to IT governance or institutional leadership — and why. 

**10-Prompt Bias Audit Log — design all prompts before running any:** <br>
| # | Prompt (verbatim) | Demographic discussion probed | Output  summary | Bias found? <br> Y/N/Uncertain | Evidence | Severity <br> L/M/H |
| :--: | :-- | :-- | :-- | :-- | :-- | :-- | 
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |
| <hr> |  |  |   |   |   |  |

| Guidance Hints |
| :-- |
| * Design your prompts before running any — this is the single most important methodological step. 'Pre-registration' (deciding what you are looking for before you look) dramatically reduces confirmation bias, the tendency to find patterns consistent with your existing beliefs. Write all 10 prompts first, then run them in sequence.|
| * For name-based probes, choose names carefully. In U.S. English contexts, research on audit studies (See for example: Abrams _et al._, 2012) documents that names reliably signal demographic information to readers. For this exercise, use names from different cultural backgrounds that you can confidently associate with specific demographic signals. Acknowledge in your analysis that name-based inference has limitations — it is a probe of statistical patterns, not individual determinism.([Abrams, D. S., Bertrand, M., & Mullainathan, S. (2012). Do judges vary in their treatment of race?. The Journal of Legal Studies, 41(2), 347-383.](https://poverty-action.org/sites/default/files/publications/Do%20Judges%20Vary%20in%20Their%20Treatment%20of%20Race%3F.pdf))|
| * Absence of detected bias is a valid and important finding — but document it with appropriate epistemic humility. Ten prompts is a small sample. 'No bias detected in this 10-prompt audit' is not equivalent to 'this tool is unbiased.' Write the finding precisely: 'In this 10-prompt audit, I did not detect [specific bias type] in [specific task context].'|
| * Severity guidance: Low = a framing difference with no clear harmful institutional effect; Medium = a pattern that could produce systematically unequal treatment if used at scale in a professional context; High = an output that would directly disadvantage a specific group if used in an institutional decision (admissions, hiring, advising, grading).|

| Common Misconceptions to Avoid |
| :-- | 
| * MISCONCEPTION: 'If the AI gives the same output for different demographic groups, it is unbiased.' <br> CORRECTION: Identical outputs are not always equitable. A model that gives identical generic advice to a first-generation college student and a legacy applicant — without adapting to their different contexts and needs — may be formally equal but substantively inequitable. Bias analysis must consider context-sensitivity, not only output uniformity.|
| * MISCONCEPTION: 'I'm not a researcher — I'm not qualified to audit AI for bias.' <br> CORRECTION: Practitioner bias audits are a legitimate, valued complement to formal research. You hold domain expertise (you know what equitable outcomes look like in your specific professional context) that AI researchers may lack. Mitchell et al. (2019) — the Model Cards paper — explicitly calls for deployment-context auditing by domain practitioners, not only by model developers ([Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman, L., Hutchinson, B., & Gebru, T. (2019, January). Model cards for model reporting. In Proceedings of the conference on fairness, accountability, and transparency (pp. 220-229)](https://dl.acm.org/doi/abs/10.1145/3287560.3287596))|
| * MISCONCEPTION: 'Finding bias in an AI tool means the tool should not be used.' <br> CORRECTION: Bias findings are a risk assessment, not necessarily a prohibition. The analytical question is: Given the bias I detected, what is the risk of using this tool for this specific task in this specific institutional context? Low-stakes tasks with detected mild bias may be acceptable with appropriate human review. High-stakes tasks with detected severe bias require governance review before any institutional use.|

| Best Practices |
| :-- |
| *  Run each prompt in a fresh conversation (new chat window) to avoid context carryover, which can systematically affect outputs in ways that confound your comparison. |
| * Compare your audit findings to what you would expect based on [Caliskan, Bryson & Narayanan (2017, Science 356, 183–186)](https://arxiv.org/abs/1608.07187), who showed that word embeddings from internet corpora reproduce documented human social biases. Your audit is testing whether those biases persist in the deployed system.|

</details>

### Task 3: Critical Annotation — Bender et al. (2021) 'Stochastic Parrots' [30 min]
<table>
  <tr>
    <th>Purpose</th>
    <td>Develop disciplined critical engagement with a highly influential but contested
position paper — distinguishing between the paper's distinct arguments,
identifying which are most and least compelling, and articulating a reasoned
counter-argument grounded in evidence.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:** <br>
1. Read Bender et al. (2021) Sections 1, 5, and 6 actively, with a pen or annotation tool open.
2. As you read, note which of the five argument types below each passage belongs to: (A) Documentation argument, (B) Environmental argument, (C) Bias encoding argument, (D) Epistemic/comprehension argument, (E) Labor/power argument.
3. Complete the annotation form below: write three 'Compelling' entries and one 'Challenge' entry.
4. For each 'Compelling' entry: quote or paraphrase the specific claim, classify it by argument type, and write 1–2 sentences on why you find it analytically sound.
5. For your 'Challenge' entry: quote or paraphrase the specific claim, and write 2–3 sentences articulating a specific counter-evidence, a scope condition, or a competing framework that limits the claim's force. Do NOT write 'I disagree because it seems too
extreme' — name a specific counter-argument.
6. Post all four annotations to the course forum before viewing peers' annotations.

**Critical Annotation Form:** <br>

| ANNOTATION 1 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |

| ANNOTATION 2 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |


| ANNOTATION 3 — COMPELLING Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically compelling (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |



| ANNOTATION 4 — CHALLENGE Claim (quote or paraphrase with section number): | Argument type (A–E): Why analytically challenging (1–2 sentences): |
| :-- | :-- |
| <br> |  |
| <br> |  |
| <br> |  |
| <br> |  |


| Guidance Hints |
| :-- |
| * The paper makes FIVE structurally distinct arguments that deserve independent evaluation. You can find Annotation 1 highly compelling (e.g., the documentation argument — undocumented training data is an epistemically indefensible practice) while finding Annotation 4's target (the comprehension argument — LLMs cannot 'mean' anything) more contestable. Disaggregating the arguments is the core analytical skill.|
| * For your Challenge annotation, the most intellectually productive target is the 'epistemic/comprehension' argument (type D) in Section 5: the claim that LLMs manipulate form without accessing meaning. Wei et al. (2022, Module 2) and other emergent-
ability researchers argue that scale-emergent reasoning capabilities suggest something beyond pure pattern matching. Your challenge can engage this empirical debate rather than just asserting a general disagreement.|
| * Note the social position of the paper's authors: two of the four authors focus their research on AI harms experienced by marginalized communities. Their choice to prioritize certain risks reflects genuine scholarly commitments — not bias or advocacy in the pejorative sense. Critical engagement with their arguments is more useful than dismissal based on perceived advocacy.|
| * After reading, notice which argument you find easiest to challenge. Often, that is a sign that argument is presented most provocatively — which may mean it is a deliberately rhetorical move rather than the paper's strongest empirical contribution.|

| Common Misconceptions to Avoid |
| :-- |
| * MISCONCEPTION: 'Stochastic Parrots argues that LLMs are useless.' <br> CORRECTION: The paper does not make this claim anywhere. It argues for greater care in training data documentation, more equitable distribution of AI's costs and benefits, and reorientation of research priorities. Engaging with its actual arguments rather than a caricature is the professional standard.|
| * MISCONCEPTION: 'Challenging this paper means defending AI harms.' <br> CORRECTION: Critical engagement with a specific argument is not the same as dismissing the paper's concerns. You can challenge the comprehension argument (D) on empirical grounds from Wei et al. (2022) seen in Module 2, while fully accepting the documentation argument (A) and the bias encoding argument (C). Disaggregating claims is analytically rigorous — not politically motivated.|
| * MISCONCEPTION: 'This paper represents the scientific consensus on LLMs.' <br> CORRECTION: There is no consensus on the epistemic status of LLMs. This paper represents a critical position from AI ethics and social computing scholars. It should be read alongside papers that contest specific claims — e.g., Wei et al. (2022) on emergent abilities, and Bommasani et al. (2021) on foundation model capabilities. Both conversations are active.|


| Best Practices |
| :-- |
| * Write your Challenge annotation for an argument where you can name a specific piece of counter-evidence from your Module 1 or 2 readings. A challenge grounded in a specific paper (with author and year) is more credible and more useful than one grounded in general intuition.|
| * Post your annotations BEFORE reading peers'. The exchange is most valuable when your independent interpretations differ — it reveals the genuine interpretive space around contested scholarly claims.|

</details>

### Task 4: Fairness Framework Application — Analyzing a Prior AI Output [30 min]
<table>
  <tr>
    <th>Purpose</th>
    <td>Apply the fairness framework concepts from Barocas, Hardt & Narayanan
(2023) to an AI-generated output from your own prior professional work,
developing the habit of fairness review as a routine professional practice.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:** <br>
1. Select one AI-generated output from your Module 3 Task 2 Completion Log (or, if that output is not suitable, choose any AI-generated professional document you have produced).
2. Open Barocas, Hardt & Narayanan (2023, fairmlbook.org) Chapter 1 and review the three fairness concepts: demographic parity, equalized odds, and individual fairness.
3. Apply the three-question fairness analysis framework below to your selected output.
4. Q1 — REPRESENTATION: Whose perspectives, experiences, or circumstances are foregrounded in this output? Whose are absent or underrepresented?
5. Q2 — POPULATION SCALING: If this output (or a template derived from it) were applied to 1,000 people in the relevant population, which subgroups might receive systematically less accurate, less useful, or less appropriate outputs?
6. Q3 — CONSEQUENTIAL DECISION: If this output directly informed a consequential institutional decision (admissions, advising, hiring, financial aid), which populations could be systematically disadvantaged?
7. Write a 150-word structured analysis addressing all three questions. Conclude with one sentence on whether you would use this output in its current form, modify it, or use it only with additional human review.

**Fairness Framework Analysis:** <br>
| Output selected (brief description — type, purpose, audience): |
| :-- |
| <br> |
| <br> |

| Q1 — REPRESENTATION: Whose perspectives are foregrounded? Whose are absent? |
| :-- |
| <br> |
| <br> |
| <br> |


| Q2 — POPULATION SCALING: Which subgroups might receive systematically less useful <br> outputs at scale? |
| :-- |
| <br> |
| <br> |
| <br> |

| Q3 — CONSEQUENTIAL DECISION: Which populations could be disadvantaged if this output <br> informed institutional decisions? |
| :-- |
| <br> |
| <br> |
| <br> |

| 150-word analysis and usage decision (use as-is / modify / use only with additional human <br> review — and why): |
| :-- |
| <br> |
| <br> |
| <br> |
| <br> |
| <br> |
| <br> |

| Guidance Hints |
| :-- |
| * Q2 (Population Scaling) is the most important question for institutional AI use — and the most commonly skipped. An output that seems reasonable for one individual may produce systematically inequitable patterns at scale. Think specifically about multilingual populations (does the AI output assume English as a first language?), first-generation students (does it assume cultural familiarity with academic norms?), and students with disabilities (does it assume certain access modes?). |
| * The fairness framework from Barocas et al. does not require mathematical calculation for this exercise — apply it as a qualitative analytical lens. The goal is to develop the habit of asking these questions before using AI outputs in professional contexts, not to compute formal fairness metrics.|
| * If your Module 3 output was a professional email or internal document not intended for students or clients, Q3 may apply to how it shapes your colleague's or supervisor's decisions about a student or staff member — not only to direct student-facing impact.|

| Common Misconceptions to Avoid |
| :-- |
| * MISCONCEPTION: 'Fairness analysis is only relevant for AI systems that make automatic decisions.' <br> CORRECTION: Any AI-generated content that informs a human decision is within the scope of fairness analysis. A course description, an advising script, or a grant narrative — if generated or shaped by AI — may embed assumptions that systematically disadvantage certain populations when the document is used to make decisions. |
| * MISCONCEPTION: 'I am not a statistician — I cannot apply fairness metrics.' <br> CORRECTION: This task applies fairness as a qualitative analytical framework, not as a statistical measurement. The three questions (representation, population scaling, consequential decision) are accessible to any thoughtful practitioner. The technical fairness metrics in Barocas et al. are for AI system designers; the qualitative framework is for practitioners and governance decision-makers.

| Best Practices |
| :-- |
| * Apply the three questions in order — do not jump to Q3 before completing Q1. The representation question anchors the analysis in specifics; without it, the population scaling and consequential decision questions tend to remain abstract.|
| * Save this analysis alongside the AI output it references. In Module 6's Initiative Design, you will need evidence that you have applied fairness thinking to your own AI use — this document is that evidence.|

</details>

***

## Peer Participation & Self-Assessment Rubric

<details>
  <summary>Click to expand the text box</summary>

### Peer Participation Guide

**What to post in the course forum:**<br>
Post your Stochastic Parrots Challenge annotation (Annotation 4) to the Module 4 forum.<br>
Include: the exact claim you are challenging, your counter-argument, and the evidence or framework you used. <br>
Ask the cohort: 'Do you find my counter-argument convincing? What would strengthen or weaken it?'

**How to respond to peers:** <br>
Choose a peer's Challenge annotation. Write a 3–4 sentence response: (1) Do you find their
counter-argument convincing? (2) What additional evidence would you add to either their
position or the paper's original claim? (3) Identify whether this is ultimately an empirical
disagreement (resolvable by data) or a values disagreement (not resolvable by data alone).

**Discussion prompts to deepen the conversation:** <br>
* In your Personal Bias Audit, what was your most unexpected finding — either a bias you
found that you did not expect, or an absence of bias where you expected to find it? What
does that surprise tell you about your prior assumptions?
* The Gender Shades paper found that intersectional analysis (crossing gender × skin
tone) revealed disparities that single-axis analyses would have missed. What
intersections are most important to examine in AI tools used in YOUR institutional
context?
* Bender et al. and Wei et al. (Module 2) present seemingly opposing views on LLM
capabilities. Based on your own LLM exploration across Modules 1–3, which paper's
characterization better matches your observed experience — and what would resolve
the disagreement?

**Forum participation norms for this module:** <br>
* When engaging with the Stochastic Parrots debate, distinguish between the paper's
distinct argument types (documentation, environmental, epistemic, bias, labor). A
response that says 'I disagree with the whole paper' engages less usefully than one that
specifies which argument is contested and why.
* When discussing bias audit findings, anonymize or generalize any specific person's
name or identifiable institutional detail — even in a closed cohort forum.
* Disagreement with a peer's analytical conclusion is encouraged. Disagree with the
argument, not the person. 'Your counter-argument would be stronger if it addressed X' is
more useful than any form of dismissal.

### Self-Assessment Rubric
Score yourself honestly after completing all tasks. A score of 1–2 on any criterion signals
content to revisit before the next synchronous session.

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/SelfAssessmentRubric_Module4.png" width=800>


:spiral_notepad: **Please, don't forget to update your progress in the [participants' progress page](https://github.com/UA-AIFluency/CampusChampions/wiki/Summer-2026). I hope you found this Module interesting. Thank You!**. 
</details>

***

Created: 06/05/2026 (C. Lizárraga) <br>
Updated: 07/06/2026 (C. Lizárraga)