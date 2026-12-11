# ENT: hardening for repos with rules — scoping notes (2026-12-10)

Scoping record for the ENT-n backlog rows. Not an implementation plan: each row still goes through the normal sprint process. Reviewed against `8960612` (v2.1.0).

**Guiding rule for every item:** detect the repo's rules before acting, then skip or downgrade the action when a rule would make it harmful, and show the skip with its reason.

**Out of scope:** managed browser policy, an org-level policy file, acting on PRs the user did not author, GitLab/Bitbucket adapters, any server component.

## What the code does today (checked 2026-12-10)

| Item | Finding | Where |
|---|---|---|
| ENT-2 | Every 403 throws a bare `HTTP_403`; only 429 becomes `RATE_LIMITED`. 403 and 404 from update-branch both map to "App not installed". | `src/github/http.ts:93`, `src/background/state-machine.ts:57` |
| ENT-4 | `update_method: 'rebase'` is hard-coded; no alternative. | `src/github/endpoints.ts:68` |
| ENT-5 | Nothing in `src/` reads `x-ratelimit-*`, `retry-after` or `x-github-sso`. | grep over `src/` |
| ENT-6 | `useETag` appears once in `endpoints.ts`, on the search call; `getPR` is uncached. README line 24 says ETags are used everywhere. Files under `src/github/endpoints/` not checked. | `src/github/endpoints.ts:38,51` |
| ENT-1 | No dismissal handling and no branch-protection or rulesets read. Review decision is already fetched. | `src/github/endpoints/pr-review-decision.ts`, `src/core/stale-approval.ts` |
| ENT-3 | Deletion gates on forks and opt-outs only; no check for open PRs based on the branch. | `src/background/automations/delete-merged-branch.ts` |
| ENT-9 | Both manifests list `https://*/*` as optional. Whether the request site narrows to the configured host is not checked. | `manifest*.json`, `src/popup/views/SettingsView.tsx:36` |
| ENT-13 | `onStartup` runs `bootInstall`; whether that triggers a poll is not checked. | `src/background/service-worker.ts:31` |

## Answers from GitHub's docs (read 2026-12-10)

Docs state documented behavior only. Anything marked "not stated" still needs a captured response from the test org (ENT-0) before code is written against it.

### Q4. Telling 403 causes apart (ENT-2, ENT-5)

Source: <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>, <https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api>, <https://docs.github.com/en/enterprise-cloud@latest/rest/authentication/authenticating-to-the-rest-api>

- **Primary rate limit:** `403` or `429`, with `x-ratelimit-remaining: 0`. Do not retry until `x-ratelimit-reset` (UTC epoch seconds).
- **Secondary rate limit:** `403` or `429`, with an error message saying a secondary rate limit was exceeded. Wait `retry-after` seconds if the header is present; else until `x-ratelimit-reset` if remaining is `0`; else at least one minute, then exponential backoff with a retry cap.
- **SAML SSO not authorized (classic PAT, single org):** `403` or `404`. On the `403`, the `X-GitHub-SSO` header carries a URL to authorize the token; the URL expires after one hour.
- **SAML SSO, multi-org request:** results from unauthorized orgs are omitted and the header reads `X-GitHub-SSO: partial-results; organizations=<id>,<id>`. This applies to the authored-PR search: it can silently return fewer PRs.
- **Rate-limit headers:** `x-ratelimit-limit`, `-remaining`, `-used`, `-reset`, `-resource` are sent with each response and are the authoritative source (preferred over `GET /rate_limit`).
- **Not stated:** the exact body text of the secondary-limit message, and the exact `X-GitHub-SSO` value format on the single-org 403. Capture both.

Consequence for ENT-2: a 403 is a rate limit when `x-ratelimit-remaining` is `0` or `retry-after` is present or the body names a secondary limit; it is SSO when `X-GitHub-SSO` is present; otherwise it is a plain forbidden. The SSO 404 case cannot be told apart from a real 404 by status alone.

### Q1. Reading a repo's rules without admin rights (ENT-1, ENT-4)

Source: <https://docs.github.com/en/rest/repos/rules>, <https://docs.github.com/en/rest/branches/branch-protection>

- **Classic branch protection** (`GET /repos/{owner}/{repo}/branches/{branch}/protection`) requires "Administration" repository permission (read). Not usable for an ordinary contributor.
- **Rulesets** (`GET /repos/{owner}/{repo}/rules/branches/{branch}`) returns all active rules that apply to the branch, from repository and organization level; rulesets in "evaluate" or "disabled" status are not returned. Rule types include `pull_request` and `required_signatures`.
- The ruleset read endpoints on that page need only "Metadata" (read) or "Rulesets" (read), and work unauthenticated for public repos. The permission block for the per-branch endpoint itself was not retrieved; confirm it matches.
- **Not stated:** whether the per-branch rules endpoint reflects classic branch protection. Assume it does not until captured.
- GraphQL (`BranchProtectionRule`, `Ref.refUpdateRule`) was not checked.

Consequence: rule detection can cover ruleset-based repos with no new App permission. Repos on classic branch protection need a fallback (infer from PR state, or let the user mark the repo).

### Q3. Deleting a branch that other PRs are based on (ENT-3)

Source: <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/deleting-and-restoring-branches-in-a-pull-request>, <https://docs.github.com/en/rest/git/refs>

- GitHub's own UI refuses: a PR's branch can be deleted only if "there are no other open pull requests referencing the branch", and the Delete branch button is hidden otherwise.
- The REST "Delete a reference" endpoint documents `204`, `409` and `422` and says nothing about effects on pull requests.
- **Not stated:** whether an API deletion closes or retargets dependent PRs.

Consequence: the proposed guard (skip deletion when an open PR uses the ref as base) matches GitHub's own UI rule, so it is safe to build whatever the API does. The close-vs-retarget question only decides how urgent it is. A stacked pair in any personal repo is enough to test it; no org needed.

### Still open

- Q2: does an API rebase drop commit signatures? (decides ENT-4)
- Q5: current install counts on both stores.

## Rows that reverse an earlier decision

- **ENT-5** is the deferred OPS-5 (SPIKE-1: promote only on a real throttling report).
- **ENT-8** brings back the dry-run surface removed in #277. The `decide*` predicates and the 36-test characterization wall it would build on are still on main.
- **ENT-11** reopens a roadmap out-of-scope item (first-run summary).

## Suggested order

1. ENT-0 (test environment) and the open questions.
2. ENT-2, then ENT-5 (both in `src/github/http.ts`).
3. ENT-1, ENT-3, ENT-4 behind one rule-detection helper.
4. ENT-8, so skip reasons are visible before users enable anything.
5. ENT-6, ENT-7.
6. ENT-9 to ENT-13, then listing copy stating that the extension respects branch protection rules.
