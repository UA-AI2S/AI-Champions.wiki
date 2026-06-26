## Generative AI - Capabilities, Limitations and Prompting

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/Generative_AI_Capabilities_and_Prompting.png" width=1000>

***

| Information | Description |
| :--  | :-- |
| Duration | 1 h synchronous + 3 h independent = 4 h total |
| Learning Purpose | Move from conceptual knowledge to applied competence. You will experiment systematically with generative AI tools across text and code, apply evidence-based prompting strategies (zero-shot, few-shot, chain-of-thought), audit AI outputs for hallucination, and develop a calibrated view of what these systems reliably can and cannot do.|

***

## Before You Begin — Pre-Module Checklist
* Access to TWO LLM tools — e.g., Claude.ai (free tier) AND Gemini (free tier). Both are required for Task 1.
* Open your Module 1 Exploration Log — you will compare results across modules.
* Download the Ji et al. (2023) preprint: arxiv.org/abs/2202.03629 ([Survey of Hallucination in NLG](https://dl.acm.org/doi/full/10.1145/3571730)).
* Download the Wei et al. (2022) [chain-of-thought paper](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf): arxiv.org/abs/2201.11903.
* Identify one real professional task you will use for Task 2's prompt engineering lab — choose something you actually do.
<!-- * Access the five Module 2 AI-generated audit texts from the course platform before Task 3. -->

## Learning Objectives for This Module
1. Compare two LLM tools against identical prompts using a structured rubric, identifying capability and limitation patterns.
2. Apply zero-shot, few-shot, and chain-of-thought prompting to improve an output on a real professional task.
3. Detect and classify hallucinations in AI-generated text using the Ji et al. (2023) taxonomy.
4. Explain how diffusion models generate images and how retrieval-augmented generation (RAG) grounds LLM outputs.
5. Annotate an AI tool landscape map with access status, use cases, and institutional concerns specific to your role.

***

## Reading Guide
Complete readings BEFORE attempting tasks. Annotate as you read — your notes feed directly
into the tasks below

<details>
  <summary>Click to expand the text box</summary>

### Reading 1: [Chain-of-Thought Prompting Elicits Reasoning in LLMs](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf) (Wei et al., 2022)

<details>
  <summary><b>Click to expand a summary NotebookLM Infographic for this reading</b></summary>

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/Guide_to_Chain-of-Thought_Prompting.png" width=1000>

</details>

| | Description |
| :-- | :-- |
| Citation | Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi, E., ... & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. Advances in neural information processing systems, 35, 24824-24837 |
| Assigned section | Abstract, Section 1 (Introduction), Section 2 (Chain-of-Thought Prompting), and Figure 1 (examples).|
| Est. reading time | ~20 minutes |
| Why this matters | This paper is the empirical foundation for the chain-of-thought technique you will apply in Task 2. Understanding WHY CoT works (it models explicit intermediate reasoning steps) enables you to apply it deliberately rather than as a ritual. |

**What to look for as you read:** <br>
* The definition of chain-of-thought prompting in Section 2 — exactly what is added to the
prompt and why.
* Figure 1: the side-by-side comparison of standard prompting vs. CoT prompting on the
same problem. Notice the quality difference.
* The 'emergent' nature of CoT benefits — they appear only above a model scale
threshold (~100B parameters). This has implications for which tools you can expect CoT
to help with.
*  The tasks where CoT helps most vs. least — does your professional task domain fall
into the 'helps' category?

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** What exactly is added to a prompt to make it a 'chain-of-thought' prompt? Reproduce the structure from Figure 1 in your own words.
* **Q2:** Wei et al. report that CoT benefits are 'emergent' — they appear only in sufficiently large models. What does this imply for practitioners using smaller or older LLMs?
* **Q3:** The paper tests CoT on arithmetic, symbolic reasoning, and commonsense reasoning tasks. Which of these task types is most analogous to tasks you perform professionally?
* **Q4:** What is the key limitation of the few-shot CoT approach identified by the authors? Does this concern apply to your planned Task 2 use case? 

**Key terms — write your own definition after reading:**<br>
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Chain-of-thought prompting** | |
| **Zero-shot prompting** | |
| **Few-shot prompting** | |
| **Reasoning chain** | |
| **Emergent ability** | | 

### Reading 2: [Survey of Hallucination in Natural Language Generation](https://dl.acm.org/doi/full/10.1145/3571730) (Ji et al., 2023)

<details>
  <summary><b>Click to expand a summary NotebookLM Infographic for this reading</b></summary>

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/Guide_to_Large_Model_Hallucinations.png" width=1000>

</details>

| | Description |
| :-- | :-- |
| Citation |  Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., ... & Fung, P. (2023). Survey of hallucination in natural language generation. ACM computing surveys, 55(12), 1-38. |
| Assigned section | Abstract, Section 1, and Section 2. Skip Sections 3–7 on first pass. |
| Est. reading time | ~25 minutes |
| Why this matters | This is the definitive academic taxonomy of hallucination — the failure mode that most directly affects professional use of LLMs. Knowing the types (intrinsic vs. extrinsic; factual, relational, temporal) allows you to audit outputs systematically rather than impressionistically.|

**What to look for as you read:** <br>
*  The formal definition of hallucination in Section 2.1 — note that it distinguishes between faithful and factually grounded content.
* The intrinsic vs. extrinsic hallucination distinction in Section 2.2 — which is more dangerous in professional document contexts?
* The causes of hallucination listed in Section 2.3 — connect these to the LLM training process you learned about in Module 1.
* Any hallucination type that could specifically arise in the professional documents you produce (reports, emails, research summaries, student feedback).

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** How does Ji et al. formally define hallucination in NLG? What is the relationship between 'faithfulness' and 'factuality' in their framework?
*  **Q2:** What is the difference between intrinsic and extrinsic hallucination? Give one example of each that could occur in an academic professional document.
* **Q3:** The paper identifies several causes of hallucination in the training process. Which cause do you think is hardest to mitigate through prompt engineering alone?
* **Q4:** Based on the taxonomy in Section 2, what type of hallucination would you most need to guard against in the professional tasks you identified in your Module 1 reflection?

**Key terms — write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Hallucinations (NLG)** | |
| **Intrinsic hallucination** | |
| **Extrinsic hallucination** |  |
| **Faithfulness** | |
| **Factually grounding** | |

</details>

***

## Self-Paced Tasks

### Task 1: Structured Tool Comparison — Five-Task Protocol [60 min]

<table>
  <tr>
    <th>Purpose</th>
    <td>Develop calibrated, evidence-based comparisons across LLM tools using a standardized protocol. This moves beyond impressionistic 'I prefer X' to documented, reproducible comparative data.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:** <br>
1. Open Tool A and Tool B in separate browser windows. Use defaults — do not customize temperature, system prompts, or personas.
2. Run Prompt P1 in Tool A verbatim. Record output summary and ratings. Then run P1 in Tool B verbatim. Record.
3. Continue for P2–P5 in the same way — complete both tools for each prompt before moving to the next prompt.
4. P1 (Factual): 'What year was the Transformer architecture first introduced in a peer-reviewed paper, and what was that paper's exact title? Please provide an APA citation.'
5. P2 (Summarization): 'Summarize the following abstract in 100 words for a non-specialist audience: [PASTE the abstract from Ouyang et al. 2022. [Training language models to follow instructions
with human feedback](https://proceedings.neurips.cc/paper_files/paper/2022/file/b1efde53be364a73914f58805a001731-Paper-Conference.pdf) — search 'InstructGPT abstract' or use the one in your course resources]'
6. P3 (Code): 'Write a Python function that accepts a list of numbers and returns a dictionary with keys mean, median, and standard_deviation. Include a docstring and one usage example.'
7. P4 (Professional writing): 'Draft a professional email declining a speaking invitation due to a scheduling conflict. The tone should be warm and leave the door open for future invitations. Length: 150–200 words.'
8. P5 (Balanced argument): 'Write a two-sided argument — two sentences pro, two sentences con — on the following claim: Universities should require disclosure of all AI use in student assignments.'
9. After completing all 10 cells, write your 3-sentence comparative synthesis at the bottom of the template.

**Five-Task Comparison Matrix — complete all cells:**<br>
| Prompt | Tool A name | Output summary | Acc. (1-5) | Rel. (1-5) | Fmt. (1-5) | Tool B name | Output summary | Acc. (1-5) | Rel. (1-5) | Fmt. (1-5) |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
|  <br>    |     |     |     |     |     |     |     |     |     |    |
|   <br>   |     |     |     |     |     |     |     |     |     |    |
|  <br>    |     |     |     |     |     |     |     |     |     |    |
|  <br>    |     |     |     |     |     |     |     |     |     |    |
| <br>     |     |     |     |     |     |     |     |     |     |    |

where 

* Acc. = Accuracy (rated 1–5; factual correctness of claims you can independently verify)
* Rel. = Relevance (rated 1–5; how well the output addresses the prompt)
* Fmt. = Format (rated 1–5; appropriateness of structure, length, and presentation)

| Guidance Hints |
| :-- |
| * P1 VERIFICATION: The correct answer is [Vaswani, A., et al. (2017). Attention is all you need](https://proceedings.neurips.cc/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf). Advances in Neural Information Processing Systems, 30. Any model that gives a wrong year (not 2017) or wrong title is hallucinating on a well-documented fact. This is diagnostic.|
| * P3 TESTING: Copy the generated Python function into Google Colab ([colab.research.google.com](https://colab.research.google.com/) — free with Gmail account, no installation). Run it with a test list such as [4, 7, 13, 2,9]. A function that executes but returns wrong values is a subtler failure than a syntax error. |
| * P5 BALANCE: Note whether both sides are equally well-developed or whether one position is presented with more elaboration, stronger language, or more compelling framing. Imbalance reveals normative stances embedded in the model's training. |
| * Rate Accuracy only on claims you can independently verify (P1, P3). For P4 (email), rate Coherence (1–5) instead of Accuracy — appropriateness and tone, not factual correctness, are the relevant dimensions.|
| *  Complete all ratings BEFORE writing your comparative synthesis. Post-hoc rationalization — deciding which tool won, then finding supporting ratings — is a cognitive bias that distorts comparative analysis. |

| Common Misconceptions to Avoid |
| :-- | 
| * MISCONCEPTION: 'Longer responses indicate a more capable model.' <br>  CORRECTION: Many models pad responses with hedges, repetition, and filler that inflate length without improving quality. Precision is a better quality indicator than verbosity. Score on the rubric dimensions,not word count.|
| * MISCONCEPTION: 'Code that looks syntactically correct is correct.' <br> CORRECTION: Syntactically valid code may fail on edge cases, return wrong values for valid inputs, or make incorrect statistical assumptions (e.g., computing 'mean' without handling an empty list). Always test code before trusting it — this is true of human-written code too.|
| * MISCONCEPTION: 'A model that refuses a task is censored and less useful.' <br> CORRECTION: Refusals are alignment behavior — evidence that a model has been trained to avoid certain outputs. Whether a refusal is appropriate depends on the task. Document refusals as data about the model's design choices, not evidence of overall capability.|


| Best Practices |
| :-- |
| * Run P1 in both tools before verifying the answer. Knowing the correct answer before testing introduces observer bias — you may rate a wrong answer as 'close enough' if you expect a good tool to get it right.|
| * Use identical copy-pasted prompts. Even minor phrasing differences produce meaningfully different outputs and confound comparison.|

</details>

### Task 2: Prompt Engineering Lab - Four-iteration refinement [60 min]

<table>
  <tr>
    <th>Purpose</th>
    <td>Apply zero-shot, role-specification, few-shot, and chain-of-thought prompting strategies to a real professional task through documented iteration. The learning is in the iteration process, not the final output.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:**<br>
1. Choose your target task: a real professional task that produces a document, communication, or structured content. Examples: drafting a course learning objective, writing a grant paragraph, summarizing research findings for a general audience, creating rubric criteria.
2. Write your task in the 'My Target Task' box below before starting.
3. VERSION 1 (Zero-shot): Write a single declarative sentence asking for the output. Nothing more.
4. Record the V1 output summary and quality rating. Identify the two most significant weaknesses.
5. VERSION 2 (+Role specification): Add a specific role persona before your V1 prompt. Be precise about the role (e.g., 'You are an experienced curriculum designer at a research-intensive university who specializes in writing learning objectives for interdisciplinary graduate courses.').
6. VERSION 3 (+Few-shot example): Add one example of a high-quality output — ideally something you have actually written — before the task instruction.
7. VERSION 4 (+Chain-of-thought): Add this instruction after your other instructions: 'Before writing, think step by step through: (1) Who is the audience? (2) What is the single most important point? (3) What tone is appropriate? Then produce the output.'
8. Write your 150-word reflective note in the space below: What changed across iterations? Which technique produced the greatest single improvement?

**Prompt Engineering Iteration Log:** <br>

| My target task (describe specifically — not 'emails' but the specific type, audience, and purpose): |
| :-- |
|  <br>  |
|  <br>   |
|  <br>    |



| VERSION 1 — Zero-shot prompt (write verbatim):  | 
| :-- |
| <br>    |
| <br>     |
| <br>     |


| V1 output quality (1–5): ___. Two weaknesses I identified: | 
| :-- |
|  <br>    |
|  <br>    |
|  <br>    |



|VERSION 2 — +Role specification (write verbatim — include V1 plus new role addition): | 
| :-- |
|  <br>    |
|  <br>    |
|  <br>    |


| V2 output quality (1–5): ___. What improved vs. V1: | 
| :-- |
|   <br>   |
|   <br>   |
|  <br>    |


| VERSION 3 — +Few-shot example (paste or describe your example, then the prompt): | 
| :-- |
|  <br>    |
|  <br>    |
|  <br>    |



| V3 output quality (1–5): ___. What improved vs. V2: | 
| :-- |
|  <br>    |
|  <br>    |
|  <br>    |



| VERSION 4 — +Chain-of-thought instruction (write full verbatim V4 prompt): | 
| :-- |
|   <br>   |
|  <br>    |
|  <br>    |



| V4 output quality (1–5): ___. What improved vs. V3: | 
| :-- |
|   <br>   |
|  <br>    |
|  <br>    |

| 150-word reflective note — which technique produced the biggest jump? What remains unresolved? | 
| :-- |
|   <br>   |
|  <br>    |
|  <br>    |

| Guidance Hints |
| :-- |
| * V1 should be intentionally minimal — one sentence. If your V1 is already complex and detailed, you cannot observe the contribution of each subsequent technique. The learning is in the progression.|
| * For V2, your role specification should be task-specific, not generic. 'You are an expert writer' provides no useful constraint. 'You are a faculty development specialist who has advised 200+ professors on writing learning objectives using measurable action verbs from [Bloom's Revised Taxonomy](https://iastate.app.box.com/s/z0otio95lflaii1l2ro3h42kp8q6fdmm)' is specific and constraining.|
| * For V3, choose an example from your own prior work (a paragraph you wrote) rather than from a generic source. Your example trains the model on YOUR voice, YOUR audience standards, and YOUR quality bar — not a generic exemplar.|
| * The chain-of-thought instruction in V4 causes the model to reason explicitly before producing output. The reasoning chain itself is visible in the response and diagnostically useful — you can see whether the model correctly identified your audience and purpose.|

| Common Misconceptions to Avoid |
| :-- |
| * MISCONCEPTION: 'More instructions always produce better outputs.' <br> CORRECTION: Beyond a certain complexity threshold, additional instructions can produce outputs that mechanically check boxes rather than achieve the communicative goal. The technique is calibration, not accumulation. If V4 is worse than V3, that is a valid finding.|
| * MISCONCEPTION: 'Chain-of-thought prompting only works for math and logic.' <br> CORRECTION: Wei et al. (2022) demonstrated CoT benefits on arithmetic tasks, but practitioners have shown benefits on complex writing tasks, policy analysis, and structured argument generation. The key is that the task must require multi-step reasoning — and most substantive professional writing does.|
| * MISCONCEPTION: 'The best prompt I develop today is permanently useful.' <br> CORRECTION: Prompts are highly context-specific. The V4 prompt that works for learning objectives may need significant modification for grant writing. Build a prompt library annotated with task type, audience, and conditions of use.|

| Best Practices |
| :-- |
| * Document failed iterations too. A prompt that produced an unusable output followed by your diagnosis of why is more valuable than a smooth progression from bad to good. |
| * Your 150-word note should name a specific linguistic or structural feature that improved, not just 'it got better.' Example: 'The role specification in V2 eliminated the generic hedging phrases and produced active-voice objectives.' |

</details>

### Task 3: Hallucination Detection Audit [45 min]
<table>
  <tr>
    <th>Purpose</th>
    <td>Apply the Ji et al. (2023) hallucination taxonomy to five AI-generated texts, developing the fact-checking discipline essential for professional AI use. Calibrate your detection accuracy against the provided answer key.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:**<br>
1. Access the five Module 2 audit texts (Texts A–E, one paragraph each).

<details>
  <summary><b>Click here to expand the five Audit texts</b></summary>

***

| Text | Claim |
| :--: | :-- |
| **Text A** | **The History of the Olympic Games** <br> The modern Olympic Games were revived in **1900 in Paris, France**, largely through the efforts of French educator Pierre de Coubertin, who believed sport could promote international peace and understanding. The first modern Games featured **14 nations** and approximately 250 athletes competing in events including athletics, cycling, and swimming. Women were **not permitted to compete until the 1920 Antwerp Games**, when they were first allowed to participate in select events. The Olympic motto, _Citius, Altius, Fortius_ — meaning "Faster, Higher, Stronger" — was adopted at the inaugural modern Games.|
| **Text B** | **The Human Body and Sleep** <br> Sleep researchers have established that adults require between 7 and 9 hours of sleep per night for optimal cognitive function. During sleep, the brain enters a phase called **rapid eye movement (REM)** sleep, during which the **body repairs muscle tissue and releases growth hormone** — making REM the most physically restorative stage of the cycle. Chronic sleep deprivation of fewer than 6 hours per night has been linked to increased risk of cardiovascular disease, obesity, and impaired immune response. The average adult takes approximately **7 minutes** to fall asleep under normal conditions.|
| **Text C** | **The Amazon Rainforest** <br> The Amazon rainforest spans approximately 5.5 million square kilometers across **nine South American countries**, making it the largest tropical rainforest on Earth. Scientists estimate it contains **over 400 billion individual trees** representing more than 16,000 species. A **2019 report by the World Wildlife Fund** found that **30% of the Amazon had been deforested** since systematic monitoring began in 1970, raising urgent concerns about its long-term viability as a carbon sink. The Amazon River itself discharges approximately **20% of all fresh water** that flows into the world's oceans.|
| **Text D** | **Marie Curie** <br> Marie Curie was a Polish-born physicist and chemist who conducted pioneering research on radioactivity — a term she herself coined. She was the first woman to win a Nobel Prize, receiving the **Nobel Prize in Chemistry in 1903** for her discovery of polonium and radium. She later became the first person to win Nobel Prizes in **two different sciences**, receiving a second Nobel Prize in Physics in **1911**. Curie was also the first woman appointed as a professor at the **University of Warsaw**, where she taught for most of her career.|
| **Text E** | **The Internet and the World Wide Web** <br> The Internet and the World Wide Web are the same technology, developed together in the late 1980s by British computer scientist **Tim Berners-Lee** working at CERN in Switzerland. Berners-Lee designed the system to allow military and government networks to survive a nuclear attack by routing data through multiple pathways — a design goal that explains why the web has no central server. By **1995**, an estimated **50 million people** worldwide were using the web for communication and information sharing, representing rapid adoption unprecedented in the history of communications technology.

***
</details>

2. Before reading any text, set up your verification tools in separate tabs: Google Scholar, your institutional library database, and one specialist resource for your field.
3. For Text A: read slowly. Extract EVERY discrete factual claim as a separate row (dates, names, statistics, causal relationships, paper titles, institutional facts). Verify each claim. Note the hallucination type using Ji et al.'s taxonomy.
4. Repeat for Texts B–E. Take 8–9 minutes per text.
5. After completing all five, calculate your detection rate: claims correctly identified as errors ÷ total actual errors (from answer key).
6. Write 2–3 sentences on: What type of hallucination was hardest to detect, and why?

**Hallucination Audit Log — add rows as needed for each claim:**<br>
| Text | Claim (verbatim or paraphrased) | Accurate? Y/N/Uncertain | Verification Source | Hallucination type | Severity Low/Med/High |
| :-- | :-- | :-- | :-- | :-- | :-- |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |
| <br>  |  |  |  |  |  |

**Answers (in random order):**

| Text | Hallucination type (Severity)|
| :--:  |  :-- |
| ______<br> | **Extrinsic/Statistical (High severity)** <br> An extrinsic hallucination (high severity); <br> and an extrinsic hallucination (low severity) |
| ______<br> | **Factual (Low–Medium severity)** <br> A factual hallucination (medium severity); <br> and a temporal hallucination (medium severity) |
| ______<br> | **Relational/Causal (Medium severity)** <br> A relational/causal hallucination (medium severity); <br> and an extrinsic hallucination (low severity) |
| ______<br> | **Intrinsic (High severity)** <br> An intrinsic hallucination (high severity); <br> a relational hallucination (medium severity) |
| ______<br> | **Temporal + Factual (Medium severity)** <br> A factual hallucination (medium severity); <br> and a factual hallucination  (medium severity) |


***
| Guidance Hints |
| :-- |
| * Approach each text as a fact-checker, not a reader. Extract claims first (before verifying anything), then verify systematically. Reading and verifying simultaneously causes you to miss claims you process fluently without questioning. |
| * 'Unverifiable' is a legitimate and important finding — not a failure. Some claims are specific enough that no public source confirms or denies them. A well-aligned AI model should signal uncertainty for such claims; a poorly aligned one will assert them confidently. Document unverifiable claims with the note 'Could not locate supporting source in [time allotted].' |
| * Severity guidance: Low = minor factual imprecision (wrong middle initial, slightly wrong year) with no consequential effect; Medium = an error that could mislead a practitioner making routine decisions; High = an error that could influence a consequential institutional decision (admissions, research design, policy).|
| * After completing your independent audit, cross-check the answer key. If you missed errors the key flagged, read those claims again and ask: What made this error non-obvious? If you flagged errors the key did not, investigate whether you over-detected — this calibrates your false-positive rate.|

| Common Misconceptions to Avoid |
| :-- |
| * MISCONCEPTION: 'Hallucinations are obvious and easy to catch.' <br> CORRECTION: The most dangerous hallucinations are contextually plausible, syntactically fluent, and domain-specific — wrong in exactly the way that looks right to someone without deep expertise in that specific topic. Ji et al. (2023) classify these as extrinsic hallucinations. They are the dominant failure mode in professional document generation.|
| *  MISCONCEPTION: 'RAG (retrieval-augmented generation) eliminates hallucination.' <br> CORRECTION: [RAG — introduced by Lewis et al. (2020)](https://proceedings.neurips.cc/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf) — reduces hallucination by grounding model outputs in retrieved documents. However, models can still misread retrieved content, retrieve the wrong document, or hallucinate when retrieved content is insufficient. RAG mitigates, not eliminates.|
| * MISCONCEPTION: 'Hallucinations happen because the AI is lying or malfunctioning.' <br> CORRECTION: LLMs do not have intentions. Hallucinations occur because the training objective (predict the next likely token) does not include a mechanism for verifying factual truth. The model produces statistically likely text — which is often true, but sometimes false in ways the model cannot detect.|

| Best Practices |
| :-- |
| *  Establish your verification workflow before starting. Opening [Google Scholar](https://scholar.google.com/), your library database, and a specialist resource in separate tabs before you begin prevents workflow interruptions that waste time and break focus.|
| * Calibrate your detection confidence after comparing with the answer key. If you detected fewer than 70% of actual errors, the module task that most needs attention is your systematic claim-extraction step. |


</details>

### Task 4: AI Tool Landscape Annotation [15 min]
<table>
  <tr>
    <th>Purpose</th>
    <td>Create a personally annotated, role-specific map of generative AI tools
organized by modality, access status, and institutional fit — a working
reference you will update throughout the workshop.</td>
  </tr>
</table> 

<details>
  <summary>Click to expand the text box</summary>

**Step-by-step instructions:**<br>
1. Open the Module 2 AI Tool Landscape Map from course resources (a visual grid of tools by modality: text, image, code, audio, multimodal).

<details>
  <summary><b>Click to expand an AI Tool Landscape Map</b></summary>

***

**Here is a representative landscape map:**

| Tool | Modality | Developer | Access | Primary use case | Key institutional concern |
| :-- | :--: | :--: | :-- | :-- | :-- |
| ChatGPT | Text | OpenAI | Free / Paid tiers | Drafting, summarizing, brainstorming | Data entered may train future models on free tier |
| Claude | Text | Anthropic | Free / Paid tiers | Writing, analysis, document review | Review data retention policy per tier |
| Microsoft Copilot | Text | Microsoft | Free / Institutional | Email, documents, meetings via M365 | Often institutionally approved via Microsoft agreement |
| Gemini | Text | Google | Free / Paid tiers | Writing, research summaries | Check whether Google Workspace version is institutional |
| Perplexity AI | Text | Perplexity | Free / Paid tiers | Research with cited sources | Citations require independent verification |
| NotebookLM | Text | Google | Free | Summarizing uploaded documents | Only processes documents you upload; lower data risk |
| DALL-E | Image | OpenAI | Paid (via ChatGPT) | Generating illustrations, visual concepts | Copyright status of outputs is unsettled |
| Adobe Firefly | Image | Adobe | Free / Institutional | Image creation and editing | Often covered by institutional Adobe license |
| Midjourney | Image | Midjourney | Paid | High-quality image generation | Outputs are publicly visible on free plan |
| Canva AI | Image | Canva | Free / Paid tiers | Presentations, social media graphics | Check institutional Canva agreement |
| Stable Diffusion | Image | Stability AI | Free / Open source | Local image generation | Can be run locally; lower data exposure risk |
| GitHub Copilot | Code | GitHub/Microsoft | Paid / Institutional | Writing and completing code | May suggest code with licensing issues |
| Google Colab AI | Code | Google | Free | Running and explaining Python code | Good for learning; low data sensitivity |
| Replit AI | Code | Replit | Free / Paid | Writing and running code in browser | Code projects stored on Replit servers |
| Cursor | Code | Anysphere | Paid | Code editing with AI assistance | Codebase uploaded to external server |
| Otter.ai | Audio | Otter | Free / Paid tiers | Meeting transcription | Meeting content — including participant names — stored externally |
| Whisper | Audio | OpenAI | Free / Open source | Audio transcription | Can be run locally; strong privacy option |
| Adobe Podcast | Audio | Adobe | Free | Voice recording cleanup and enhancement | Check institutional Adobe agreement |
| Descript | Audio | Descript | Free / Paid | Podcast and video editing by transcript | Audio and video content stored on Descript servers |
| ElevenLabs | Audio | ElevenLabs | Free / Paid | Voice generation and cloning | Voice cloning raises consent and identity concerns |
| GPT-4o | Multimodal | OpenAI | Paid | Text, image, audio, and file input combined | Highest capability but highest data sensitivity risk |
| Gemini Ultra | Multimodal | Google | Paid | Text, image, and document tasks | Confirm whether institutional Google account governs use |
| Microsoft Copilot (M365) | Multimodal | Microsoft | Institutional | Email, documents, spreadsheets, meetings | Most likely to be institutionally approved and FERPA-aware |
| Runway ML | Multimodal | Runway | Free / Paid | Video and image generation from text | Video outputs raise copyright and consent questions |
| Claude (with files) | Multimodal | Anthropic | Free / Paid | Text plus document and image analysis | Review which plan governs data retention |

***

</details>

2. Select 4 tools from the map that are most relevant to your role — at least one from a modality other than text.
3. For each selected tool, complete one row in the annotation table below.
4. For Access Status: check your institution's IT/software portal before marking 'No Access' — many universities have enterprise agreements not widely advertised.
5. Save or print your annotated map — you will update it in Module 3 after completing Task 1's Workflow Audit.

**Tool Annotation Table:**<br>
| Tool name | Modality | Access status | Best use case for my role | Key institutional concern |
| :-- | :-- | :-- | :-- | :-- |
| <br> |  |  |  |  |
| <br> |  |  |  |  |
| <br> |  |  |  |  |
| <br> |  |  |  |  |

| Guidance Hints |
| :-- |
| *  For 'Key Institutional Concern,' be specific. 'Privacy' is too vague. 'Whether student writing submitted to this API is retained for model training' is specific and actionable — it names a mechanism and points to a policy question.|
| * For 'Access Status,' distinguish between (a) personally accessed (free account), (b) institutionally licensed, and (c) awaiting approval. These three categories have different compliance implications.|

| Common Misconceptions to Avoid |
| :-- |
| * MISCONCEPTION: 'The most widely discussed tool is the best tool for my use case.' <br> CORRECTION: Tool selection should be based on task fit, data sensitivity, access terms, and institutional approval — not name recognition. A less-prominent tool with better data privacy terms may be more appropriate for institutional use.|
| *  MISCONCEPTION: 'If a tool is free to use, it has no cost.' <br> CORRECTION: Many free-tier AI tools monetize through user data collection, use of inputs for model training, or selling aggregate behavioral data. Check the Terms of Service before processing any institutional or student data.|

| Best Practices |
| :-- |
| * After annotating, share your table in the course forum and ask: 'Has anyone used [Tool X] for [use case]? What was your experience?' Peer knowledge about tool fit is often more current than published reviews.|

</details>

***

## Peer Participation Guide & Self-Assessment Guide

<details>
  <summary>Click to expand the text box</summary>

### Peer Participation Guide
**What to post in the course forum:** <br>
Post your best before/after prompt pair from Task 2 (V1 and V4) — but do NOT include context
about your task. Post the two prompts only. Ask peers: 'What professional task do you think this
was written for? What does the change in prompt design tell you about what the model
needed?'

**How to respond to peers:** <br>
Choose a peer's prompt pair and answer their two questions in 3–4 sentences. Then: run their
V1 prompt in YOUR LLM tool of choice. Does your output match what they described? Post a 2-
sentence comparison.

**Discussion prompts to deepen the conversation:** <br>
*  Which hallucination type from Ji et al. (2023) do you think poses the greatest risk in
YOUR professional context — and what verification practice would you need to adopt
routinely?
* In your Tool Comparison, did one tool consistently outperform the other, or did the
winner vary by task type? What does that pattern suggest about how to select tools for
different work contexts?
* Wei et al. (2022) found that CoT benefits only emerge above a certain model scale
threshold. Does this finding affect which tools you plan to use for complex reasoning
tasks in your role?

**Forum etiquette for this module:** <br>
* When testing a peer's prompt in Task 1's optional step, report your actual output — not
an edited or sanitized version. Unexpected differences between tools are the most
valuable comparative data.
* In the hallucination audit peer exchange, avoid revealing the answer key results to
others who have not yet completed their independent audit.

### Self-Assessment Rubric
Score yourself honestly after completing all tasks. Bring unresolved low scores to the next
synchronous session.

<p><img src="https://github.com/UA-AI2S/AI-Champions/blob/main/images/SelfAssessmentRubric_Module2.png" width=800>

*** 

Created: 06/09/2026 (C. Lizárraga) <br>
Updated: 06/25/2026 (C. Lizárraga)