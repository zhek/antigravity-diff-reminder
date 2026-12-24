## Release

- Version: `X.Y.Z`
- Branch: `chore/release-<version>`
- Release date: `YYYY-MM-DD`

A feature raises the minor version; a fix raises the patch version.

## Checklist

- [ ] `## Unreleased` is renamed to `## [X.Y.Z] — YYYY-MM-DD` with today's date.
- [ ] `[X.Y.Z]: https://github.com/zhek/antigravity-diff-reminder/releases/tag/vX.Y.Z` is appended to `CHANGELOG.md`.
- [ ] Version fields in `package.json` and the plugin manifest (`plugin.json` or `.antigravity-plugin/plugin.json`) are `X.Y.Z`.
- [ ] Everything that was under `## Unreleased` is carried into the release; nothing is left behind to ship silently with the next release.
- [ ] The version bump matches the accumulated entries: a feature raises the minor, a fix raises the patch.
- [ ] The PR carries only the release changes.
- [ ] `bun test` passes.
- [ ] `bunx tsc --noEmit` passes.
- [ ] The packed tarball is verified: `npm pack`, extract it into a temporary directory, run `agy plugin validate --strict <extracted-dir>`, install it with `agy plugin install <extracted-dir>`, start Antigravity (or `agy`), and confirm the plugin loads and its entrypoint works; `bun test` only loads repo sources and does not catch files missing from the package.
- [ ] `main` is green: all tests pass.
