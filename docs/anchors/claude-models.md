---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-30
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Per the models overview, start with Opus 5.6 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.6 at higher effort still falls short. All current models use adaptive thinking and a 1M-token context window. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias   | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|---------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable` | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`   | `opus`  | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-6` | `sonnet`| 1M      | 128k       | $2 / $10                  | Balanced default: speed plus intelligence for most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku` | 1M      | 128k       | $0.10 / $0.50 (prompts over 100k tokens: $0.50 / $2.50) | Fast, cheap, high-volume tasks, classification, routing, subagents |

`claude-mythos-5-2` is the same tier as Fable 5.2 without dual-use safety measures. It is limited-availability (Cyber Verification Program) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). In Claude Code, aliases follow the current default for that tier: Opus 5.6 and Sonnet 5.6 became the defaults in v2.1.354. To stay on 5.5, pick `/model claude-opus-5-5` explicitly. On Enterprise plans, 5.6 models stay off until an admin enables them.

## ID pinning behavior

Every Claude API model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-6`). Use them for stability. Aliases in Claude Code still move when defaults are promoted.

## Previous generation and retired models

Do not use these IDs in new code or configs.

- Still available, superseded: `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001`
- Retired on the Claude API (may remain on some cloud platforms): `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-5`, `claude-sonnet-4-0`
- Older and long retired: `claude-3-*` (Opus, Sonnet, Haiku, 3.5 Sonnet, 3.5 Haiku), `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

Retirement commitments (earliest dates): Fable 5.2 not before 2027-11-09, Opus 5.6 and Sonnet 5.6 not before 2027-12-21, Haiku 5.5 not before 2027-10-07.

## Tokenizer note

Claude 4.7 and later models (including all 5.x) use a tokenizer that produces roughly 30% more tokens for the same text than 4.6 and earlier. Factor this into cost estimates when migrating from older models.

## Cost levers

- Prompt cache reads cost 5% of base input on Opus 5.6 / Sonnet 5.6 and 2.5% on Fable 5.2 (10% on older models). Batch API is 50% off.
- Fast mode (up to 2.5x output speed) is available on Fable 5.2 and Opus 5.6 at premium prices ($16/$80 and $8/$40 per MTok).

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-6`
- **Deep reasoning / agentic planning (start here for most API workloads):** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-6`) for production stability; they are pinned snapshots. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Opus 5.6 can be over-cautious about rules and guardrails; prune self-imposed rules in `CLAUDE.md` rather than piling on more.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
