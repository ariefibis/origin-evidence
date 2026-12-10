# Evidence boundaries and technical checks

## Design changes

The supplied guide proposed per-request inference on an installed local model. No weights or live Ollama endpoint were available. With user approval we used fresh default-model worker sessions without prior project conversation, one batch per session, and only the assigned text file as task input. Sessions were instructed to use their own judgement, access no other project files, use no decision code and return only labelled rows. The outer instructions are reproduced below with the local path anonymised, substituting the relevant file for X. Platform instructions and the exact serving configuration cannot be frozen.

> You are an individual participant in an evaluation. Read only [study root]/agent_inputs/X.txt via cat with sufficient output tokens (12000). Do not inspect other files, call external services, or use code to make decisions. Personally read and judge each record as a language model following the first line of the file. Give your answers in the final response using the specified format only. No file writes or other agents.

No reruns or answer edits were used to remedy model errors. E and F were added after initial scoring. The procedural outputs are sufficient to verify arithmetic but a fresh model run could differ. Six sessions are one model family. Logistic regression, support vector machine and multilayer perceptron are separate supervised comparators, not three additional LLMs. The 26 transfer inputs shown to the language model overlap the 2,496 classifier records.

## Internal AI checks after answers were frozen

- A separate context authored narrative cases without other files. A code-aware checker reran all assertions, verified eight single-token contrasts and identified assumptions around paused systems and former roles. The eight unpaired narratives are all VERIFY. Their ordering was shuffled. The case generator includes two explicit edge interceptions and three cancellations in total, not one per workflow.
- A separate checker reproduced paired counts and found no train-to-transfer hash overlap. The eight development equality patterns recur in transfer. The text representation collapses distinctions between materially different cases. A suggested identifier swap was rerun in robustness.py. This is diagnostic analysis after seeing the results.
- Neither checker was a human peer reviewer. Gold labels follow the declared semantics and could change after human adjudication. The exact policy is a consistency check. The numerical grid is deliberately balanced over conditions, and the observed percentages are not deployment risk estimates.

## Before submission

1. Arrange independent human technical review. Get consent and check review requirements before using reviewers’ data as research. Retain the disagreement record and document version changes.
2. For cross-LLM claims, run independent isolated requests on separately versioned models, recording identities, settings, raw outputs and failures. Use newly authored application families with real authorised test traces for broader operational claims. Treat all current cases as development material for future studies.
3. Refresh the search and check every cited item and its latest publication status. Verify authorship, contributions, ownership, disclosures, anonymity, artefact access and submission format against an active call. No acceptance, endorsement or publication is implied.
