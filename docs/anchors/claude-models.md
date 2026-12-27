---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-27
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable sits above Opus as the highest-capability generally available tier. Default to the latest IDs listed below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; recommended starting point for most workloads |
| Sonnet | `claude-sonnet-5-6` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | $0.10 / $0.50 (prompts ≤100k); $0.50 / $2.50 above | High-volume, latency-sensitive tasks (classification, extraction, routing) and subagents |

`claude-mythos-5-2` is the limited-availability sibling of Fable 5.2 (verified organizations only, via Anthropic's Cyber Verification Program). It is not recommended for general use.

All current models use adaptive thinking. Setting `temperature`, `top_p`, or `top_k` returns a 400 error on API version `2026-10-21` and later — omit them.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default. To pin, use `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` or a full model ID.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-6`). Use them when you want stability without memorizing a dated ID. Aliases still move.

## Deprecated / retiring soon

Do not use these IDs in new code or configs.

- `claude-opus-4-5` / `claude-opus-4-5-20251101` — **retires 2027-01-22** (replace with `claude-opus-5-6` or `claude-opus-5-5`)
- `claude-haiku-4-5-20251001` — active, not retired sooner than 2026-10-15; prefer `claude-haiku-5-5`
- Retired: `claude-sonnet-4-5` (2026-11-30), `claude-opus-4-1` (2026-08-05), `claude-sonnet-4-0`, `claude-opus-4-0` (2026-06-15)
- Legacy but active: `claude-opus-4-6`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-4-6`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-fable-5`, `claude-fable-5-1`
- Retired earlier: `claude-3-7-sonnet-20250219`, `claude-3-5-haiku-20241022`, `claude-3-haiku-20240307`, `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-5-sonnet-*`, `claude-2.x`, `claude-instant-*`

## Tokenizer note

Claude 4.7 and later models use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from 4.6 or earlier.

## Defaults

- **Most workloads and agentic coding:** `claude-opus-5-6` (Anthropic's recommended starting point); `claude-sonnet-5-6` for speed and cost
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-6`) for production stability; they are pinned snapshots. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Prompt-cache reads are 0.05x base input on Opus/Sonnet 5.5+ and 0.025x on Fable 5.1+; the Batch API is 50% off.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
