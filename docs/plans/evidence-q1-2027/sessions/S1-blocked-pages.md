# S1: Never score a page we could not read

Repository: wsg-check. Starts when: now. Branch: `codex/S1-blocked-pages`.

## Problem

When a site answers 403, 429 or 503, wsg-check audits the error page and reports a normal score. On 2026-12-21, v0.8.1 run against a local server that returned a short "Access denied" page gave score 53, grade D and exit code 0 for all three statuses.

The causes, at commit `9b69779`:

- `src/utils/http-client.ts` sets `validateStatus: () => true`, so an error status never becomes an error. `isRetryable` in the same file looks for an Axios error with a 5xx response, which that setting prevents.
- `src/checks/error-pages.ts` notices a status other than 200, but only as one check among many.

The hosting lookup has the same flaw. `checkGreenHosting` in `src/utils/carbon-estimator.ts` returns `false` when the lookup fails or is cancelled. `src/checks/sustainable-hosting.ts` then reports a failed check that says the domain is not listed.

## Do

1. When the final response is not 2xx, return a typed fetch error through the existing `Result`, with the status and a reason: rate limited (429), access refused (401, 403), server error (5xx), or other. Produce no report and no score.
2. Retry 5xx within the retry limits that already exist. Do not retry 401, 403 or 429 automatically. If the response has `Retry-After`, include it in the message.
3. Show the reason in the CLI (non-zero exit), the API and the MCP server. Choose API status codes that tell a caller the target site refused, and update the OpenAPI document.
4. Make the hosting lookup return three outcomes: listed, not listed, and lookup failed. A failed lookup gives an unscored result that says so. Decide what the CO2 estimate assumes in that case and state it in the output.
5. Leave robots.txt fetching and redirect handling as they are.

## Acceptance criteria

- Tests cover 401, 403, 404, 429, 500 and 503 through the pipeline, and show that no score comes out.
- Tests cover the CLI exit code, the API response and the MCP response for 403 and 429.
- A test shows that a failed hosting lookup is neither a pass nor a fail, and does not change the score.
- A 200 page gives the same score as before.
- `docs/architecture.md` and `docs/reference.md` describe the new outcomes. `docs/architecture.md` now says that a failed lookup can't be told from an unlisted domain, so correct that.

## Out of scope

Getting past blocks, changing the user agent, headless browsers, and Lighthouse. Lighthouse 13.9.1 made a [similar change](https://github.com/GoogleChrome/lighthouse/pull/17705), which is useful to read. wsg-check does not run Lighthouse on the pages it checks.
