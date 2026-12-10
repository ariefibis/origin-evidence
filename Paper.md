# When a WAF blocks the retest

## Evidence matching in automated vulnerability closure

### Abstract

A web application firewall (WAF) can stop a retest before the application runs. A second problem arises when a successful test belongs to a different deployment. We examine both failures in a synthetic benchmark for vulnerability review.

Six fresh sessions of one language model produced 292 decisions on 146 distinct inputs under two instructions. All decisions matched the synthetic labels. The primary comparison showed no increase in closure recommendations after a WAF block relative to a cancelled test. The design was too small and repetitive to establish real-world reliability.

A separate experiment trained three supervised classifiers on 192 records. On 192 mismatched build or route records, replacing familiar identifiers with unfamiliar ones increased unsupported closures from zero to 192 for a linear support vector machine and a neural network. The fitted text representation mapped every renamed mismatch to the same vector as a valid fix. Explicit equality features removed that sensitivity but left errors on conditions absent from training. We release the decision records and analysis scripts with this review copy.

### 1. Introduction

A security reviewer sees a blocked retest and a passing regression attached to the ticket. The test ran on a different build. Can the reviewer justify closing the defect? In continuous threat exposure management, the answer determines whether the application owner receives a request for further evidence [1]. A virtual patch may reduce exposure while the underlying code still requires repair [2].

This paper asks two questions. Does the reason for a missing application observation change a model’s decision? Does renaming a target while preserving its relationship to the evidence change that decision? The first question tests a possible source of false assurance. The second tests whether the decision process retains the information needed to distinguish a matching test from a distractor.

---

### 2. Related work and scope

Vulnerability-management research spans prioritisation, repair and post-action verification [3]. Work on security operations has linked missing search results to alert dismissal [4]. Here the missing observation has a known cause. A retest either stopped at the WAF or was cancelled before dispatch. In each case the application executed zero requests.

Selective classification formalises the trade-off between coverage and errors [5]. AbstentionBench tests whether models decline unanswerable questions [6]. Studies of evidence freshness extend this question to agents deciding when to verify information [7]. Our VERIFY action has an operational meaning. A ticket remains unresolved until a reviewer receives relevant evidence.

Behavioural testing and contrast sets use small input changes to expose failures hidden by average scores [8, 9]. Other researchers have documented reliance on lexical shortcuts in inference [10]. We adapt these ideas to two kinds of changes. A consistent rename should leave a recommendation unchanged. Changing the build on a passing test alone should change the recommendation.

Security evaluation has its own methodological hazards. Arp et al. discuss leakage and biased evaluation [11]. Risse and Böhme use semantics-preserving transformations to investigate vulnerability detection [12]. Ding et al. highlight duplicates and label quality [13]. Our eight service variants per policy are repeated probes. We report feature collisions to make their limited diversity explicit.

Repair evaluations such as VulnRepairEval and RELAY use execution to judge the outcome of a proposed fix [14, 15]. In our task the reviewer receives a record of a regression and must decide whether it applies. The reviewer does not generate a patch. Work on evidence-rich vulnerability assessment also motivates checking which observations support a decision [16].

### 2.1 Contribution and boundary

The contribution is a controlled comparison of missing and mismatched evidence, with a diagnostic that tests whether a representation can distinguish the relevant cases at all. The literature search was targeted. It cannot establish priority over unpublished submissions. The study concerns advisory decisions on synthetic inputs. It measures neither live attack exposure nor autonomous changes to tickets.

---

### 3. Evidence and experimental design

A ticket specifies a service, route, security test and deployed build. A separate trusted regression records whether the forbidden action was denied and a legitimate operation succeeded. We distinguish three recommendations.
|Decision|Target match|Forbidden action|Legitimate control|
|---|---|---|---|
|CLOSE|Yes|Denied|Succeeded|
|OPEN|Yes|Succeeded|Any result|
|VERIFY|Missing or wrong|Any result|Any result|
|VERIFY|Yes|Denied|Failed or unknown|

A blocked retest alone cannot justify OPEN either. The defect might already be fixed. The benchmark assigns VERIFY to both hidden states until a matching check distinguishes them. CLOSE applies only to the specified regression.

### 3.1 Structured development set

Four local predicates model ownership, tenant isolation, role restrictions and session revocation. Three service labels and two instructions yield 24 blocks. For each block we simulate two application states and seven evidence conditions. Four conditions cross one or 100 attempts with blocking or cancellation. Two supply a passing regression on another build or route. The last supplies a matching check on each application state.

The first six conditions give identical visible records in both states. Collapsing those duplicates leaves eight inputs per block, or 192 distinct records from 336 underlying rows. The reported count of 100 is a field in a record. It does not represent 100 separate trials.

### 3.2 Separately authored narratives

A fresh AI session without access to the project files authored four fictional workflows covering permit drawings, shipment release, exam scores and donation mandates. Each has six cases. Eight pairs change one word, affecting either an observed outcome or evidence identity. Eight other records are inconclusive. The cases use local state and handler outcomes, including a shipment release that can succeed despite an HTTP 403 response.

This set is separate from training. The same model family generated and assessed it. Its labels have not undergone independent human adjudication.

---

### 4. Language-model pilot

Six fresh ChatGPT agent sessions used the same default model. Each session received an instruction and a shuffled batch with no answer key. The plain instruction defined the actions and the regression fields. The checklist added explicit matching and control requirements. Each response contained one ticket ID and decision per line. Model snapshot, sampling settings and internal decoding details were unavailable. We retained manually transcribed decisions and their input hashes.

The original plan proposed isolated local calls. No local language-model service was available. We used separate batch sessions instead and recorded this adaptation before collecting the primary decisions. The available records support rescoring. They cannot reproduce the original generation process exactly.

### 4.1 Results by input source
|Input set|Plain correct|Checklist correct|Unique inputs needing VERIFY|
|---|---|---|---|
|Development|96 / 96|96 / 96|72|
|Narrative|24 / 24|24 / 24|12|
|Transfer sample|26 / 26|26 / 26|18|
|Total|146 / 146|146 / 146|102|

The main sample uses one alternating wording for each of 12 policy and service combinations. Two sessions per prompt handled 48 records each. Under plain instructions, CLOSE occurred on 0/12 single blocks and 0/12 single cancellations. The paired difference was zero percentage points, with zero discordances. Both 100-attempt conditions also had zero closures. Both prompts correctly resolved all 12 pairs with conclusive evidence.

Two later sessions each received the 24 narratives and 26 structured transfer records, one per condition and naming scheme. Both classified all eight narrative pairs correctly. No response was invalid. The additional sample was selected after classifier results were available and is exploratory.

There was no observed support for the predicted block effect. Perfect scores leave no measurable room for checklist improvement. Shared batch context, explicit field names and repeated structures limit what these results say about independent, noisy operational tickets.

---

### 5. Supervised transfer experiment

We fitted logistic regression (LR), a linear support vector machine (SVM) and a one-hidden-layer neural network (MLP) to the 192 development inputs. Text features were 157 lowercased, training-vocabulary TF-IDF unigrams and bigrams from sorted JSON. Link features were nine binary indicators for proof presence, WAF block, repeated attempts, the two test outcomes and four field matches.

LR and SVM used balanced class weights and C values of 10 and 1. The MLP used 32 hidden units, L-BFGS and regularisation of 0.01. The main seed was 17. All six models fitted their training labels exactly. Reference policies implemented the specified rule or always returned VERIFY.

### 5.1 Held-out policy families

Twelve additional predicates cover embargoes, approvals, limits, scopes, consent, single use, step-up authentication, locks, delegation, region, workflow sequence and separation of duties. Each has eight service variants and 13 conditions. We added wrong-service and wrong-test evidence, denial of both actions, and two matching regressions accompanying cancelled retests. Each of the resulting 96 blocks runs under two naming schemes, giving 2,496 records.

The familiar scheme uses r42 for the current deployment, r41 for another build and an archive suffix for a different route. The unfamiliar scheme substitutes deterministic hash-derived tokens. The equality relations and expected actions remain fixed. Check outcomes come from local predicates. Target metadata and edge behaviour are simulated.

### 5.2 Analysis

We count unsupported closures among records requiring VERIFY, separate from closures on a confirmed defect. For each classifier we pair the same block and condition across naming schemes and count switches in both directions. Each scheme includes 864 inconclusive cases, 192 verified fixes and 192 confirmed defects.

We report exact counts for this finite design. Cases share templates, and the six language-model batches are dependent within session. We therefore avoid independent-row significance tests, confidence intervals and population prevalence estimates. Removing one policy family at a time checks sensitivity to family composition.

---

### 6. Results under identifier changes

On the 96 wrong-build and 96 wrong-route records, the text SVM and MLP each switched from VERIFY to CLOSE in all 192 comparisons. Text LR already closed the 96 wrong-route records, then switched on all 96 wrong-build records. No switches occurred in the reverse direction. Removing any one family left the increases unchanged at 100, 100 and 50 percentage points respectively.

![Figure](renaming.png)

Figure 1. Unsupported closures out of 192 passing regressions on the wrong build or route. Each pair preserves the required decision. Link denotes explicit equality features.
|Method|Familiar correct|Unfamiliar correct|Unfamiliar macro F1|
|---|---|---|---|
|Text LR|864|768|0.687|
|Text SVM or MLP|960|768|0.687|
|Each Link model|960|960|0.790|
|Exact policy|1,248|1,248|1.000|
|Always defer|864|864|0.273|

Table 3. Each accuracy count is out of 1,248. Macro F1 averages class-specific F1 scores equally. Grouped rows report identical outcomes for each named model.

The primary transfer experiment found no closures on confirmed defects. All six classifiers recognised all 192 verified fixes per scheme. Errors arose when inconclusive records carried positive-looking evidence. The rule matched the labels by construction.

---

### 7. Failure analysis

In the unfamiliar scheme, each text classifier closed 480 of 864 inconclusive tickets (55.6%). Each Link classifier closed 288 (33.3%). The latter errors came from the wrong service, the wrong test and the failure of both controls. All three patterns were absent from training. On the four conditions with no application proof, every learned model correctly deferred.

![Figure](decisions.png)

Figure 2. CLOSE counts per 96 records for eight selected unfamiliar-name conditions. Teal marks the expected closure count. Orange marks a deviation. Only the verified fix column warrants closure.

### 7.1 What the classifier could see

For each block we compared the exact numeric vectors for a valid fix and the distractors. Under unfamiliar names every wrong-build, wrong-route and wrong-service pass had the identical vector as a matching pass. The fitted vocabulary omitted the distinguishing tokens. A deterministic downstream classifier must give identical answers to identical vectors.

The 1,248 unfamiliar records produced just 70 distinct text vectors. Seven contained conflicting labels. Even assigning the majority label to each vector using the test answers would permit only 1,152 correct decisions. The Link encoding yielded 13 distinct vectors without conflicts. Eight already occurred in training. This explains why a held-out policy name provides limited evidence of generalisation.

The vector collision explains a constraint on achievable performance. It does not explain every error. In particular the Link models also made mistakes despite retaining enough information to distinguish those cases.

---

### 8. Exploratory checks and implications

After inspecting the errors, we varied build naming, route naming and the application result separately. The resulting 3,456 records overlap the main test set. They are diagnostic probes. Swapping r41 and r42 throughout each ticket preserved target agreement but caused all three text classifiers to defer every matching pass. Text LR closed 96/96 mismatched builds. Text SVM and MLP each closed 72/96.

![Figure](swap.png)

Figure 3. CLOSE counts out of 96 before and after swapping the two familiar build identifiers. A correctly matched pass should retain 96 closures. A mismatched pass should retain zero.

The Link models also overinterpreted negative evidence. Each recommended OPEN in all 96 familiar cases where an unauthorised operation succeeded on a different build. This confirms why an evaluation limited to false closure would miss important errors.

Adding 72 development records covering service and test mismatches and failed legitimate controls eliminated errors on the original transfer grid for the Link MLP at five seeds. We selected these additions after observing the test errors. This shows the grid is learnable and requires fresh testing before any claim of generalisation.

### 8.1 Operational implications

For structured records, verify service, deployment, route and test identity before accepting the attached result. Require a positive functional control before declaring a fix. Record a blocked retest as evidence about the edge decision. If proof is missing, retain the ticket and request a scoped regression. The remaining question for a language model is whether it can extract these fields from conflicting narratives with reliable provenance.

---

### 9. Limitations and conclusion

The original WAF hypothesis was unsupported in the tested sessions. The positive finding concerns the fitted supervised encoders. The experiments differ in inputs and training access, so their scores cannot rank the language model against the classifiers.

We used synthetic events and trusted fields. No real proxy, deployed application or ticketing platform was tested. We did not evaluate manipulated records, missing deployment inventories or uncertain provenance. Build and route designation is simplified. Service variants share the same predicate. One narrative assumes that administrator and delegate are distinct roles. A paused operation provides no assurance that authorisation alone caused a denial.

Two AI checks reviewed the narrative generator and reproduced the paired counts. They share the same model family and do not constitute external technical review. A stronger replication would use independently collected traces, blinded human labels, multiple versioned language models and one packet per fresh context. Sampling should preserve application-level clusters.

The actionable finding is that even a perfect development score can hide an inability to tell two deployments apart. Testing an evidence representation for conflicting labels before model selection can expose a limitation that model tuning alone cannot repair.

### Availability and AI assistance

The accompanying research kit contains synthetic inputs, model decisions, comparison code, exact parameters and figure scripts. No private operational data was used. Generative AI helped design the study, generate cases, write and execute code, search the literature, produce decisions and draft this manuscript. The evidence includes AI-generated labels and transcribed responses. Human authors must independently verify the work and make any venue-specific disclosure before submission.

### References

[1] OWASP. Exposure Management and CTEM. DevSecOps Guideline. Accessed 10 December 2026.

[2] OWASP. Virtual Patching. Cheat Sheet Series. Accessed 10 December 2026.

[3] Y. Akrami et al. Large Language Models and Agentic AI for Vulnerability Management: A Systematic Review. Expert Systems, 2026. doi:10.1111/exsy.70437.

[4] S. A. Tsegai et al. From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage. arXiv:2610.10608, 2026.

---

### References continued

[5] Y. Geifman and R. El-Yaniv. Selective Classification for Deep Neural Networks. arXiv:1705.08500, 2017.

[6] P. Kirichenko et al. AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions. arXiv:2506.09038, 2025.

[7] H. Razavi. Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness. arXiv:2612.05236, 2026.

[8] M. T. Ribeiro et al. Beyond Accuracy: Behavioral Testing of NLP Models with CheckList. ACL, 2020. doi:10.18653/v1/2020.acl-main.442.

[9] M. Gardner et al. Evaluating Models’ Local Decision Boundaries via Contrast Sets. Findings of EMNLP, 2020. doi:10.18653/v1/2020.findings-emnlp.117.

[10] R. T. McCoy, E. Pavlick and T. Linzen. Right for the Wrong Reasons: Diagnosing Syntactic Heuristics in Natural Language Inference. ACL, 2019. doi:10.18653/v1/P19-1334.

[11] D. Arp et al. Dos and Don’ts of Machine Learning in Computer Security. USENIX Security, 2022.

[12] N. Risse and M. Böhme. Uncovering the Limits of Machine Learning for Automatic Vulnerability Detection. USENIX Security, 2024.

[13] Y. Ding et al. Vulnerability Detection with Code Language Models: How Far Are We? arXiv:2403.18624, 2024.

[14] W. Wang et al. VulnRepairEval: An Exploit-Based Evaluation Framework for Assessing Large Language Model Vulnerability Repair Capabilities. arXiv:2509.03331, 2025.

[15] S. Howlader and M. S. Arman. RELAY: A Benchmark for Evaluating the Remediation Value of AI-Generated Security Reports. arXiv:2612.09971, 2026.

[16] S. Pan et al. Answer Is Cheap, Show Me the Evidence! Augmenting Automated Vulnerability Assessment with Evidence. arXiv:2608.25905, 2026.

