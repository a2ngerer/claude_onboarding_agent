---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-07
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current family as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5. The Fable tier sits above Opus as the highest-capability generally available model. Default to the latest IDs listed below unless a project has pinned an older version for a specific reason. All current models support text and image input, tool use, and adaptive thinking.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning and long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | High-volume, latency-sensitive tasks: classification, extraction, routing, subagents |

`claude-mythos-5-2` (and earlier Mythos 5 / 5.1) is the Fable-class model without dual-use safety measures. Access is limited to organizations verified through Anthropic's verification programs (e.g. the Cyber Verification Program); not for general use.

Earlier 5.x models remain listed: Fable 5.1 and Fable 5 ($10 / $50), Opus 5 ($5 / $25), Sonnet 5 ($2 / $10).

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-5`). Use them for stability without memorizing a dated ID. Only the short aliases in Claude Code move; for reproducibility across alias promotions, use the full ID.

## Retirement and legacy

Anthropic commits to keeping the current models available until at least: Fable 5.2 — 2027-11-09, Opus 5.5 — 2027-09-22, Sonnet 5.5 — 2027-09-28, Haiku 5.5 — 2027-10-07.

Do not use these IDs in new code or configs:

- Retired on the Claude API: `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-5`, `claude-sonnet-4-0` (some remain on partner platforms such as Bedrock or Google Cloud)
- Legacy, still available: `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` (200k context, 64k output)
- Older generations: `claude-3-*`, `claude-2.*`, `claude-instant-1.2`

Check https://platform.claude.com/docs/en/about-claude/model-deprecations for exact dates.

## Tokenizer note

Opus 4.7 and every later model, including the 5.x family, use a newer tokenizer that produces roughly 30% more tokens for the same text than earlier models (1M tokens is about 555k words). Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding (Claude Code default):** `claude-sonnet-5-5`
- **Long-running agentic coding / deep reasoning:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full undated IDs (`claude-opus-5-5`) for production stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Thinking is adaptive on current models; steer it with the `effort` setting rather than manual `budget_tokens`, which is not accepted on later models.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
