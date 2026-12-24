---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-24
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable sits above Opus as the highest-capability generally available tier. Start with Opus 5.6 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-6` | `sonnet` | 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most coding tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / from $0.50   | Fast, cheap, high-volume tasks: classification, extraction, routing, subagent scans |

All current models use adaptive thinking. `claude-mythos-5-2` is the Fable-class model without dual-use safety measures; it is limited-availability (verified organizations only) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases always point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Since the 4.6 generation, undated model IDs (e.g. `claude-opus-5-6`) are pinned snapshots, not moving pointers. Use them when you want stability without memorizing a full dated ID. Aliases still move; if you want reproducibility across alias promotions, use the undated or dated ID directly.

## Deprecated / retiring soon

Do not use these IDs in new code or configs. Check the model deprecations page for exact dates.

- `claude-opus-4-1` — retired except on Google Cloud and Bedrock (Bedrock retires 2027-01-08)
- `claude-opus-4-0`, `claude-sonnet-4-0` (Claude Opus 4 / Sonnet 4) — retired except on Google Cloud (Google managed)
- `claude-sonnet-4-5` — retired except on Bedrock (bedrock-runtime)
- Older but still listed: Fable 5 / 5.1, Opus 5 / 5.5 / 4.8 / 4.7 / 4.6 / 4.5, Sonnet 5 / 5.5 / 4.6, Haiku 4.5 (`claude-haiku-4-5-20251001`)
- `claude-3-opus-20240229`
- `claude-3-sonnet-20240229`
- `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`
- `claude-3-5-sonnet-20241022`
- `claude-3-5-haiku-20241022`
- `claude-2.1`
- `claude-2.0`
- `claude-instant-1.2`

## Tokenizer note

Fable, Mythos, and Opus 4.7+ use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-6`
- **Deep reasoning / long-running agentic work:** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use undated IDs (`claude-opus-5-6`) for production stability; they are pinned snapshots since the 4.6 generation. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
