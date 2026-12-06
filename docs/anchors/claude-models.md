---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-06
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Start with Opus 5.5 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.5 at higher effort still falls short. All current models have a 1M context window, 128k max output, adaptive thinking, and a Jun 2026 knowledge cutoff.

## Model IDs

| Tier   | Model ID            | Alias   | Input / Output (per MTok) | Default effort | Typical use case |
|--------|---------------------|---------|---------------------------|----------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable` | $8 / $40                  | high           | Demanding reasoning, long-horizon agentic work |
| Opus   | `claude-opus-5-5`   | `opus`  | $4 / $20                  | medium         | Long-running agentic coding and knowledge work; recommended starting point |
| Sonnet | `claude-sonnet-5-5` | `sonnet`| $2 / $10                  | high           | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku` | from $0.10 / $0.50        | medium         | Fast, cheap, high-volume tasks: classification, extraction, routing, subagents |

Earlier 5.x IDs remain available: `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`. Claude Mythos (`5`, `5.1`, `5.2`) shares the Fable weights but is limited-availability (Cyber Verification Program) and not for general use.

Stated retirement commitments (not sooner than): Fable 5.2 — 2027-11-09, Opus 5.5 — 2027-09-22, Sonnet 5.5 — 2027-09-28, Haiku 5.5 — 2027-10-07.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used since the 4.6 generation. Use them for stability; aliases still move. If you need reproducibility across alias promotions, use the full ID.

## Thinking

Adaptive thinking is current: always on for Fable 5.2 and Opus 5.5, adaptive on Sonnet 5.5 and Haiku 5.5. Manual `thinking.type: "enabled"` with `budget_tokens` is not accepted on later models; steer depth with the `effort` parameter instead.

## Older models

Prefer the 5.x models for new work. Still listed as available: Fable 5.1/5, Opus 5, Opus 4.8/4.7/4.6 (1M context), Opus 4.5 (200k), Sonnet 5, Sonnet 4.6 (1M), Haiku 4.5 (`claude-haiku-4-5-20251001`, 200k, $1 / $5).

## Retired / do not use

Do not use these IDs in new code or configs. Check the model-deprecations page before relying on any of them.

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-5`, `claude-sonnet-4-0` — retired on the first-party API (some remain on partner clouds)
- `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`
- `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

## Tokenizer note

The current tokenizer (introduced with Opus 4.7) produces roughly 30% more tokens for the same text than earlier models: 1M tokens is about 555k words. Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Long-running agentic coding / knowledge work (recommended start):** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full IDs (`claude-opus-5-5`) for production stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Batch API requests are 50% off; prompt-cache reads cost a fraction of base input price. See the pricing page for cache-write and long-context rates.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
