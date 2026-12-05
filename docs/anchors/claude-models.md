---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-05
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Start with Opus 5.5 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.5 at higher effort still falls short. All current models support text and image input, tool use, and adaptive thinking.

## Model IDs

| Tier   | Model ID           | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|--------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2` | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-5`  | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5`| `sonnet` | 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most tasks |
| Haiku  | `claude-haiku-5-5` | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | High-volume, latency-sensitive work: classification, extraction, routing, subagent scans |

`claude-mythos-5-2` is the limited-availability counterpart of Fable 5.2, available only to organizations verified through Anthropic's verification programs (for example the Cyber Verification Program). Not for general use.

Earlier 5.x models (`claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`) remain available at their previous prices.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended model for that tier and move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used since the 4.6 generation. Use dateless IDs for stability without memorizing a dated ID. Aliases still move; use the explicit ID for reproducibility across alias promotions.

## Retirement commitments

Anthropic's earliest retirement dates for the current models: Fable 5.2 — not before 2027-11-09; Opus 5.5 — not before 2027-09-22; Sonnet 5.5 — not before 2027-09-28; Haiku 5.5 — not before 2027-10-07.

## Deprecated / retired

Do not use these IDs in new code or configs.

- `claude-opus-4-1`, `claude-opus-4-0` — retired (still on some partner clouds)
- `claude-sonnet-4-5`, `claude-sonnet-4-0` — retired (still on some partner clouds)
- `claude-haiku-4-5-20251001` — older generation (200k context, 64k output); prefer `claude-haiku-5-5`
- `claude-sonnet-4-6`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6` — previous generation, still available
- `claude-opus-4-5` — legacy (200k context)
- `claude-3-*`, `claude-2.*`, `claude-instant-1.2` — retired

## Tokenizer note

Models since Opus 4.7 use a tokenizer that produces roughly 30% more tokens for the same text than older models (1M tokens is about 555k words). Factor this into cost estimates when migrating from older models.

## Defaults

- **Most workloads and agentic coding:** `claude-opus-5-5` (or `claude-sonnet-5-5` for speed and cost)
- **Demanding reasoning / long-horizon agents:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-5`) for production stability; all IDs are pinned snapshots. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Thinking is adaptive; the manual `thinking.type: "enabled"` + `budget_tokens` mode is not accepted on later models. Steer depth with `effort`.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
