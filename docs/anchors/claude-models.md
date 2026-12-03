---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-03
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current family as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. Start with Opus 5.5 for most demanding workloads; use Fable 5.2 when Opus 5.5 at higher effort still falls short. Default to the IDs below unless a project has pinned an older version.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | Fast, cheap, high-volume tasks, classification, routing, subagents |

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited-availability (Cyber Verification Program) and not for general use.

All current models use adaptive thinking; manual `thinking.type: "enabled"` with `budget_tokens` is not accepted on later models. Anthropic-operated retirement is not sooner than 2027-09-22 (Opus 5.5), 2027-09-28 (Sonnet 5.5), 2027-10-07 (Haiku 5.5), 2027-11-09 (Fable 5.2).

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier. On some cloud platforms they lag (e.g. `sonnet` on Amazon Bedrock stayed at Sonnet 4.5 per the Claude Code changelog), so pin full IDs there.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on. Aliases are the only moving pointers; use the full ID when you need reproducibility.

## Older / retired models

Do not use these IDs in new code or configs.

- Previous generation, still available: `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5` (200k), `claude-haiku-4-5-20251001` (200k)
- Retired on the Claude API: `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-5`, `claude-sonnet-4-0` (some remain on Bedrock or Google Cloud; check model-deprecations)
- Long retired: all `claude-3-*`, `claude-3-5-*`, `claude-2.*`, `claude-instant-1.2`

## Tokenizer note

Models from Opus 4.7 onward share a newer tokenizer that produces roughly 30% more tokens for the same text than earlier models (1M tokens is about 555k words). Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Long-running agentic coding / knowledge work:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full IDs for production stability; aliases move when defaults are promoted.
- Batch API requests are 50% off; prompt-cache reads cost a fraction of base input price.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
