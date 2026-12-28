---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-28
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable 5.2 sits above Opus as the highest-capability generally available model. Default to the latest IDs below unless a project has pinned an older version for a specific reason. All current models use adaptive thinking.

## Model IDs

| Tier   | Model ID              | Alias   | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|-----------------------|---------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`    | `fable` | 1M      | 128k       | $8 / $40                  | Demanding reasoning and long-horizon agentic work |
| Opus   | `claude-opus-5-6`     | `opus`  | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; recommended starting point |
| Sonnet | `claude-sonnet-5-6`   | `sonnet`| 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most tasks |
| Haiku  | `claude-haiku-5-5`    | `haiku` | 1M      | 128k       | from $0.10 / $0.50        | High-volume, latency-sensitive work: classification, extraction, routing, subagent scans |

`claude-mythos-5-2` is the Fable-tier model without dual-use safety measures. It is limited availability (verified organizations only) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases always point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Since the 4.6 generation, dateless model IDs (e.g. `claude-opus-5-6`) are pinned snapshots, not moving pointers. Use them when you want stability without memorizing a full dated ID. Aliases still move; if you want reproducibility across alias promotions, use the undated or dated ID directly.

## Deprecated / retiring soon

Do not use these IDs in new code or configs.

- `claude-opus-4-1` — retired (still on Bedrock until 2027-01-08)
- `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-sonnet-4-5` — retired on the Claude API
- `claude-haiku-4-5-20251001` — legacy (200k context, 64k output); prefer `claude-haiku-5-5`
- `claude-sonnet-4-6`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5` — legacy, still available
- Earlier previous-generation models: `claude-3-*`, `claude-2.*`, `claude-instant-1.2`

Current retirement floors: Fable 5.2 not before 2027-11-09; Opus 5.6 and Sonnet 5.6 not before 2027-12-21; Haiku 5.5 not before 2027-10-07.

## Tokenizer note

Opus 4.7 and every later model (including the whole 5.x family) use a tokenizer that produces roughly 30% more tokens for the same text than pre-4.7 models. Factor this into cost estimates when migrating from older models.

## Defaults

- **Most workloads and agentic coding:** `claude-opus-5-6` (Claude Code default Opus)
- **Balanced everyday tasks:** `claude-sonnet-5-6` (Claude Code default Sonnet)
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- All current IDs are pinned snapshots; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- On Bedrock, Google Cloud, and Microsoft Foundry, `model: opus|sonnet|haiku` resolves to the session's version of that family.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
