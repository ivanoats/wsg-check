# S5: Define evidence format v1

Repository: wsg-check. Starts when: S3 is merged. Two pull requests: `codex/S5-evidence-adr`, then `codex/S5-evidence-output` after the maintainer accepts the ADR.

## Why

A report should let someone else see what was checked, how, and what is still unknown. Today `CheckResult.successCriterion` is free text (`src/core/types.ts:42`), so results can't be traced to WSG criterion IDs. A run with no scoreable checks scores 100 (`src/core/scorer.ts:118`). Line numbers are from commit `9b69779`.

wsg-check has no WSG conformance threshold. `--fail-threshold` is a score for failing a build (`src/cli/index.ts:200`), and is unrelated. [WSG section 1.4.3](https://www.w3.org/TR/2026/NOTE-web-sustainability-guidelines-20261214/#conformance-threshold) (14 December 2026, read 2026-12-21) sets full conformance at 80% of applicable success criteria, requires evidence for each exclusion, and says that the threshold may change. An editor's note marks the whole section as work in progress. Most criteria need human judgment, so automated checks can't establish that percentage.

## First pull request: the ADR

Write the next free ADR number, with status Proposed, and a JSON Schema draft with two hand-written examples. Decide:

1. **Record.** For each success criterion: WSG release, guideline and criterion ID, scope (URL and what was fetched), applicability with a reason, evidence items, and assessment status.
2. **Evidence item.** Source (automated check, outside service, or person), tool and version, time, method, observed value, and limits. Allow for a failed or blocked measurement, using the outcomes from S1.
3. **Status.** Proposed: an automated check adds evidence that supports or counts against a criterion, but a criterion stays "not assessed" until a person records a judgment. Say what this costs and list the alternatives.
4. **Threshold.** Keep the conformance rule as data, tied to the WSG release: 80%, the calculation basis, the section link and "work in progress". Allow an override that the output names. Calculate a percentage only from recorded human judgments, and show how many criteria are still unassessed.
5. **Hosting electricity.** Categories for evidence: regional grid, dedicated fossil generation, on-site renewable, contracted renewable, backup generation, and unknown. Unknown is the default. Have `source_checker` find out from the Green Web Foundation's own documentation what a listing proves, and whether it can support any of these categories. Until that is sourced, record a listing as evidence with the category unknown.
6. **Compatibility.** How it relates to the current JSON report, how it is versioned, and whether to reuse an existing vocabulary. Have `source_checker` look at W3C EARL and carbon.txt before you propose a new one.

Stop there. The maintainer accepts, changes or rejects the ADR.

## Second pull request: the output

After the ADR is accepted, add the format as a new CLI output option. Map each check to the criterion IDs it gives evidence for. Where the match is weak, leave it out and list it.

## Acceptance criteria

- The output validates against the schema in a test, for a normal page and for a blocked page.
- Every mapped criterion ID exists in the vendored spec, and a test proves it.
- The current JSON output is unchanged.
- With no human judgments, the output has no conformance percentage.

## Out of scope

Storage, accounts, PDF, signing, badges, and adapters for other tools.
