## Summary

<!-- What the user can do after this change that they could not do before. -->

## Scope

- Branch: `feat/<slug>`
- Issue: #<issue>

## Checklist

### Behaviour and tests

- [ ] New behaviour is covered by automated tests in the same PR.
- [ ] Tests assert observable behaviour (hook JSON input/output, command output, user-visible text, defaults), not internal implementation details.
- [ ] `README.md` states every user-visible option, label, default value and requirement verbatim.

### Verification

- [ ] `node --test` passes.
- [ ] `bun test` passes.
- [ ] `agy plugin validate .` passes (expected multi-tool warnings for `AGENTS.md` and `hooks/hooks.json` are allowed).
- [ ] If entrypoints or the published package changed, the packed tarball is verified: `npm pack`, extract it into a temporary directory, run `agy plugin validate <extracted-dir>`, install it with `agy plugin install <extracted-dir>`, start Antigravity (or `agy`), and confirm the plugin loads and the new behaviour works; `bun test` only loads repo sources and does not catch files missing from the package.

### Documentation and changelog

- [ ] `README.md` is updated in English; there is no `README.ru.md` and no `docs/` tree.
- [ ] The user-visible change is under `## Unreleased` in `CHANGELOG.md`, under `### Added`, `### Changed`, `### Fixed` or `### Removed`.
- [ ] Version fields in `package.json` and the plugin manifest (`plugin.json` or `.antigravity-plugin/plugin.json`) are unchanged; only a release PR moves them.

### Commits

- [ ] Feature commits include their tests in the same commit.
- [ ] A change to the project rules in `AGENTS.md` is a separate `docs:` commit.
