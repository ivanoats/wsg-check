# S6: Publish the method and a sample report

Repository: wsg-check. Starts when: S5's output is merged. Branch: `codex/S6-method`.

## Do

1. Write `docs/methodology.md`, version 1, tied to the WSG release that `main` targets. Cover what is fetched, how scores are weighted, what the CO2 estimate includes, how blocked pages and failed lookups are treated, which criteria have automated evidence, and which need a person.
2. Label each input to the carbon estimate as observed, an industry average, or an assumption, with its source.
3. Make one sample evidence report for <https://verdant-design.org>, which the maintainer owns. Include the raw output, the date, the tool version, and a one-page summary in Markdown that a non-developer can read.
4. In the summary, list what a person still has to assess. Do not fill in those judgments.

## Acceptance criteria

- Each number in the method matches the code, with a file path. `diff_reviewer` checks each one.
- Someone can reproduce the sample with the command shown.
- The summary says that it is not a conformance claim or a W3C endorsement.
- The summary has at most 500 words.

## Out of scope

Reports on sites the maintainer does not own, branding, PDF, and prices.
