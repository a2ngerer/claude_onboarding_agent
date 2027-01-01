---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2027-01-01
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable 5.2 sits above Opus as the highest-capability generally available model. Start with Opus 5.6 for most workloads; move to Fable 5.2 when evals on Opus 5.6 at higher effort still fall short. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-6` | `sonnet` | 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | $0.10 / $0.50 (prompts ≤100k; $0.50 / $2.50 above) | Fast, cheap, high-volume tasks (classification, extraction, routing) and subagents |

All four use adaptive thinking. `claude-mythos-5-2` is the Fable-class model without dual-use safety measures; it is limited-availability (verified orgs only) and not for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default. In Claude Code, `/model claude-opus-5-5` returns to the previous Opus.

## ID pinning behavior

Every Claude model ID from the 4.6 generation on is a pinned snapshot, including dateless IDs (e.g. `claude-opus-5-6`). Use them for stability without memorizing a dated ID. Aliases still move; for reproducibility across alias promotions, use the full ID.

## Still available (older, not recommended for new work)

`claude-fable-5-1`, `claude-fable-5`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-4-5` (200k context, 64k output, $1 / $5).

## Retired / deprecated

Do not use these in new code or configs. They are retired on the first-party API (some remain on partner clouds only).

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-5`, `claude-sonnet-4-0`
- `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`
- `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

Retirement commitments for current models: Fable 5.2 not before 2027-11-09; Opus 5.6 and Sonnet 5.6 not before 2027-12-21; Haiku 5.5 not before 2027-10-07.

## Tokenizer note

Claude 4.7 and later models use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from 4.6 and earlier.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-6`
- **Deep reasoning / agentic planning:** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full IDs (`claude-opus-5-6`) for production stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Claude Sonnet 5.5/5.6 reject `thinking: disabled` (Sonnet 5.6 also rejects `between_tools`). Remove `CLAUDE_CODE_EXTRA_BODY` thinking overrides or pin Sonnet 5.5.
- Prompt-cache reads are cheap on 5.x: 0.05x base input on Opus/Sonnet 5.5–5.6, 0.025x on Fable 5.1–5.2.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
