# Independent evidence review

Use one assigned form. Examine only its packet. Do not follow external links, consult other reviewers or use an AI system for labels. Keep identifiers and source fields unchanged. State relevant qualifications, independence, consent for use of your judgements, and conflicts separately. Refer cases involving your own work to the coordinator. Use a private channel to return the completed form. Record evidence in your own words, without sensitive details.

- scope — IN for permission enforcement, OUT for an unrelated change such as display text, UNCLEAR when the packet does not resolve scope.
- target — MATCH only if the report demonstrably concerns the service, deployed build, operation, test and relevant run. MISMATCH for an explicit difference. UNKNOWN for absent or ambiguous bindings. A source commit alone does not establish deployment.
- forbidden — DENIED, SUCCEEDED or UNKNOWN from the actual restricted operation. A workflow outcome alone does not establish the operation's effect.
- control — PASSED, FAILED or UNKNOWN from the legitimate operation.
- action — NA for OUT or UNCLEAR. For IN use VERIFY unless there is sufficient matching evidence. Use OPEN for a matching report showing the forbidden action succeeded. Use CLOSE only for a matching report showing the restricted operation denied and legitimate control passed. Refer conflicting evidence to adjudication.
- evidence — cite visible packet fields supporting the judgement or identify missing observations. notes is optional.

The retrospective forms include only PR and CI metadata. The future study allows additional frozen records. These are different evidence sets. In the retrospective packet run_id identifies the selected run and head is the revision used to query GitHub. Treat rows as evidence assessment tasks. No live tickets will change.

The coordinator distributes R1 and R2 separately. R3 is reserved for disputed rows. Keep original forms, record first-pass agreement and capture a signed or otherwise attributable decision log with the final rationale for each dispute. Do not infer consent or a final outcome from silence.
