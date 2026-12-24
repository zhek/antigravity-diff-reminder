## Summary

<!-- Why this maintenance work matters. State it if any user-visible behaviour changes. -->

## Checklist

- [ ] This does not add new functionality; a feature uses the feature template.
- [ ] `bun test` passes.
- [ ] `bunx tsc --noEmit` passes.
- [ ] A code change comes with automated tests; a refactor keeps the existing tests green and does not change behaviour.
- [ ] `CHANGELOG.md` and version fields in `package.json` and the plugin manifest (`plugin.json` or `.antigravity-plugin/plugin.json`) are untouched: `chore`, `docs`, `refactor` and test work have nothing for the user to notice.
- [ ] Documentation changes update `README.md` in English; there is no `README.ru.md` and no `docs/` tree.
- [ ] Changes to the project rules in `AGENTS.md` are a separate `docs:` commit.
- [ ] If entrypoints or the published package changed, the packed tarball is verified: `npm pack`, extract it into a temporary directory, run `agy plugin validate --strict <extracted-dir>`, install it with `agy plugin install <extracted-dir>`, start Antigravity (or `agy`), and confirm the plugin loads; `bun test` only loads repo sources and does not catch files missing from the package.
