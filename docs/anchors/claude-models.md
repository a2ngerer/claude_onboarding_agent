---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-11
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current generation as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. Start with Opus 5.5 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work. All current models have a 1M-token context window and 128k max output.

## Model IDs

| Tier   | Model ID            | Alias (`model:`) | Input / Output (per MTok) | Default effort | Typical use case |
|--------|---------------------|------------------|---------------------------|----------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | $8 / $40   | high   | Maximum capability, long-horizon agentic work |
| Opus   | `claude-opus-5-5`   | `opus`   | $4 / $20   | medium | Long-running agentic coding and knowledge work |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | $2 / $10   | high   | Best speed/intelligence balance; most coding tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | $0.10 / $0.50 (prompts >100k tokens: $0.50 / $2.50) | medium | Classification, extraction, routing, cheap subagents |

Every model ID is a pinned snapshot (dateless IDs included). Thinking is adaptive; manual extended thinking (`budget_tokens`) is not accepted on later models. Earlier 5.x models still listed: Fable 5.1 / 5 ($10 / $50), Opus 5 ($5 / $25), Sonnet 5 ($2 / $10). `claude-mythos-5-2` (also 5.1, 5) matches Fable but is limited-availability via Anthropic's verification programs (e.g. Cyber Verification Program); not for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases resolve to the current recommended model for that tier and move when Anthropic promotes a new default.

## Retirement commitments

Not sooner than: Fable 5.2 — 2027-11-09; Opus 5.5 — 2027-09-22; Sonnet 5.5 — 2027-09-28; Haiku 5.5 — 2027-10-07.

## Legacy / retired

Do not use these in new code or configs.

- Retired on Anthropic's API: `claude-opus-4-0`, `claude-opus-4-1`, `claude-sonnet-4-0`, `claude-sonnet-4-5`
- Legacy, still listed: `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` (200k context, 64k output)
- Older generations: `claude-3-*`, `claude-2.x`, `claude-instant-1.2`

## Tokenizer note

Claude 4.7 and later models use a tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from 4.6 and earlier.

## Pricing notes

- Batch API is 50% off input and output.
- Cache reads cost 0.1x base input on most models; 0.05x on Opus 5.5 / Sonnet 5.5; 0.025x on Fable 5.2 / 5.1.
- Fast mode (up to 2.5x output speed, premium price) is available for Fable 5.2 and Opus 5.5.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5` or `claude-opus-5-5`
- **Hard reasoning / long-horizon agents:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-5`) for production stability; they are pinned snapshots. Aliases move.
- When migrating between models, re-run your eval suite; prompts tuned for one family may need light adjustment. `/claude-api migrate` helps in Claude Code.
- Claude Code may fall back automatically on safeguard-flagged messages (e.g. Fable 5.2 to Fable 5.1, Opus 5.5 to Opus 5).
