# Plan: sustainability evidence, Q1 2027

Goal: a wsg-check report that a reader can trust and trace. It never scores a page it could not read, names the WSG release it used, and separates what was measured from what a person must judge.

## Order

| Brief                                                                                                           | Repository           | Starts when                   | Delivers          |
| --------------------------------------------------------------------------------------------------------------- | -------------------- | ----------------------------- | ----------------- |
| [S1 Blocked pages](sessions/S1-blocked-pages.md)                                                                | wsg-check            | now                           | pull request      |
| [S2 WSG-Check page](https://github.com/ivanoats/sustainablewebsites2/blob/main/docs/plans/S2-wsg-check-page.md) | sustainablewebsites2 | now                           | pull request      |
| [S3 December WSG](sessions/S3-december-wsg.md)                                                                  | wsg-check            | S1 merged                     | pull request      |
| [S4 Ecograder comparison](sessions/S4-ecograder.md)                                                             | wsg-check            | now                           | pull request      |
| [S5 Evidence format](sessions/S5-evidence-format.md)                                                            | wsg-check            | S3 merged                     | ADR, then code    |
| [S6 Method and sample report](sessions/S6-method.md)                                                            | wsg-check            | S5 merged                     | pull request      |
| [S7 EIA survey comment](sessions/S7-eia-comment.md)                                                             | none                 | now; finish by 2027-01-15     | report, no commit |
| [S8 Rendered scans study](sessions/S8-rendered-scans.md)                                                        | wsg-check            | S5 merged and maintainer asks | ADR and benchmark |

S1 and S3 both change check results and their tests, so they run one after the other. S4 changes only documentation and can run beside either.

At most two pull requests from this plan may wait for the maintainer's review at once. If two are waiting, start nothing new that ends in a pull request.

## Coordinator

The coordinator decides what runs next. It does not write product code, merge, or approve.

1. Read this plan and every brief.
2. Work out the state from GitHub, not from memory. List open and merged pull requests whose branch starts with `codex/S` in both repositories. A brief is done when every pull request it asks for is merged. S5 asks for two, so the merged ADR alone does not finish it or unblock S6 and S8. S7 is done when the maintainer says so. If you can't reach a repository, say so.
3. For each open pull request, spawn one `diff_reviewer` with the brief and the branch. Run these in parallel, since they only read. Report confirmed problems to the maintainer.
4. Check the outside facts that a ready brief depends on with one `source_checker`, if the brief's facts are more than two weeks old. If a fact has changed, propose an edit to the brief before anyone starts it.
5. Reply with: done, waiting for review, ready to start, blocked and by what. For each ready brief, give its launch prompt.

Launch prompt for a brief in this repository:

> Do the brief in docs/plans/evidence-q1-2027/sessions/FILE. Follow AGENTS.md. Do only this brief, and end with the handoff it describes.

## Every work session

1. Read `AGENTS.md`, the brief, and the files the brief names. Confirm that the "starts when" condition is true. If it is not, stop and say so.
2. Branch from the latest `main` as `codex/<brief-id>-<slug>`.
3. Reproduce the problem or confirm the starting facts first. If the code no longer matches the brief, stop and report the difference.
4. One agent writes. Use `source_checker` or the built-in `explorer` for reading that would crowd your context. Do not have two agents edit the same checkout.
5. Run the commands in `AGENTS.md`.
6. Spawn one `diff_reviewer` with the brief and the branch. Fix confirmed problems. Do one review round, and a second only if the first found a bug.
7. Open a draft pull request that ends with the handoff below, then stop.

Stop and ask the maintainer when a step needs a new runtime dependency, a public claim you can't source, an account or a payment, or a change outside the brief.

### Handoff

```markdown
## Handoff

- Brief: S?
- Acceptance criteria: each one, with the test or command that proves it
- Not done, and why
- Decisions the maintainer should check
- Facts later briefs should know
```

## Not in this plan

These came up in the 21 December 2026 briefing and were set aside. Do not start them.

- Replacing Verdant's dependencies with Safari 27.3 features. The published Verdant package has no runtime dependencies to replace.
- Container Timing instrumentation. It is specification work, without confirmed support across browsers.
- A workload flexibility decision template. Write it when a real engagement needs one.
- Linked Web Storage and the proposed data center electricity tax. Neither changes this product now.
