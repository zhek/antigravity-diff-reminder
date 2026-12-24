# AGENTS.md

`antigravity-diff-reminder` — a Google Antigravity plugin (Node.js ESM, `node:test`, npm for distribution).

The repository ships a root `plugin.json` manifest and root `hooks.json` in the Agent Plugins 1.1.0 format loaded directly by `agy`, plus `.claude-plugin/plugin.json` and `hooks/hooks.json` kept for the TZ/Claude-compatible layout. The dependency-free runtime is `scripts/watcher.mjs`. Tests use `node:test` and pass under both `node --test` and `bun test`.

Identity is fixed: package, repository, and plugin name `antigravity-diff-reminder`. Do not rename it to variants such as `antigravity-ide-diff-reminder`. Antigravity plugin names are lowercase kebab-case (`^[a-z0-9]+(-[a-z0-9]+)*$`), and the plugin directory name is expected to match the manifest `name`.

## Non-negotiable rules

- **All code must be covered by automated tests.** New functionality and bug fixes always get one — a bug-fix test must reproduce the original defect (fails before the fix, passes after). An implementation task without tests is not done.
- **Definition of done.** `node --test` and `bun test` pass, new behaviour has a test, and a user-visible change updates `README.md` and `CHANGELOG.md` in the same commit. Documentation is part of the task, not a follow-up. A change with nothing for the user to notice — `chore`, `docs`, `refactor`, test work — does not touch `CHANGELOG.md`.
- **Everything is English.** Code, identifiers, file names, `README.md`, `CHANGELOG.md`. There is no `README.ru.md` and no `docs/` tree; `README.md` is the only user-facing document.
- **README links are absolute.** `README.md` may be published on npm and rendered outside this tree, so every Markdown link and image in it MUST be a full `https://…` URL, including the license. A relative `LICENSE` link is broken there.
- **Changelog first, versions later.** An ordinary PR never touches the version. A user-visible change is added to `CHANGELOG.md` under `## Unreleased` at the top of the file, under the same subheadings a released entry uses: `### Added`, `### Changed`, `### Fixed`, `### Removed`. Such a PR creates no `## [X.Y.Z]` heading, adds no release link, and leaves every version field alone. The `## Unreleased` section is created by the first PR with something to put in it.
- **Only a PR from `chore/release-<version>` moves a version**, and it moves every trace of it in one commit: `## Unreleased` becomes `## [X.Y.Z] — date` with that day's date, `[X.Y.Z]: https://github.com/zhek/antigravity-diff-reminder/releases/tag/vX.Y.Z` is appended, and the version in `package.json` and the plugin manifest (`plugin.json`, or `.antigravity-plugin/plugin.json` for a multi-provider repository) becomes `X.Y.Z`. A feature raises the minor, a fix the patch. The commit is `chore: release <version>`. There is no `release` commit type in this project: squash-merge turns the PR title into the commit on `main`, so a type from the convention beats a prettier word. Anything a release PR leaves behind in `Unreleased` silently ships with the next release, which is the cost of a partial release PR.
- **Write `CHANGELOG.md` and `README.md` from the user's side.** What changed in behaviour, what became configurable, what stopped working. Implementation detail — function and module names, how hooks dispatch, internal protocol fields — does not belong in a document a user reads; put it in code comments or the PR description. The test: if a line cannot be checked without opening the source, it is not a description for the user.
- **README pins every user-visible value.** A change that introduces or alters an option, user-visible text (message, reminder, error text), a default value or a constant must state it verbatim in `README.md`: the exact option name, its default value (say so when there is none), the text itself rather than a summary, and the constant's exact value and unit. "A configurable message" or "an error message" is not enough — a reader must be able to check the value without opening the source.
- **No logging to stdout.** Antigravity command hooks read one JSON event on stdin and parse JSON from stdout; a stdio MCP server uses stdout as its protocol stream. Never write diagnostics there. Use stderr for temporary debugging during development and remove it before merge.

## Commands

These commands apply to this repository:

```bash
node --test                        # full suite
node --test test/watcher.test.mjs  # single file
bun test                           # Bun runner over the same node:test suite
```

The runtime is Node.js ESM with no third-party dependencies. Tests use `node:test`, not a Bun-only test API.

Local Antigravity testing:

```bash
agy plugin validate .           # validate plugin.json, hooks, MCP, components (strict fails on expected multi-tool warnings)
agy plugin install .            # copy this checkout into the local Antigravity profile
agy plugin list                 # inspect installed plugins
agy plugin uninstall antigravity-diff-reminder
```

`agy plugin install .` copies the plugin into `~/.gemini/config/plugins/<name>/` (read-only, replaced on reinstall), so edits in this checkout are not live: reinstall after changing code, manifest, options, or hooks, then start a new conversation or restart Antigravity. The local `agy` CLI loads the root `plugin.json` and root `hooks.json`; `agy plugin validate .` reports only warnings for the retained `hooks/hooks.json` and root `AGENTS.md`, while installation lists all four hooks (`PreToolUse`, `PostToolUse`, `Stop`, `UserPromptSubmit`). `/plugin` manages installed plugins in the Antigravity CLI; **Plugins > Installed** does the same in the App. Manual workspace plugins live in `.agents/plugins/`, global ones in `~/.gemini/config/plugins/`, and workspace `hooks.json` is in `.agents/hooks.json` (blocked in Restricted Mode until the workspace is trusted). `/hooks` shows active hooks.

Before a release, verify the packed tarball, not only the sources: `npm pack`, extract it into a temporary directory, run `agy plugin validate <extracted-dir>`, install that directory with `agy plugin install <extracted-dir>`, start Antigravity (or `agy`), and confirm the plugin loads and its entrypoint works. `bun test` loads sources from the repo and does not catch runtime files omitted from the npm package by `files` or `.npmignore`. A packed tarball may still report the expected warning for the retained `hooks/hooks.json`; `agy plugin validate` without `--strict` accepts it.

## Plugin structure that matters

- **Plugin format.** The active format loaded by local `agy` is Agent Plugins 1.1.0 at the plugin root: `plugin.json` with `"$schema": "https://agent-plugins.org/schemas/1.1.0/plugin.schema.json"` and root `hooks.json` with `"$schema": "https://agent-plugins.org/schemas/1.1.0/hooks.schema.json"`. Root hooks use `command`+`args` (no matcher) and invoke `node` with `${PLUGIN_ROOT}/scripts/watcher.mjs`, `--event <Event>`, and `--format agent-plugins`; that mode uses snake_case events (including `UserPromptSubmit`), returns `additional_context` or `{decision: "deny", reason}` on stdout, and treats empty stdout as no opinion. `Stop` fires after every turn there, so Agent Plugins mode keeps session state instead of deleting it on `Stop`. `.claude-plugin/plugin.json` and `hooks/hooks.json` (Claude-style matchers, default watcher format) are compatibility files for the TZ layout; `agy plugin validate` warns that `hooks/hooks.json` is not loaded, which is expected while both layouts are shipped.
- **The native Antigravity manifest** is `plugin.json` (root; `.antigravity-plugin/plugin.json` takes precedence for multi-provider repositories). Its `name` is lowercase kebab-case and expected to match the plugin directory name; `version` must stay in sync with `package.json`. Strict validation and the Marketplace expect `name`, `displayName`, `description`, `version`, `logo`, `suggestedPrompts`, and `author`; include `$schema` for editor validation. The plugin package must include the manifest and every referenced runtime file — npm's `files` field and `.npmignore` can silently drop them.
- **Antigravity lifecycle hooks** live in `<plugin-root>/hooks.json`; commands run with `<plugin-root>` as the working directory and receive one camelCase JSON event on stdin (`hookEventName`, `conversationId`, `rootConversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`, `lastUserInput`, `cwd`; tool events add `toolCall`, `result`, `error`). Exit `0` and write a JSON response on stdout; nonzero exit, timeout, or invalid JSON fails open and is ignored. Default timeout is `30` seconds. Shell commands run through `sh` on macOS/Linux and `cmd.exe` on Windows, so use a cross-platform command such as `node ./scripts/hook.mjs` rather than a shell script path. Native events are `SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, and `Stop`; `PreToolUse` can return `decision` (`allow`, `deny`, `ask`, `force_ask`, `auto_approve`, `deny_unless_prior_grant`), `reason`, `overwrite` args, or `permissionOverrides`; `PostToolUse` can return `overwriteResult`; `PreInvocation`/`PostInvocation`/`SessionStart` use `injectSteps` (with `systemMessage`, `userMessage`, or `errorMessage`) and optional `terminationBehavior`; `Stop` returns `decision: "continue"` with `reason` and must check `continuationActive` to avoid loops. Native Antigravity hooks have no `UserPromptSubmit` event — prompt-time injection happens in `PreInvocation`. Portable 1.1.0 hooks use snake_case fields, a top-level `hooks` object, no `matcher`, and empty/whitespace stdout for no opinion (`{}` is not a no-opinion response there).
- **Plugin path variables.** Installed plugins are unpacked read-only at `~/.gemini/config/plugins/<plugin-name>`; `${PLUGIN_ROOT}` resolves there, `${PLUGIN_DATA}` is a persistent writable data directory, and both are exported as `PLUGIN_ROOT`/`PLUGIN_DATA` to plugin MCP servers. Native `hooks.json` commands already start in `<plugin-root>`, so use relative paths such as `node ./scripts/hook.mjs` there; portable 1.1.0 hook `args` expand `${PLUGIN_ROOT}` and `${PLUGIN_DATA}` but `command` does not.
- **Antigravity is not Claude Code, Codex, Qwen Code, or Gemini CLI.** Do not copy Claude Code, Codex, Qwen Code, Gemini CLI, or OpenCode plugin docs/APIs without checking Antigravity support. Antigravity has its own manifest (`plugin.json`), camelCase hook protocol, tool names (`read_file`, `write_file`, `edit_file`, `run_command`, `call_mcp_tool`, …), and file layout; compatibility is partial at best.

## Git conventions

Commit messages are **English**, Conventional Commits.

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`. Dependency bumps, build/config changes, and formatting land under `chore`.

```text
<type>: <description>
```

- **No scope.** The description is enough; a scope repeats the area and filters nothing.
- Keep the body short. The code says *what*; the commit says *why*. Long bodies go stale faster than short ones.

Rules:

- **`main` is always green** — all tests pass and `node --test` is clean.
- **One branch per unit of work**, branched from `main`: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`.
- **`feat:` and `fix:` carry their tests in the same commit** — the test ships with the code, not in a follow-up.
- **Rule changes are `docs:` commits.** Editing `AGENTS.md` goes in a `docs:` commit, separate from implementation commits.
- **Documentation follows the change.** When a change is user-visible, `README.md` and `CHANGELOG.md` are updated in the same commit as the behaviour they describe; a docs-only edit may touch either alone.
- **Squash-merge** the PR into `main`; the PR title becomes the commit message.

## Docs

- Official Antigravity documentation: `https://antigravity.google/docs/`.
- Relevant pages: `https://antigravity.google/docs/build-plugins/`, `https://antigravity.google/docs/plugins/`, `https://antigravity.google/docs/hooks/`, `https://antigravity.google/docs/skills/`, `https://antigravity.google/docs/mcp/`, `https://antigravity.google/docs/rules/`, `https://antigravity.google/docs/marketplace/`.
- Manifest schemas: `https://antigravity.google/schemas/v1/plugin.json` for native plugins; `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json` and `https://agent-plugins.org/schemas/1.1.0/plugin.schema.json` for portable packages.
- When filling out `README.md`, start with `# Antigravity Diff Reminder` exactly — followed by one sentence: what the plugin adds and where. It is the only user-facing document.
- `README.md` is published on npm, so every link and image is a full `https://…` URL, including the license.
