---
name: claude-tools
description: How to configure Claude's core tooling surface — hooks, rules, memory files, settings, slash commands, plugins
last_updated: 2026-12-30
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
- `AGENTS.md` — Claude Code can read a repository's `AGENTS.md` in place of `CLAUDE.md`. If the repo keeps both, `CLAUDE.md` imports it with `@AGENTS.md`.
- Auto memory: Claude also writes its own notes (`MEMORY.md`, first 200 lines / 25KB load each session). Run `/doctor prompt-audit` to check instruction files for outdated or conflicting guidance.
- Size target: keep each `CLAUDE.md` under ~200 lines. Longer files reduce adherence.
- For modular rules, use `.claude/rules/*.md` with optional `paths:` frontmatter to scope by glob. Rules without `paths:` load unconditionally.
- Imports: `@path/to/file` inside `CLAUDE.md` pulls another file into context at launch (max depth 5).

## Settings

Top-level keys in `.claude/settings.json`: `permissions`, `env`, `hooks`, `mcpServers`, `model`, `agent`, `outputStyle`, `sandbox`, `claudeMdExcludes`, `fallbackModel`, `requiredMinimumVersion`, `enforceAvailableModels`. Permission rules evaluate in order `deny → ask → allow`; first match wins. Precedence: managed > `--settings` > `.claude/settings.local.json` > `.claude/settings.json` > `~/.claude/settings.json`; list keys such as `permissions.allow` merge across files. MCP deny/ask rules can match one parameter, e.g. `mcp__github__create_pull_request(repo:acme*)`.

```json
{ "permissions": { "allow": ["Bash(npm run test *)"], "deny": ["Read(./.env)"] } }
```

- **`fallbackModel`** — ordered chain of models to use when the primary `model` is unavailable or rate-limited; the highest-precedence file that defines it wins whole.
- **`requiredMinimumVersion`** — semver string; Claude Code refuses to run if the installed version is older.
- **`enforceAvailableModels`** — boolean; when `true`, rejects model IDs not available in the current account/tier at startup rather than failing at runtime.

**Safe mode:** Set `CLAUDE_CODE_SAFE_MODE=1` in the environment to disable CLAUDE.md loading, plugins, skills, hooks, and MCP servers. Useful for security-sensitive CI environments or troubleshooting a broken config.

## Hooks

| Event | Typical use | Example |
|---|---|---|
| `SessionStart` / `Setup` | Load context or env vars on open; one-time prep with `--init-only` | Inject current git branch |
| `InstructionsLoaded` | React when a CLAUDE.md or `.claude/rules/*.md` file loads | Log which rules were loaded |
| `UserPromptSubmit` / `UserPromptExpansion` | Validate or enrich the prompt (input now includes `attachments`); gate command expansion | Block secret patterns |
| `PreToolUse` / `PermissionRequest` / `PermissionDenied` / `PreSkillShellCommand` | Block, gate, or react to a tool call, permission decision, or skill shell injection | Deny `Bash(rm -rf *)` |
| `PostToolUse` / `PostToolUseFailure` / `PostToolBatch` | Lint or log after a tool (or a full parallel batch) finishes | Auto-run `eslint --fix` after `Edit` |
| `SubagentStart` / `SubagentStop` / `TaskCreated` / `TaskCompleted` / `TeammateIdle` | Track subagent, task, and agent-team lifecycle | Log delegated work |
| `Stop` / `StopFailure` / `Interrupt` | Cleanup when a turn ends, errors, or is interrupted | Persist session notes |
| `PreCompact` / `PostCompact` | Save or re-inject state around context compaction | Reload pinned snippets |
| `ConfigChange` / `CwdChanged` / `DirectoryAdded` / `FileChanged` / `PreModelSwitch` / `PostModelSwitch` | React to config, directory, file, or model changes | Reload env on `cd` |
| `WorktreeCreate` / `WorktreeRemove` | Set up or clean up a worktree | `npm ci` in the new branch |
| `Elicitation` / `ElicitationResult` | Intercept MCP server requests for user input | Auto-answer known prompts |
| `MessageDisplay` / `Notification` | Annotate displayed messages; route notifications | Inject a reminder banner |
| `SessionEnd` | Release resources or save artifacts | Flush metrics |

`mcp_tool` hooks retry when an MCP server restarts and so may run twice; set `"onFailure": "block"` to block if the retry fails. `SubagentStop` hooks cannot block structured output; use a `PreToolUse` hook on `StructuredOutput` instead.

Hooks live in `.claude/settings.json` under `hooks.<EventName>[]` with a `matcher` and a list of `{ type, command }` entries. Plugins ship hooks in `hooks/hooks.json`.

## Slash commands

- Skills and custom commands are merged. Project skills live at `.claude/skills/<name>/SKILL.md`; user skills at `~/.claude/skills/<name>/SKILL.md`.
- Plugin-provided skills are namespaced: `/<plugin-name>:<skill-name>` to prevent collisions.
- Arguments: `$ARGUMENTS` (full string), `$0`/`$1`/… or `$ARGUMENTS[N]` (positional), named args via `arguments:` frontmatter.
- Name slugs: lowercase letters, digits, hyphens only; max 64 chars.
- `/reload-skills` — hot-reload skill/command files without restarting the session.
- `/cd <path>` — change the working directory for the current session.
- `/plugin list` — list installed plugins and their status. `/plugin install <plugin>@<marketplace>` opens that plugin's install step.
- `/skill-doctor` — report each skill's context cost and usage; `/doctor prompt-audit` — audit instruction files.
- CLI (not slash commands): `claude plugin init` scaffolds a plugin; `claude agents` lists named subagents.

## SKILL.md frontmatter fields

| Field | Purpose |
|---|---|
| `name` / `description` | Command name (defaults to directory name) and when to use it; `description` + `when_to_use` truncate at 1,536 characters, so put the key use case first |
| `when_to_use` | Extra trigger phrases appended to `description` |
| `argument-hint` / `arguments` | Autocomplete hint; named positional arguments for `$name` substitution |
| `allowed-tools` / `disallowed-tools` | Tools usable without prompting / denied while the skill is active |
| `model` | Override model for the turn (aliases: `fable`, `opus`, `sonnet`, `haiku`, `inherit`) |
| `effort` | `low` to `max` — effort level for the current turn |
| `context: fork` + `agent` | Run the skill in a forked subagent; `agent` picks the type (e.g. `Explore`); `background: false` waits for the result |
| `paths` | Glob patterns for files that activate the skill |
| `hooks` | Hook definitions scoped to the skill, keyed by event name |
| `shell` | `bash` or `powershell` for `` !`command` `` injections |
| `disable-model-invocation` | `true` stops Claude loading the skill on its own — use for workflows with side effects (deploys) |
| `user-invocable` | `false` hides the skill from the `/` menu; only Claude can invoke it (background knowledge) |

Unrecognized fields are ignored without error. Outside Claude Code (claude.ai uploads, Skills API) only `name`, `description`, `license`, `compatibility`, `metadata`, and `allowed-tools` are accepted.

## Plugins

- Manifest: `.claude-plugin/plugin.json` with `name`, `version` (semver), `description`, optional `author`, `homepage`, `repository`, `displayName`, `defaultEnabled`, `dependencies`.
  - `displayName` — human-readable name shown in the marketplace and `/plugin list`.
  - `defaultEnabled` — boolean; whether the plugin activates on install without user opt-in.
  - `dependencies` — list of other plugin names that must be installed for this plugin to function.
- Components sit at the plugin root, not inside `.claude-plugin/`: `skills/`, `agents/`, `commands/`, `hooks/`, `.mcp.json`, `.lsp.json`, `monitors/`, `settings.json`.
- Version every release; users update through the marketplace. `/reload-plugins` picks up local edits.

## Recommendations

- Prefer skills (`SKILL.md`) over fat `CLAUDE.md` sections for anything longer than a few bullets or invoked only sometimes.
- Use a `PostToolUse` hook to run linters or formatters after `Write`/`Edit` instead of instructing Claude to do it.
- Scope permissions explicitly: allowlist safe commands (`Bash(npm run test *)`), deny reads of secrets (`Read(./.env)`).
- Pin plugin versions in team repos and namespace plugin skills; run `/reload-plugins` after edits instead of restarting.

## Deprecated patterns

- Do not stuff templates, procedures, or tool references into `CLAUDE.md` — move them into `skills/` or `.claude/rules/`; prefer `skills/<name>/SKILL.md` over legacy `.claude/commands/*.md`.
- Do not place `commands/`, `agents/`, `skills/`, or `hooks/` inside `.claude-plugin/`; only `plugin.json` belongs there.
- Do not keep duplicate instructions in `AGENTS.md` and `CLAUDE.md` — keep one source and import it with `@AGENTS.md`.
- Do not silently overwrite an existing `CLAUDE.md` — extend with a delimited, attributed section.
