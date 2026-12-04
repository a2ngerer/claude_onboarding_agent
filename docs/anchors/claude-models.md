---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-04
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5. The Fable tier sits above Opus as the highest-capability generally available model. Default to the latest IDs listed below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning and long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Balanced default — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / from $0.50   | Fast, cheap, high-volume tasks, classification, routing, subagents |

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited-availability (Cyber Verification Program) and not recommended for general use.

All current models use adaptive thinking (always on for Fable and Opus) steered by the `effort` parameter. Manual `thinking.type: "enabled"` with `budget_tokens` is not accepted on current models.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-5`). Use them for stability without memorizing a dated ID. Aliases in Claude Code still move; for reproducibility across alias promotions, use the full ID.

## Older models still available

Prefer the 5.5 generation for new work. Earlier models remain listed with their own pricing:

- Fable 5.1 / 5 (`claude-fable-5-1`, `claude-fable-5`) — $10 / $50
- Opus 5 (`claude-opus-5`), Opus 4.8 / 4.7 / 4.6 — $5 / $25, 1M context
- Sonnet 5 (`claude-sonnet-5`) — $2 / $10; Sonnet 4.6 (`claude-sonnet-4-6`) — $3 / $15
- Opus 4.5 and Haiku 4.5 (`claude-haiku-4-5-20251001`) — 200k context, 64k output

## Retired / deprecated

Do not use these IDs in new code or configs. They are retired on the first-party API (some remain on specific cloud platforms):

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-5`, `claude-sonnet-4-0`
- `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`
- `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

Minimum retirement commitments for the current models: Opus 5.5 not before 2027-09-22, Sonnet 5.5 not before 2027-09-28, Haiku 5.5 not before 2027-10-07, Fable 5.2 not before 2027-11-09. See the model-deprecations page for the full schedule.

## Tokenizer note

Opus 4.7 and later (including all 5.x models) use a newer tokenizer: 1M tokens is roughly 555k words, versus ~750k words on earlier models. Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Long-running agentic coding / knowledge work:** `claude-opus-5-5`
- **Hardest reasoning, long-horizon agents:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full IDs (`claude-opus-5-5`) for production stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Set `effort` explicitly when you need a level other than the model's default; very high effort can exhaust the output budget on thinking.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
