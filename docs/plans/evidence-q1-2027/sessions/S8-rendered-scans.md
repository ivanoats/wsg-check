# S8: Study rendered scans

Repository: wsg-check. Starts when: S5 is merged and the maintainer asks for it. Branch: `codex/S8-rendered-scans`.

## Question

What does it cost, and what does it add, to load a page in a real browser and count all transferred bytes? Today the CO2 estimate uses HTML bytes only.

## Do

1. Outside the published package, compare three ways to load the same pages: the current HTML fetch, Playwright with Chromium, and Lighthouse 13.9.1. Pin exact versions of Playwright, Lighthouse and Chrome. To see whether the reduced trace processing in Lighthouse 13.9.0 matters here, also run 13.8.0 and 13.9.0 with the same Chrome build, and compare those two with each other. If you use a newer release than 13.9.1, name it in the results.
2. Use five pages saved locally and served from a local server, so that the network does not add noise. Run each at least ten times, in mixed order.
3. Record wall time, CPU time, peak memory, bytes counted, and how much results vary. Publish medians and spread with the hardware and versions. Do not turn them into energy or carbon savings.
4. Write an ADR, status Proposed: which approach, where it runs, how it stays optional for people who install the CLI, and how the evidence format records it.

## Acceptance criteria

- One command repeats the benchmark, and the raw results are in the pull request.
- The published npm package has no new dependency.
- The ADR says what result would have changed the recommendation.

## Out of scope

Shipping rendered scans, hosted workers, scheduling and multi-page crawls.
