---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-20
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Start with Opus 5.5 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.5 at higher effort still falls short. Default to the latest IDs listed below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; adaptive thinking always on |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / from $0.50   | High-volume, latency-sensitive tasks: classification, extraction, routing, subagents |

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited-availability (verified organizations only) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases always point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-5`). Use them for stability without memorizing a dated ID. Aliases in Claude Code still move; for reproducibility across alias promotions, use the full ID.

## Retirement commitments (Claude API)

Anthropic commits to not retiring the current models sooner than: Fable 5.2 — 2027-11-09, Opus 5.5 — 2027-09-22, Sonnet 5.5 — 2027-09-28, Haiku 5.5 — 2027-10-07.

## Older models

Prefer the latest IDs in new code. Older models remain listed but are not defaults:

- Still available (legacy): `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001`
- Retired on the Claude API: `claude-opus-4-1` (still on Google-managed Claude and Bedrock; Bedrock retires 2027-01-08), `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-sonnet-4-5` (still on Bedrock runtime only)
- Long-retired: `claude-3-*`, `claude-3-5-*`, `claude-2.x`, `claude-instant-1.2`

## Tokenizer note

Opus 4.7 and later (including all 5.x models) use a newer tokenizer: 1M tokens is roughly 555k words, versus about 750k words on earlier models. Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-opus-5-5` (or `claude-sonnet-5-5` for speed/cost)
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`
- Pin `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` to stay on an older Opus or Sonnet via a gateway.

## Tips

- Adaptive thinking is the thinking mode on current models; manual `thinking.type: "enabled"` with `budget_tokens` is not accepted on later models. Steer depth with the `effort` parameter instead.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
- Prompt cache reads cost 10% of base input (5% on Opus 5.5/Sonnet 5.5, 2.5% on Fable 5.x); Batch API is 50% off.
