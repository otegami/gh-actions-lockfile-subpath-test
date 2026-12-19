# gh-actions-lockfile-subpath-test

A workflow lockfile records a dependency per repository (`r-lib/actions@<sha>`),
while allowlists name sub-paths (`r-lib/actions/*@*` in the
[ASF allowlist](https://github.com/apache/infrastructure-actions/blob/main/approved_patterns.yml)).
This repository checks whether a locked sub-path action still passes:

1. the runner's allowed-actions policy, and
2. the ASF [allowlist-check](https://github.com/apache/infrastructure-actions/tree/main/allowlist-check) action.

## Setup

Allowed actions (Settings > Actions > General): actions created by GitHub, plus
`r-lib/actions/*@*` and `apache/infrastructure-actions/allowlist-check@*`.

`actions.lock` comes from `gh actions-lock --no-narrow .github/workflows/locked.yml`
(gh-actions-lock v0.5.1). Only `locked.yml` is onboarded.

## Workflows

| Workflow | Uses | Expected |
| --- | --- | --- |
| `locked.yml` | `r-lib/actions/setup-r@<sha>`, onboarded to the lockfile | ? |
| `unlocked.yml` | the same step, not onboarded (control) | runs |
| `denied.yml` | `quarto-dev/quarto-actions/setup@<sha>`, not allowed (control) | startup failure |
| `allowlist-check.yml` | allowlist-check v1.0.6, default settings | ? |

## Results

Not run yet.
