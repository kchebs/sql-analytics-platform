# Merge rules

A pull request into `main` is merged automatically only when every job in the
`example_SQL smoke` workflow passes on the PR's latest commit. That workflow covers:

- **lint**: ruff (syntax errors, undefined names, invalid comparisons)
- **smoke**: starts Postgres, runs the SQL smoke tests for every domain, then the NL2SQL eval end to end

How it works: `.github/workflows/automerge.yml` runs after `example_SQL smoke` completes.
If it succeeded on a pull request, it squash-merges that PR, pinned to the exact
commit that was tested. It skips draft PRs (mark the PR ready for review to opt
in), PRs into other branches, PRs from forks, and PRs labelled `no-automerge`.
The merge step runs from the default branch, so a PR cannot change its own rule.

A PR that changes files under `.github/workflows/` cannot be merged by the
workflow's own token (GitHub blocks it); merge those by hand once the checks pass.
