---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2027-01-02
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Start with Opus 5.6 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.6 at higher effort still falls short. All current models use adaptive thinking and a 1M context window. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias   | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|---------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable` | 1M      | 128k       | $8 / $40                  | Maximum capability, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`   | `opus`  | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-6` | `sonnet`| 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most coding tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku` | 1M      | 128k       | from $0.10 / $0.50        | Fast, cheap, high-volume tasks, classification, routing, subagents |

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited-availability (Cyber Verification Program) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier and move when Anthropic promotes a new default. Since Claude Code 2.1.354, `model: opus|sonnet|haiku` in skills, commands, and agents resolves to the session's version of that family on some providers.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-6`). Use them for stability; aliases are the only moving pointers.

## Previous generation (still available)

`claude-fable-5-1`, `claude-fable-5`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5`, `claude-haiku-4-5-20251001` (200k context, 64k output, $1 / $5).

## Retired / retiring

Do not use these IDs in new code or configs.

- `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-sonnet-4-5` — retired on the Claude API (Sonnet 4.5 remains on Bedrock runtime only)
- `claude-opus-4-1` — retired on the Claude API; retires on Bedrock 2027-01-08
- `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`
- `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

Current models are committed to stay available not sooner than: Haiku 5.5 2027-10-07, Fable 5.2 2027-11-09, Opus 5.6 and Sonnet 5.6 2027-12-21.

## Tokenizer note

Models from Opus 4.7 onward use a tokenizer that produces roughly 30% more tokens for the same text than earlier models (1M tokens is about 555k words). Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-6`
- **Deep reasoning / agentic planning (recommended starting point):** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-6`) for production stability; they are pinned snapshots. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Adaptive thinking is always on for Fable, Opus, and Sonnet; steer it with the `effort` parameter rather than `budget_tokens`.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment. Opus 5.6 can over-apply rules it invents for itself, so prune unnecessary rules in prompts.
