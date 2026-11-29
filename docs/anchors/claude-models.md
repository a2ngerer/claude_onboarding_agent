---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-11-29
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable 5.2 sits above Opus as the highest-capability generally available model. Default to the latest IDs below unless a project has pinned an older version for a specific reason. All current models support text and image input, adaptive thinking, and tool use.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning and long-horizon agentic work; defaults to high effort |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; recommended starting point for most workloads |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — everyday coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / $0.50¹       | High-volume, latency-sensitive tasks: classification, extraction, routing, subagent scans |

¹ Haiku 5.5 prompts over 100k tokens are billed at $0.50 / $2.50. Other current models bill the full 1M window at the standard rate.

`claude-mythos-5-2` has the same pricing as Fable 5.2 but is limited-availability (Cyber Verification Program); not recommended for general use. Earlier 5.x releases (`claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`) remain available.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier and move when Anthropic promotes a new default; on some cloud platforms an alias can resolve to a different generation (for example `sonnet` on Bedrock Mantle maps to Sonnet 5).

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used since the 4.6 generation. Use the full ID when you need reproducibility across alias promotions.

## Deprecated / retired

Do not use these IDs in new code or configs.

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-0` — retired on the Claude API (may remain on some cloud platforms)
- Legacy but still available: `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-sonnet-4-5`, `claude-haiku-4-5-20251001`
- Older generations: `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`, `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`, `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

Current models are guaranteed available no sooner than: Opus 5.5 — 2027-09-22; Sonnet 5.5 — 2027-09-28; Haiku 5.5 — 2027-10-07; Fable 5.2 — 2027-11-09.

## Tokenizer note

Claude 4.7 and later models use a tokenizer that produces roughly 30% more tokens for the same text than 4.6 and earlier. Factor this into cost estimates when migrating from older models.

## Caching and fast mode

Cache reads cost 0.1x base input on most models, 0.05x on Opus 5.5 / Sonnet 5.5, and 0.025x on Fable 5.2. Batch API is 50% off. Fast mode (up to 2.5x output speed, premium price) is available for Fable 5.2 and Opus 5.5.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Long-running agentic coding / deep reasoning:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Pin full IDs in production; use aliases (`opus`, `sonnet`, etc.) when you want to follow promotions.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment. Max-effort runs on 5.x models can exhaust the output budget — leave headroom.
