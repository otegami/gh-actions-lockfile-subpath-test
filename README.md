# gh-actions-lockfile-subpath-test

The ASF [allowlist-check](https://github.com/apache/infrastructure-actions/tree/main/allowlist-check)
rejects a sub-path action locked in `actions.lock`, even though GitHub runs it.
GitHub still checks the exact sub-path of a locked action.

## Setup

Allowed actions (Settings > Actions > General):

- Actions created by GitHub
- `r-lib/actions/setup-r@*`
- `apache/infrastructure-actions/allowlist-check@*`

allowlist-check checks against the ASF
[`approved_patterns.yml`](https://github.com/apache/infrastructure-actions/blob/main/approved_patterns.yml)
instead, which allows `r-lib/actions/*@*`.

## Results

| Workflow | Expected | Actual |
| --- | --- | --- |
| `in-lockfile.yml` (`r-lib/actions/setup-r`) | Runs | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50442353279) |
| `not-in-lockfile.yml` (same step as `in-lockfile.yml`) | Runs | [Runs](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50442353317) |
| `in-lockfile-denied.yml` (`r-lib/actions/setup-pandoc`, not allowed) | Fails to start | [Fails to start](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50442355261) |
| `denied.yml` (`quarto-dev/quarto-actions/setup`, not allowed) | Fails to start | [Fails to start](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50442354415) |
| `allowlist-check.yml` | Passes | [**Fails**](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50442353378) |
| `allowlist-check-fixed.yaml` (with [the fix](https://github.com/otegami/infrastructure-actions/commit/808d187314dc2f1d71bf6671020c83026b7010a1)) | Passes | [Passes](https://github.com/otegami/gh-actions-lockfile-subpath-test/actions/runs/50444247085) |

## Why allowlist-check fails

`in-lockfile.yml` runs `r-lib/actions/setup-r@<sha>`. `actions.lock` records only
which commit of the repository to download, as `r-lib/actions@<sha>`.
GitHub and allowlist-check check different things:

| | Checks | Result |
| --- | --- | --- |
| GitHub | `r-lib/actions/setup-r@<sha>`, the action that runs | Allowed by `r-lib/actions/setup-r@*` |
| allowlist-check | `r-lib/actions@<sha>`, the lockfile entry | Not matched by `r-lib/actions/*@*` |

allowlist-check output, shortened:

```
✅ r-lib/actions/setup-r@f9a764f — matches allowlist  (in-lockfile.yml, not-in-lockfile.yml)
❌ r-lib/actions@f9a764f — NOT ON ALLOWLIST  (actions.lock)
```

## GitHub checks the sub-path

`in-lockfile.yml` and `in-lockfile-denied.yml` share the lockfile entry
`r-lib/actions@f9a764f…`. GitHub runs `setup-r` but blocks `setup-pandoc`
("The action r-lib/actions/setup-pandoc@f9a764f… is not allowed").
So GitHub checks the action that runs, not the lockfile entry.
