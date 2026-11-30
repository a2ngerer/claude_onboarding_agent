---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-11-30
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current generation as of `last_updated` (Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5). Fable sits above Opus as the highest-capability generally available tier. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; start here for most workloads |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — everyday coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | Fast, cheap, high-volume tasks, classification, routing, subagent scans |

Haiku 5.5 is priced by prompt length: prompts over 100k tokens cost $0.50 / $2.50. All 5.5 models use adaptive thinking; default effort is `high` for Fable and Sonnet, `medium` for Opus and Haiku.

`claude-mythos-5-2` (and earlier Mythos 5.x) is the Fable-class model without dual-use safeguards. Limited availability via Anthropic's verification programs; not for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases follow the recommended model per tier and move when Anthropic promotes a new default. On some platforms (e.g. Bedrock) an alias may resolve to an older generation; check the platform's model list.

## ID pinning behavior

Every Claude API model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-5`). Aliases are the only moving pointers. Use the ID directly for reproducibility.

## Previous generation (still available)

- `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5` ($2 / $10)
- `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6` (1M context)
- `claude-opus-4-5`, `claude-sonnet-4-5`, `claude-haiku-4-5-20251001` (200k context, 64k output)

## Retired / deprecated

Do not use these IDs in new code or configs.

- `claude-sonnet-4-0`, `claude-opus-4-0`, `claude-opus-4-1` — retired on the Claude API (may remain on some cloud partners)
- `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`
- `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

Retirement commitments for the 5.5 models: not sooner than Sep–Nov 2027 (see the deprecations page).

## Tokenizer note

Claude 4.7 and later (including all 5.x) use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from 4.6 or earlier.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Hard reasoning / long-running agentic work:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Prompt cache reads are cheaper on 5.5 models (0.025x base on Fable 5.2, 0.05x on Opus/Sonnet 5.5, 0.1x elsewhere); the Batch API is 50% off.
- Use undated IDs for production stability; use aliases when you want to follow promotions.
- When migrating between models, re-run your eval suite; prompts tuned for one family may need light adjustment.
