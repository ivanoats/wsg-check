# S3: Move to the December 2026 WSG

Repository: wsg-check. Starts when: S1 is merged. Branch: `codex/S3-december-wsg`.

## Starting facts (read 2026-12-21)

- W3C published WSG as a Group Note on 14 December 2026: <https://www.w3.org/TR/2026/NOTE-web-sustainability-guidelines-20261214/>. wsg-check targets the 24 September draft.
- The likely source commit in `w3c/sustainableweb-wsg` is `8b85deb6816803d0f0c64615967844231383ca61` (14 December). Confirm it against the dated page.
- That commit has no release tag. The weekly spec watch looks only for tags, so it can't report this release.
- Compared with the vendored September file:
  - There are still 71 guidelines, in the same positions (17, 16, 12, 26). There are 197 success criteria, up from 196.
  - Five guidelines have new slugs and titles, with the same criterion slugs:

| Position | September slug                                      | December slug                                                                   |
| -------- | --------------------------------------------------- | ------------------------------------------------------------------------------- |
| 3.5      | `treat-third-parties-the-same-as-first-parties`     | `address-unsustainable-practices-in-your-supply-chain-as-if-they-were-your-own` |
| 4.12     | `store-data-according-to-the-needs-of-your-users`   | `store-data-according-to-the-needs-of-users`                                    |
| 5.1      | `have-an-ethical-and-sustainable-product-strategy`  | `implement-practices-around-ethics-sustainability-and-responsible-data-use`     |
| 5.8      | `support-mandatory-disclosures-and-reporting`       | `ensure-transparent-sustainability-reporting`                                   |
| 5.14     | `provide-a-supplier-standards-of-practice-document` | `work-with-suppliers-to-improve-sustainability`                                 |

- Criterion slugs also changed under three guidelines. `caching-resources` became `client-side-caching` and `server-side-caching`. The three document criteria (`printing-documents`, `optimize-documents`, `optimize-delivery`) became `printed-documents`, `optimized-documents` and `optimized-delivery`. `incentivisation` became `incentivization`.
- Thirteen criteria that kept their slug have new description text.
- One JSON slug does not match its page anchor. The JSON has `setup-necessary-error-pages-and-redirection-links` and the page has `set-up-necessary-error-pages-and-redirection-links`. A link built from the JSON slug would not resolve.

## Do

1. Confirm the facts above with `source_checker`. Correct this brief in the same pull request if any are wrong.
2. Follow `SPEC_VERSIONING.md` section 5.1 for a dated snapshot whose commit has no tag. Add a December section there with the comparison.
3. Remap the affected checks and overlay entries. `checkThirdParty` uses the renamed 3.5 guideline.
4. Keep old slugs working as aliases with a deprecation notice, as numeric IDs do now.
5. Make spec links resolve for the mismatched slug. Fix it in one place, with a comment that says why.
6. Extend the weekly spec watch so that it also notices a new dated publication or a changed `guidelines.json` without a tag. Keep one issue per change.

## Acceptance criteria

- `--guidelines treat-third-parties-the-same-as-first-parties` still selects the check, and prints the notice.
- Every guideline and criterion link in the vendored file resolves to an anchor on the dated page. Prove it with a one-off script and put its output in the pull request.
- Reports, `--version` and `/api/health` name the December release.
- Scores for the existing fixtures do not change. If one does, explain why.
- The commit type follows section 5.4. IDs change, so that is `feat!`.

## Out of scope

The conformance section of WSG. S5 covers it.
