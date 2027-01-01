---
name: claude-tools
description: How to configure Claude's core tooling surface — hooks, rules, memory files, settings, slash commands, plugins
last_updated: 2027-01-01
sources:
  - https://docs.claude.com/en/docs/claude-code/hooks
  - https://docs.claude.com/en/docs/claude-code/settings
  - https://docs.claude.com/en/docs/claude-code/plugins
  - https://docs.claude.com/en/docs/claude-code/slash-commands
  - https://docs.claude.com/en/docs/claude-code/memory
version: 3
---

## Memory files

- `CLAUDE.md` — project instructions at `./CLAUDE.md` or `./.claude/CLAUDE.md`; user-level at `~/.claude/CLAUDE.md`. Loaded into every session.
- `CLAUDE.local.md` — personal project notes; gitignored, appended after `CLAUDE.md`.
- `AGENTS.md` — Claude can read a repo's `AGENTS.md` in place of `CLAUDE.md`. If the repo needs both, `CLAUDE.md` can still import it with `@AGENTS.md`.
- Setting `CLAUDE_CONFIG_DIR` stops `~/.claude` instructions loading; add `@~/.claude/CLAUDE.md` to the project `CLAUDE.md` to keep them.
- Size target: keep each `CLAUDE.md` under ~200 lines. Longer files reduce adherence.
- For modular rules, use `.claude/rules/*.md` with optional `paths:` frontmatter to scope by glob. Rules without `paths:` load unconditionally.
- Imports: `@path/to/file` inside `CLAUDE.md` pulls another file into context at launch (max depth 5).

## Settings

Top-level keys in `.claude/settings.json`: `permissions`, `env`, `hooks`, `mcpServers`, `model`, `agent`, `outputStyle`, `sandbox`, `claudeMdExcludes`, `fallbackModel`, `requiredMinimumVersion`, `enforceAvailableModels`. Precedence (highest first): managed, `--settings`, `.claude/settings.local.json`, `.claude/settings.json`, `~/.claude/settings.json`; lists such as `permissions.allow` merge. Permission rules evaluate in order `deny → ask → allow`; first match wins. `auto`/`bypassPermissions` `defaultMode` is ignored in project settings.

```json
{ "permissions": { "allow": ["Bash(npm run test *)"], "deny": ["Read(./.env)"] } }
```

- **`fallbackModel`** — model to use when the primary `model` is unavailable or rate-limited.
- **`requiredMinimumVersion`** — semver string; Claude Code refuses to run if the installed version is older.
- **`enforceAvailableModels`** — boolean; when `true`, rejects model IDs not available in the current account/tier at startup rather than failing at runtime.

**Safe mode:** Set `CLAUDE_CODE_SAFE_MODE=1` in the environment to disable CLAUDE.md loading, plugins, skills, hooks, and MCP servers. Useful for security-sensitive CI environments or troubleshooting a broken config.

## Hooks

| Event | Typical use | Example |
|---|---|---|
| `SessionStart` | Load context or env vars on session open | Inject current git branch |
| `InstructionsLoaded` | A CLAUDE.md or `.claude/rules/*.md` file loads; inspect `load_reason` | Log which rules were loaded |
| `UserPromptSubmit` | Validate or enrich the user prompt | Block secret patterns |
| `PreToolUse` | Block or gate a tool call | Deny `Bash(rm -rf *)` |
| `PermissionRequest` / `PermissionDenied` | Decide a permission prompt / react when auto mode denies a call | Auto-approve a safe pattern |
| `PostToolUse` / `PostToolUseFailure` | Lint or log after a tool succeeds / fails | Auto-run `eslint --fix` after `Edit` |
| `PostToolBatch` | React after a full parallel tool batch completes | Summarize a batch of file reads |
| `MessageDisplay` | Intercept or annotate a message before it is shown | Inject a reminder banner |
| `PreCompact` | Save state before context compaction | Checkpoint session notes |
| `PostCompact` | Re-inject context after compaction | Reload pinned snippets |
| `WorktreeCreate` | Set up a fresh worktree (install deps, copy env) | `npm ci` in the new branch |
| `WorktreeRemove` | Clean up after a worktree is deleted | Remove temp build artifacts |
| `SubagentStart` / `SubagentStop` | A subagent spawns / finishes | Log delegated work |
| `ConfigChange` / `CwdChanged` / `FileChanged` | Settings, working directory, or watched file changed | Reload env on `cd` |
| `PreModelSwitch` / `PostModelSwitch` | Around a model change; pre can block | Gate switches to costly models |
| `Stop` / `StopFailure` | Claude finishes a turn / turn ends on API error | Persist session notes |
| `SessionEnd` | Release resources or save artifacts | Flush metrics |

There are ~34 events (also `Setup`, `UserPromptExpansion`, `Notification`, `TaskCreated`/`TaskCompleted`, `Elicitation`, …). Hooks live in `.claude/settings.json` under `hooks.<EventName>[]` with a `matcher` and a list of `{ type, command }` entries. `mcp_tool` hooks accept `onFailure: block|continue`. Plugins ship hooks in `hooks/hooks.json`.

## Slash commands

- Skills and custom commands are merged. Project skills live at `.claude/skills/<name>/SKILL.md`; user skills at `~/.claude/skills/<name>/SKILL.md`. Legacy `.claude/commands/*.md` files still work.
- Plugin-provided skills are namespaced: `/<plugin-name>:<skill-name>` to prevent collisions.
- Arguments: `$ARGUMENTS` (full string), `$0`/`$1`/… or `$ARGUMENTS[N]` (positional), named args via `arguments:` frontmatter.
- Name slugs: lowercase letters, digits, hyphens only; max 64 chars.
- `/reload-skills` — hot-reload skill files. `/skill-doctor` shows which skills cost context; `/doctor prompt-audit` audits memory instructions.
- `/cd <path>` — change the working directory for the current session.
- `claude plugin init` — scaffold a new plugin in the current directory (CLI, not a slash command).

## SKILL.md frontmatter fields

| Field | Purpose |
|---|---|
| `name`, `description`, `when_to_use` | Command name (defaults to dir name); what/when; extra trigger phrases (description + `when_to_use` truncated at 1,536 chars) |
| `argument-hint`, `arguments` | Autocomplete hint; named positional args for `$name` substitution |
| `allowed-tools` / `disallowed-tools` | Tools allowed without prompts / denied while the skill is active |
| `model`, `effort` | Model override (aliases OK); effort `low` through `max` |
| `context: fork`, `agent` | Run in a forked subagent; which subagent type to use |
| `background` | With `context: fork`, `false` waits for the result |
| `paths` | Glob patterns that activate the skill |
| `hooks`, `shell` | Skill-scoped hooks; `bash` or `powershell` for `` !`cmd` `` injections |
| `disable-model-invocation` | `true` — Claude never auto-loads it; run via `/name` only |
| `user-invocable` | `false` — hidden from `/` menu; only Claude invokes it |

Unrecognized fields are ignored without error. On claude.ai / the Skills API only `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools` are allowed.

## Plugins

- Manifest: `.claude-plugin/plugin.json` with `name`, `version` (semver), `description`, optional `author`, `homepage`, `repository`, `displayName`, `defaultEnabled`, `dependencies`.
  - `displayName` — human-readable name shown in the marketplace and `/plugin list`.
  - `defaultEnabled` — boolean; whether the plugin activates on install without user opt-in.
  - `dependencies` — list of other plugin names that must be installed for this plugin to function.
- Components sit at the plugin root, not inside `.claude-plugin/`: `skills/`, `agents/`, `commands/`, `hooks/`, `.mcp.json`, `.lsp.json`, `monitors/`, `settings.json`.
- Version every release; users update through the marketplace. `/reload-plugins` picks up local edits.

## Recommendations

- Point-don't-dump in `CLAUDE.md`: keep it short and reference detail files via `@imports` or `.claude/rules/`.
- Prefer skills (`SKILL.md`) over fat `CLAUDE.md` sections for anything longer than a few bullets or invoked only sometimes.
- Use a `PostToolUse` hook to run linters or formatters after `Write`/`Edit` instead of instructing Claude to do it.
- Scope permissions explicitly: allowlist safe commands (`Bash(npm run test *)`), deny reads of secrets (`Read(./.env)`).
- Pin plugin versions in team repos; run `/reload-plugins` after edits instead of restarting.

## Deprecated patterns

- Do not stuff templates, multi-step procedures, or tool references into `CLAUDE.md` — move them into `skills/` or `.claude/rules/`.
- Do not place `commands/`, `agents/`, `skills/`, or `hooks/` inside `.claude-plugin/`; only `plugin.json` belongs there.
- Do not use legacy `.claude/commands/*.md` for new functionality — prefer `skills/<name>/SKILL.md` so supporting files and frontmatter are available.
- Do not silently overwrite an existing `CLAUDE.md` — extend with a delimited, attributed section.
