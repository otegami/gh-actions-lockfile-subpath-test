# gh-actions-lockfile-subpath-test

A workflow lockfile records each dependency by repository (`r-lib/actions@<sha>`),
while the [ASF allowlist](https://github.com/apache/infrastructure-actions/blob/main/approved_patterns.yml)
allows some actions by sub-path (`r-lib/actions/*@*`). This repository checks
whether a sub-path action that is locked in the lockfile still runs under
GitHub's allowed-actions policy, and still passes the ASF
[allowlist-check](https://github.com/apache/infrastructure-actions/tree/main/allowlist-check).

## Setup

The repository's Actions policy (Settings > Actions > General) allows actions
created by GitHub, plus `r-lib/actions/*@*` and
`apache/infrastructure-actions/allowlist-check@*`.

`actions.lock` was generated with
`gh actions-lock --no-narrow .github/workflows/locked.yml` (gh-actions-lock v0.5.1),
so only `locked.yml` is onboarded to it.

## Workflows

| Workflow | What it does | Expected |
| --- | --- | --- |
| `locked.yml` | Uses `r-lib/actions/setup-r@<sha>`; onboarded to the lockfile | ? |
| `unlocked.yml` | Same as `locked.yml`, but not onboarded (control) | Runs |
| `denied.yml` | Uses `quarto-dev/quarto-actions/setup@<sha>`, which the policy does not allow (control) | Fails to start |
| `allowlist-check.yml` | Runs allowlist-check v1.0.6 with default inputs | ? |

## Results

Run on 2026-12-19 at commit 666349e.

| Workflow | Result |
| --- | --- |
| `locked.yml` | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533753). The log shows "Using locked action versions from the workflow's lockfile" |
| `unlocked.yml` | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533859) |
| `denied.yml` | [Fails to start](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433535209): "The action quarto-dev/quarto-actions/setup@8a96df1… is not allowed in otegami/gh-actions-lockfile-subpath-test because all actions must be from a repository owned by otegami, created by GitHub, or match one of the patterns: apache/infrastructure-actions/allowlist-check@\*, r-lib/actions/\*@\*." |
| `allowlist-check.yml` | [Fails](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533992) on the lockfile entry only |

allowlist-check output (excerpt):

```
✅ r-lib/actions/setup-r@f9a764fea8d5c63df6ef9a5c7795bf7deb5d7e05 — matches allowlist  (.github/workflows/locked.yml, .github/workflows/unlocked.yml)
❌ r-lib/actions@f9a764fea8d5c63df6ef9a5c7795bf7deb5d7e05 — NOT ON ALLOWLIST  (.github/workflows/actions.lock)
```

GitHub runs the locked sub-path action under the `r-lib/actions/*@*` pattern.
allowlist-check rejects the same commit: it compares the lockfile's
per-repository key (`r-lib/actions@<sha>`) with the sub-path pattern, and the
two never match.
