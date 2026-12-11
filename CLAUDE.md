# CLAUDE.md

## Commit types for monad upgrades

Releases are cut by release-please (`release-please-config.json`) from
Conventional Commit types on `main`. A `chore` commit does **not** trigger a
release.

Any change to the monad or monad-services version (`MONAD_VERSION`,
`MONAD_SERVICES_VERSION`), whatever its size, is a minor release of
monad-solonet. Use `feat(deps):`, never `chore(deps):`:

    feat(deps): bump monad to 0.17.1

- While the version is below 1.0.0, `feat` bumps the minor version (0.11.0 → 0.12.0).
- Do not add `!` or a `BREAKING CHANGE:` footer. Without `bump-minor-pre-major`
  set in the config, either would jump the release to 1.0.0. Put breaking
  notes (such as "existing networks need a reset") in the commit body as plain
  text.
- For a squash merge, the PR title becomes the commit message, so the PR title
  must use `feat(deps):` too.
