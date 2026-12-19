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
| `unlocked.yml` | the same step, not onboarded (control) | Runs |
| `denied.yml` | `quarto-dev/quarto-actions/setup@<sha>`, not allowed (control) | Startup failure |
| `allowlist-check.yml` | allowlist-check v1.0.6, default settings | ? |

## Results

Run on 2026-12-19 at commit 666349e.

| Workflow | Result |
| --- | --- |
| `locked.yml` | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533753). The log says "Using locked action versions from the workflow's lockfile" |
| `unlocked.yml` | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533859) |
| `denied.yml` | [Startup failure](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433535209): "is not allowed ... or match one of the patterns: apache/infrastructure-actions/allowlist-check@\*, r-lib/actions/\*@\*" |
| `allowlist-check.yml` | [Fails](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533992) on the lockfile entry |

allowlist-check output:

```
✅ r-lib/actions/setup-r@f9a764fea8d5c63df6ef9a5c7795bf7deb5d7e05 — matches allowlist  (.github/workflows/locked.yml, .github/workflows/unlocked.yml)
❌ r-lib/actions@f9a764fea8d5c63df6ef9a5c7795bf7deb5d7e05 — NOT ON ALLOWLIST  (.github/workflows/actions.lock)
```

The runner accepts the locked sub-path action under `r-lib/actions/*@*`.
allowlist-check rejects the same commit, because it checks the lockfile's
per-repository key `r-lib/actions@<sha>` against the sub-path pattern.
