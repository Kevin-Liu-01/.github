# .github

Shared CI for Kevin-Liu-01 repos. Every repo defines one gate, `check` (lint,
typecheck, test, build), and CI runs only that.

- `.github/workflows/node.yml`: installs with pnpm, bun or npm and runs `check`.
- `.github/workflows/python.yml`: runs a given command under uv.
- `workflow-templates/check.yml`: the caller a repo copies.

Third-party actions are pinned to commit SHAs here and kept current by
Dependabot. Callers use `@main`, so they never drift.

This repo must stay public: a public repo cannot call a reusable workflow from
a private one. Private repos have a $0 Actions budget, so their gate is the
`check:fast` pre-push hook from Kevin-Wiki's `scripts/install-git-hooks.sh`.
