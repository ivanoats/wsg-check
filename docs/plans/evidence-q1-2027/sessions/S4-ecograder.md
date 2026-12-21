# S4: Correct the Ecograder comparison

Repository: wsg-check. Starts when: now. Branch: `codex/S4-ecograder`. Documentation only.

## Problem

`COMPETITIVE_ANALYSIS.md` dates from February 2026 and marks EcoGrader as having no WSG mapping. Ecograder's site says otherwise. Read on 2026-12-21:

- <https://ecograder.com/> offers an open beta and a link back to the legacy version. It says "Ecograder integrates report metrics with the World Wide Web Consortium's Web Sustainability Guidelines." It names no WSG version.
- <https://ecograder.com/how-it-works> says it tracks changes "each time you schedule a crawl."
- Neither page mentions an API, a CLI or CI integration for Ecograder itself, or a conformance percentage. That does not prove they are missing.

## Do

1. Read both pages again. Use `source_checker` for this and for the wsg-check column.
2. Fix the EcoGrader rows and section 3.1. For each capability, use one of: documented (with link), not mentioned in public pages, or tested.
3. Describe wsg-check only as it is on `main`. Its report covers one page, reads HTML without running scripts, and estimates CO2 from HTML bytes alone. Say so.
4. Add a "last checked" date to the EcoGrader section, and a note that the other tools have not been checked since February.
5. Add a short neutral section on when to use each tool and when to use both.

## Acceptance criteria

- Every statement about Ecograder has a link and a date.
- Limits of wsg-check appear next to its strengths.
- No statement that no other tool does something.
- `npm run format:check` passes.

## Out of scope

Creating an Ecograder account, running signed-in reports, and a public article. List what a signed-in test would settle, so the maintainer can decide whether to do it.
