# gh-actions-lockfile-subpath-test

The ASF [allowlist-check](https://github.com/apache/infrastructure-actions/tree/main/allowlist-check)
rejects a sub-path action locked in `actions.lock`, even though GitHub runs it.

## Setup

Allowed actions (Settings > Actions > General):

- Actions created by GitHub
- `r-lib/actions/*@*`
- `apache/infrastructure-actions/allowlist-check@*`

allowlist-check does not read these settings. It checks against the ASF
[`approved_patterns.yml`](https://github.com/apache/infrastructure-actions/blob/main/approved_patterns.yml),
which also allows `r-lib/actions/*@*`.

`actions.lock` covers only `in-lockfile.yml`
(`gh actions-lock --no-narrow .github/workflows/in-lockfile.yml`, gh-actions-lock v0.5.1).

## Results

| Workflow | Expected | Actual |
| --- | --- | --- |
| `in-lockfile.yml` (`r-lib/actions/setup-r`) | Runs | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50436104452) |
| `not-in-lockfile.yml` (same step as `in-lockfile.yml`) | Runs | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50436104460) |
| `denied.yml` (`quarto-dev/quarto-actions/setup`, not allowed) | Fails to start | [Fails to start](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50436105605) |
| `allowlist-check.yml` | Passes | [**Fails**](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50436104367) |

allowlist-check output, shortened:

```
✅ r-lib/actions/setup-r@f9a764f — matches allowlist  (in-lockfile.yml, not-in-lockfile.yml)
❌ r-lib/actions@f9a764f — NOT ON ALLOWLIST  (actions.lock)
```

The lockfile records the action per repository (`r-lib/actions@<sha>`), which
never matches the sub-path pattern `r-lib/actions/*@*`.
