# Prospective study of evidence sufficiency in permission-related change reviews

Mohammed Arief · Protocol 1.0 · Prepared 21 December 2026 · Australia

## Scope and prior knowledge

This plan concerns a new, public-record feasibility study. Registration is effective only on an external registry's timestamp. This file alone does not establish registration. The original synthetic paper, its revisions and a 15-record retrospective feasibility sample have already been analysed. None contributes observations to this study. The feasibility sample exposed a high frequency of successful workflow summaries and incomplete evidence. The prospective question and sampling rule were chosen with that knowledge.

A successful workflow is evidence about a software process. What fraction of successful test summaries would still be insufficient to support closure under an application-level evidence policy? We expect at least one successful summary to be insufficient. No inference about the prevalence of unfixed defects follows.

## Eligibility, time and stopping

Start at 00:00 UTC on the first day of the first full calendar month after a registry timestamp and after any required approvals. Record that month before sampling. Observe three complete calendar months. Project strata are apache/superset, grafana/grafana, immich-app/immich and nextcloud/server. Use GitHub search for each stratum with is:pr is:merged fix permission in:title and merged:START..END in UTC. Save query, time and ordered results. Require creation and merge within the window. Page through results, then order by merge time and PR number ascending. Take the first 10 eligible records in each project or all if fewer. No replacements based on results. Preserve empty strata, inaccessible records and API errors. Cap 40 PRs for feasibility. This is a descriptive census of a fixed selection, with no claim of statistical power.

At 7 days after window end, begin capture. Complete capture within 72 hours. Record deviations if an outage intervenes. Record final PR head SHA, PR number, merge SHA and commit-specific workflow summaries for the head. Never interchange head and merge. Identify workflow names containing the substring test ignoring case. Take the smallest numeric run ID among these, regardless of conclusion, and collect job metadata from the latest available attempt. Preserve run IDs, query timestamps, available job pages, and whether attempts, head SHA and event times were independently verifiable. Explicitly record missing runs and pages. No code execution, live probes, hidden or private records. Do not identify or evaluate individual contributors.

## Evidence and independent judgement

The decision concerns whether the public packet alone demonstrates a repair in the intended deployment. Freeze the packet before review. Include the PR title and description with personal identifiers removed, project, target revision, selected report and permitted job summaries. Include publicly linked, redacted deployment and test records if explicitly referenced in the original PR description and obtainable at capture. Preserve quotation boundaries and redact credentials. No later reports. Archive the exact material viewed under appropriate access controls. Do not redistribute raw third-party prose without permission.

Two qualified reviewers separately decide whether the change concerns access enforcement. Use IN, OUT or UNCLEAR. Classify target/run binding, forbidden operation and legitimate control using the attached codebook. Reviewers see no model prediction, other vote or aggregate. Reviewers must disclose conflicts and not judge their own project. A third reviewer independently rates disputes before seeing the original reasons. Record final resolution with evidence or mark unresolved. Do not count AI, PR maintainers' existing reviews or unreturned invitations as study reviewers.

## Analysis

Primary denominator consists of IN records whose selected workflow reports success and whose action was adjudicated. Primary numerator counts VERIFY decisions. Report raw numerator, denominator and proportion overall and separately by project. If zero denominator, report undefined. The directional observation is supported only if at least one qualifying VERIFY is observed. Do not infer equivalence from zero. Count OPEN separately. Also display all dispositions, missingness, raw reviewer agreement before adjudication and an unresolved-case sensitivity range among IN successes with unknown action, treating all unknown actions as either VERIFY or non-VERIFY. Do not impute inaccessible evidence. Describe repeated backports and report results retaining only the earliest member per explicitly linked backport family as sensitivity analysis. No row-level significance tests. Publish deviations and counts, including null outcomes.

## Boundary and disclosure

The public sample cannot independently establish the underlying state of a deployed application. It supplements the separate matched-ticket study, which needs authorised real deployment evidence, a frozen extractor and an independent test split. This protocol does not preregister prior results or a future model comparison. Generative AI assisted with protocol drafting and retrospective data organisation. The author is responsible for registration and oversight.
