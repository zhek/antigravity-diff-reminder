# Changelog

## [1.0.0] — 2026-12-24

### Added

- Google Antigravity plugin with `PreToolUse`, `PostToolUse`, `UserPromptSubmit`
  and `Stop` hooks that watches files read or edited by the agent, prevents
  overwriting externally modified files, and injects line-numbered change
  reminders into the next prompt with size, cache and context budgets.
- File tracking for `view_file`, `write_to_file`, `replace_file_content` and
  `multi_replace_file_content`, including files referenced in a prompt with
  `@path` (for example `@fact.txt`) that are not opened through a file tool.
- Agent Plugins 1.1.0 plugin layout (`plugin.json` and `hooks.json`) loaded
  directly by `agy`, with support for the local `read_file`, `write_file` and
  `edit_file` tools and their `Path` argument.

[1.0.0]: https://github.com/zhek/antigravity-diff-reminder/releases/tag/v1.0.0
