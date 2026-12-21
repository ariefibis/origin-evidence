# When a WAF blocks the retest

## Version 2.0 · Auditing evidence loss in automated vulnerability closure

**Research preprint · 21 December 2026 · Not peer reviewed.** Independent technical review and human adjudication remain outstanding. No formal similarity report or plagiarism certification has been issued for this version.

[Read the Version 2.0 PDF](WAF-Preprint-v2.0.pdf) · [Download the reproducibility supplement](WAF-Supplement-v2.0.zip) · [Verify files](SHA256SUMS)

Mohammed Arief · Independent Cybersecurity Researcher, Australia

The paper tests when evidence becomes indistinguishable to a deterministic decision system. In two paired synthetic sets the word encoder permits the same best achievable accuracy. To retain all 192 verified fixes, however, it forces at least 96 unsupported closures with familiar identifiers and 288 with renamed identifiers. These counts describe the constructed samples only.

Version 2.0 adds decision-specific bounds, a character-based comparison and a controlled test of quoted reports. The earlier WAF pilot is inconclusive. The study uses synthetic records and discloses generative AI assistance. After extracting the supplement, see its README for the Python 3.12 reproduction steps.

The [prospective study](Prospective-Protocol.md) and [reviewer codebook](Codebook.md) concern separate future work. No prospective results are claimed here.

## Version 1 archive

[Zenodo v1](https://doi.org/10.5281/zenodo.25072814) · [Original GitHub snapshot](https://github.com/ariefibis/origin-evidence/tree/54014170fe9d8277ba763deb92f6783059ae1371)

The remaining documentation, figures, original manuscript and framework below refer to Version 1.

[Download code and data](origin-evidence-source.zip) · [Read the PDF](WAF-Evidence-Study.pdf) · [Manuscript text](Paper.md) · [Inspect the results](summary.csv) · [Study limitations](interpretation.md)

What happens when a security reviewer receives a blocked retest or a passing check from a different deployment? In the single-model pilot, neither blocking nor cancellation prompted unsupported closures. In a separate classifier experiment, unfamiliar build and route identifiers exposed a limitation in the fitted text representation. The two experiments cannot establish a ranking across models.

![Unsupported closures across 192 build or route mismatches](renaming.png)

The graph counts unsupported closures out of 192 per naming scheme. The text SVM and neural network each moved from 0 to 192. These are controlled cases with repeated templates, not independent incidents.

### Reproduce from a clean extraction

Download and extract [the complete framework](origin-evidence-source.zip) first. All script and dataset paths below refer to that archive. Use Python 3.12. The reference run used Python 3.12.16 on Linux with the versions in requirements.txt. From PowerShell in the extracted origin-evidence directory run the following.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe reproduce.py
```

On Linux or macOS use python3.12 to create the environment and .venv/bin/python for both subsequent commands. Installation requires package access. Analysis then runs offline. Use a working copy. The script regenerates records and scores, refits supervised models, audits feature collisions, generates figures and runs tests. It reports byte differences against your starting files. Line endings, libraries and CPU may affect bytes. The independent hash manifest verifies the original contents. The script rescores frozen generative decisions and does not query a hosted model.

### How to inspect the evidence

- agent_inputs contains the six exact batch prompts. agent_outputs contains the corresponding decisions manually transcribed from six final replies. A/B are plain, C/D checklist, E/F supplementary plain/checklist. One ticket ID per response row. These are not raw provider logs.
- batches.py and extra_batches.py regenerate those prompts and the keys. score.py checks order, IDs and hashes. outputs/agent_decisions.csv joins the decisions to the expected labels. Each packet appears twice. Never split these rows at random.
- lab.py contains the original dataset and controls. Its optional one-ticket Ollama adapter was mock-tested only and is separate from the reported sessions. planning.py is a planning tool for independent matched pairs, inapplicable to pooled template rows.
- validation_extra.py is the separately authored 24-case generator. transfer.py generates held-out policy families. See data/training.jsonl and data/transfer.jsonl. Only the visible field is for models. The remaining fields are scoring metadata.
- models.py fits three algorithms with two representations. outputs/predictions.csv gives every classifier decision, summary.csv gives counts by naming scheme and paired.csv gives switch counts and leave-one-family-out ranges. Metrics are counts except macroF1 and percentage-point fields.
- probe.py quantifies vector collisions and post hoc training augmentation. robustness.py runs post hoc build swaps and mismatched negative proofs. These probes overlap the main grid. charts.py reads output tables to regenerate the three PNGs.
- docs/design.md and its SHA-256 manifest record the local plan before primary scoring. No public preregistration. The supplementary tasks were added later.
- docs/sources.csv is the initial broader reading list. docs/manuscript-sources.csv follows manuscript numbering and supersedes it for citation. docs/search-log.csv records the initial search. The review was targeted, not systematic.

### Independent review and release

Give each reviewer only the instructions and their own blank CSV from the separate review kit. To regenerate blank files run python review.py --prepare ../NewReview in a new directory. After receiving two completed independent forms run python review.py --score ../NewReview/Reviewer-A.csv ../NewReview/Reviewer-B.csv to obtain raw agreement, unweighted Cohen kappa and IDs needing review. Preserve original responses, adjudicate disagreements and rerun affected findings under a new version. Never commit private review responses.


[Language model summary](agent_summary.csv) · [References](manuscript-sources.csv) · [File hashes](SHA256SUMS)
