# Antigravity Diff Reminder

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/zhek/antigravity-diff-reminder/blob/main/LICENSE)

**Related diff-reminder plugins:** [OpenCode](https://github.com/zhek/opencode-diff-reminder) · [Codex](https://github.com/zhek/codex-diff-reminder) · [Qwen](https://github.com/zhek/qwen-diff-reminder)

Claude Code-style file change reminders for Google Antigravity: detects manual edits (including external paths) and injects line-numbered diffs into context, so you never have to tell the agent to re-read modified files.

## Why use it

- **No manual re-read prompts:** Edit files in your editor between prompts—the agent automatically receives the updated lines on your next message.
- **Overwrite protection:** Blocks `write_to_file`, `replace_file_content` and `multi_replace_file_content` if a file changed on disk since the agent last read it.
- **Works anywhere:** Tracks files inside and outside `cwd` (including `~` paths) without requiring `.git`.
- **Context-friendly:** Injects only compact `cat -n` line snippets within strict size budgets.

## Example

```text
  Without this plugin                           With antigravity-diff-reminder
 ────────────────────────                      ───────────────────────────────
  1. You: "Check @data.json"                    1. You: "Check @data.json"
  2. You edit data.json & save                  2. You edit data.json & save
  3. You: "What's the status?"                  3. You: "What's the status?"
  4. Antigravity: ❌ Answers from old file       ↳ Plugin attaches only changed lines
     (until you say "re-read data.json")        4. Antigravity: ✅ Answers using updated data
```

On step 3, the plugin silently attaches this reminder to your prompt:

```xml
<system-reminder>
Note: /path/to/data.json changed on disk since you last read it. That's usually deliberate, so take it as the current state rather than reverting it; if the change looks wrong, say so rather than undoing it yourself — otherwise no need to call it out. Here are the relevant changes (shown with line numbers):
12	  "status": "approved"
</system-reminder>
```

## What it does

The plugin uses four command hooks:

- `PreToolUse` — blocks the write when a tracked file was modified since the agent last read it. The exact message is:
  `File has been modified since read, either by the user or by a linter. Read it again before attempting to write it.`
- `PostToolUse` — stores a normalized snapshot (CRLF converted to LF) of files read or written by `view_file`, `write_to_file`, `replace_file_content`, `multi_replace_file_content`, `read_file`, `write_file` or `edit_file`. Reading with `view_file` caches the full file even when `StartLine`/`EndLine` are set.
- `UserPromptSubmit` — compares tracked files with their snapshots and injects a `<system-reminder>` block with line-numbered changes. Files referenced in the prompt as `@path` (for example `@data.txt`, `@../notes.txt`, or `@~/my_data.txt`) are tracked automatically even when no file tool is called; relative paths resolve against the project `cwd`, and spaces or punctuation in the path can be escaped with `\` (for example `@my\ notes.txt`). Mentioning a changed file as `@path` does not produce a reminder for that same prompt because Antigravity already includes the file's current content.
- `Stop` — removes the session state file in Claude-compatible clients. In Antigravity's Agent Plugins mode, `Stop` fires at the end of every turn, so state is kept for the next prompt; a `SessionEnd` event, if your client sends one, removes it.

File tools are recognized by their parameters: `AbsolutePath`, `Path`, `file_path` or `path` for reads, and `TargetFile`, `Path`, `file_path` or `path` for writes and edits. The plugin recognises both `view_file`/`write_to_file`/`replace_file_content`/`multi_replace_file_content` and the local `agy` tool names `read_file`/`write_file`/`edit_file`. Files inside and outside the project `cwd` are supported, including `~` paths, and the plugin works without `.git`.

## Install

Install from GitHub:

```bash
agy plugin install https://github.com/zhek/antigravity-diff-reminder
```

Or from a local checkout:

```bash
agy plugin install ./antigravity-diff-reminder
```

`agy` copies the plugin into its local profile, so reinstall after changing code, manifest, or hooks. Remove it with:

```bash
agy plugin uninstall antigravity-diff-reminder
```

Restart Antigravity after installing or updating the plugin.

## Requirements

- Google Antigravity App v2.39.0+ or the `agy` CLI (verified with `agy` v1.6.4).
- `node` available on `PATH` for running the hook script. No third-party dependencies are needed.

## Behaviour and limits

- Session state is stored at `os.tmpdir()/antigravity-diff-reminder-<session_id>.json`. It persists between turns in Antigravity and is removed when a `SessionEnd` event is received.
- Up to `100` files are tracked per session; the least recently accessed file is evicted first (LRU).
- URLs and a lone `@` in a prompt are ignored when looking for `@path` mentions.
- Files larger than `1 MB` (`1048576` bytes) are not cached. If a tracked file grows past that size before a prompt, its cache entry is removed and the reminder reports:
  `Note: <path> changed on disk and is larger than 1 MB. Read it again via view_file before relying on its contents.`
- A tracked file deleted before a prompt removes its cache entry and adds:
  `Note: <path> was deleted on disk since you last read it.`
- Changed-line fragments include `3` lines of context and use `cat -n` style (`<line-number>\t<line-text>`).
- A single-file diff is limited to `200` lines and `8 KB` (`8192` bytes). Exceeding either limit replaces the diff with:
  `Note: <path> changed on disk significantly (+N/-M lines). Read it again via view_file before relying on its contents.`
- One prompt carries at most `15` files with detailed diffs and `20 KB` (`20480` bytes) of reminder content. Remaining changed files are listed as `<path> (changed on disk, diff omitted due to context budget)`.
- The detailed reminder text is:
  `Note: <path> changed on disk since you last read it. That's usually deliberate, so take it as the current state rather than reverting it; if the change looks wrong, say so rather than undoing it yourself — otherwise no need to call it out. Here are the relevant changes (shown with line numbers):`

## License

[MIT](https://github.com/zhek/antigravity-diff-reminder/blob/main/LICENSE)
