---
name: claude-tools
description: How to configure Claude's core tooling surface — hooks, rules, memory files, settings, slash commands, plugins
last_updated: 2026-12-06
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
- `AGENTS.md` — not read natively by Claude Code. If the repo needs both, `CLAUDE.md` imports it with `@AGENTS.md`.
- Size target: keep each `CLAUDE.md` under ~200 lines. Longer files reduce adherence.
- For modular rules, use `.claude/rules/*.md` with optional `paths:` frontmatter to scope by glob. Rules without `paths:` load unconditionally.
- Imports: `@path/to/file` inside `CLAUDE.md` pulls another file into context at launch (max depth 5).

## Settings

Top-level keys in `.claude/settings.json`: `permissions`, `env`, `hooks`, `mcpServers`, `model`, `agent`, `outputStyle`, `sandbox`, `claudeMdExcludes`, `fallbackModel`, `requiredMinimumVersion`, `enforceAvailableModels`. Permission rules evaluate in order `deny → ask → allow`; first match wins.

```json
{ "permissions": { "allow": ["Bash(npm run test *)"], "deny": ["Read(./.env)"] } }
```

- **`fallbackModel`** — model to use when the primary `model` is unavailable or rate-limited.
- **`requiredMinimumVersion`** — semver string; Claude Code refuses to run if the installed version is older.
- **`enforceAvailableModels`** — boolean; when `true`, rejects model IDs not available in the current account/tier at startup rather than failing at runtime.

**Safe mode:** Set `CLAUDE_CODE_SAFE_MODE=1` in the environment to disable CLAUDE.md loading, plugins, skills, hooks, and MCP servers. Useful for security-sensitive CI environments or troubleshooting a broken config.

## Hooks

Claude Code currently documents 34 hook events (plus newer additions such as `Interrupt`, added in v2.1.335):

| Group | Events |
|---|---|
| Session | `SessionStart`, `Setup`, `InstructionsLoaded`, `ConfigChange`, `CwdChanged`, `DirectoryAdded`, `FileChanged`, `SessionEnd` |
| Prompt | `UserPromptSubmit`, `UserPromptExpansion` (can block expansion), `MessageDisplay` |
| Tools | `PreToolUse` (can block), `PreSkillShellCommand` (can block), `PermissionRequest`, `PermissionDenied`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch` |
| Agents and tasks | `SubagentStart`, `SubagentStop`, `TaskCreated`, `TaskCompleted`, `TeammateIdle` |
| Turn end | `Stop`, `StopFailure`, `Notification`, `Interrupt` |
| Context and model | `PreCompact`, `PostCompact`, `PreModelSwitch` (can block), `PostModelSwitch` |
| Worktrees | `WorktreeCreate` (replaces default git behavior), `WorktreeRemove` |
| MCP | `Elicitation`, `ElicitationResult` |

Typical uses: `SessionStart` injects the git branch; `PreToolUse` denies `Bash(rm -rf *)`; `PostToolUse` runs `eslint --fix` after `Edit`; `PreCompact`/`PostCompact` checkpoint and re-inject context; `WorktreeCreate` runs `npm ci` in a new worktree. An unknown event name in settings produces a warning and is skipped.

Hooks live in `.claude/settings.json` under `hooks.<EventName>[]` with a `matcher` and a list of `{ type, command }` entries. Plugins ship hooks in `hooks/hooks.json`. Hooks and a status line can also be delivered from an organization's managed settings.

## Slash commands

- Skills and custom commands are merged. Project skills live at `.claude/skills/<name>/SKILL.md`; user skills at `~/.claude/skills/<name>/SKILL.md`. Legacy `.claude/commands/*.md` files still work.
- Plugin-provided skills are namespaced: `/<plugin-name>:<skill-name>` to prevent collisions.
- Arguments: `$ARGUMENTS` (full string), `$0`/`$1`/… or `$ARGUMENTS[N]` (positional), named args via `arguments:` frontmatter.
- Name slugs: lowercase letters, digits, hyphens only; max 64 chars.
- `/reload-skills` — hot-reload skill/command files without restarting the session.
- `/cd <path>` — change the working directory for the current session (also loads that directory's project skills).
- `/skills` — list available skills; `/skill-doctor` reports per-skill context cost and usage; `/doctor` runs a setup checkup.
- `/plugin list` — list installed plugins and their status.
- `/plugin install <git address>` — install a plugin from a `git@`, `https://`, or `owner/repo` address.
- `claude agents` — list all available named subagents (CLI).

## SKILL.md frontmatter fields

All fields are optional; only `description` is recommended. Unrecognized fields are ignored silently, so spelling matters.

| Field | Purpose |
|---|---|
| `name` | Command name; defaults to the directory name |
| `description` / `when_to_use` | What the skill does and trigger phrases; combined text is cut at 1,536 characters |
| `argument-hint` / `arguments` | Autocomplete hint / named positional arguments for `$name` substitution |
| `allowed-tools` / `disallowed-tools` | Tools usable without prompting / tools removed while the skill is active |
| `model` | Model for the turn (accepts aliases `fable`, `opus`, `sonnet`, `haiku`, or `inherit`) |
| `effort` | `low` / `medium` / `high` / `xhigh` / `max` |
| `context: fork` | Run the skill in a forked subagent; pair with `agent:` (e.g. `Explore`) and `background:` (`false` waits for the result) |
| `hooks` | Hook definitions keyed by event name |
| `paths` | Glob patterns for files that activate the skill |
| `shell` | `bash` or `powershell` for `` !`command` `` blocks |
| `disable-model-invocation` | `true` stops Claude loading the skill on its own |
| `user-invocable` | `false` hides the skill from the `/` menu |
| `metadata`, `license`, `compatibility` | Accepted but not acted on |

Only `name`, `description`, `license`, `compatibility`, `metadata`, and `allowed-tools` work outside Claude Code (claude.ai uploads, Skills API); other fields cause a hard error there.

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

## Deprecated patterns

- Do not stuff templates, multi-step procedures, or tool references into `CLAUDE.md` — move them into `skills/` or `.claude/rules/`.
- Do not place `commands/`, `agents/`, `skills/`, or `hooks/` inside `.claude-plugin/`; only `plugin.json` belongs there.
- Do not use legacy `.claude/commands/*.md` for new functionality — prefer `skills/<name>/SKILL.md` so supporting files and frontmatter are available.
- Do not silently overwrite an existing `CLAUDE.md` — extend with a delimited, attributed section.
