---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-15
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current generation as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. Anthropic suggests starting with Opus 5.5 for most workloads, and moving to Fable 5.2 for demanding reasoning and long-horizon agentic work or when Opus 5.5 at higher effort still falls short. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Hardest reasoning, long-horizon agentic work; adaptive thinking always on |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | $0.10 / $0.50 (≤100k prompt); $0.50 / $2.50 above | High-volume, latency-sensitive work: classification, extraction, routing, subagent scans |

`claude-mythos-5-2` has the same pricing as Fable 5.2 but is limited-availability: only organizations verified through Anthropic's verification programs (e.g. Cyber Verification Program) can use it. Not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude API model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-5`). Use them for stability; only aliases move.

## API behavior notes

- Adaptive thinking is the thinking mode on current models; manual `thinking.type: "enabled"` with `budget_tokens` is not accepted on later models. Steer depth with `effort`.
- `temperature`, `top_p`, and `top_k` are removed in API version `2026-10-21` (400 error). Omit them and steer with prompting.

## Older models still available

Active, no retirement scheduled before the date shown: `claude-fable-5-1` (2027-09-01), `claude-fable-5` (2027-06-09), `claude-opus-5` (2027-07-24), `claude-opus-4-8` (2027-05-28), `claude-opus-4-7` (2027-04-16), `claude-opus-4-6` (2027-02-05), `claude-sonnet-5` (2027-06-30), `claude-sonnet-4-6` (2027-02-17), `claude-haiku-4-5-20251001`.

## Deprecated / retired

Do not use these IDs in new code or configs.

- `claude-opus-4-5-20251101` (and `claude-opus-4-5`) — deprecated 2026-11-23, **retires 2027-01-22**; migrate to `claude-opus-5-5`
- `claude-sonnet-4-5-20250929` — retired 2026-11-30; use `claude-sonnet-5-5`
- `claude-opus-4-1-20250805` — retired 2026-08-05
- `claude-opus-4-20250514`, `claude-sonnet-4-20250514` — retired 2026-06-15
- `claude-mythos-preview` — deprecated 2026-06-09
- All 3.x, 2.x, and 1.x models (`claude-3-*`, `claude-2.*`, `claude-instant-*`) — retired

Some retired models remain on partner platforms (Bedrock, Google-managed Vertex), which set their own dates.

## Tokenizer note

Claude 4.7 and later models use a tokenizer that produces roughly 30% more tokens for the same text than Sonnet 4.6 and earlier. Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5` (or `claude-opus-5-5` for long-running agentic work)
- **Deep reasoning / agentic planning:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-5`) for production stability; they are pinned snapshots. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Prompt-cache reads are cheaper on the newest models (0.025x base input on Fable 5.2, 0.05x on Opus 5.5 and Sonnet 5.5, 0.1x elsewhere); Batch API is 50% off.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
