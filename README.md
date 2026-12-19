# gh-actions-lockfile-subpath-test

The ASF [allowlist-check](https://github.com/apache/infrastructure-actions/tree/main/allowlist-check)
rejects a sub-path action locked in `actions.lock`, even though GitHub runs it.

## Setup

Allowed actions (Settings > Actions > General):

- Actions created by GitHub
- `r-lib/actions/*@*`
- `apache/infrastructure-actions/allowlist-check@*`

`actions.lock` covers only `locked.yml`
(`gh actions-lock --no-narrow .github/workflows/locked.yml`, gh-actions-lock v0.5.1).

## Results

| Workflow | Expected | Actual |
| --- | --- | --- |
| `locked.yml` (`r-lib/actions/setup-r`, in the lockfile) | Runs | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533753) |
| `unlocked.yml` (same, not in the lockfile) | Runs | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533859) |
| `denied.yml` (`quarto-dev/quarto-actions/setup`, not allowed) | Fails to start | [Fails to start](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433535209) |
| `allowlist-check.yml` | Passes | [**Fails**](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50433533992) |

allowlist-check output, shortened:

```
✅ r-lib/actions/setup-r@f9a764f — matches allowlist  (locked.yml, unlocked.yml)
❌ r-lib/actions@f9a764f — NOT ON ALLOWLIST  (actions.lock)
```

The lockfile records the action per repository (`r-lib/actions@<sha>`), which
never matches the sub-path pattern `r-lib/actions/*@*`.
