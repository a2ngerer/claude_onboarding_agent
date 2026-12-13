---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-13
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable 5.2 sits above Opus as the highest-capability generally available model. Default to the latest IDs listed below unless a project has pinned an older version for a specific reason. All current models have a 1M context window, 128k max output, and adaptive thinking.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning and long-horizon agentic work |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; recommended starting point |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | High-volume, latency-sensitive tasks: classification, extraction, routing, subagent scans |

Haiku 5.5 is priced by prompt length: prompts over 100k tokens cost $0.50 / $2.50. Prompt-cache reads cost 0.025x base input on Fable 5.2, 0.05x on Opus 5.5 and Sonnet 5.5, and 0.1x on most other models.

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited availability (Cyber Verification Program) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on. Use them for stability; aliases still move. Retirement commitments: Fable 5.2 not before 2027-11-09, Opus 5.5 not before 2027-09-22, Sonnet 5.5 not before 2027-09-28, Haiku 5.5 not before 2027-10-07.

## Previous generation and legacy

Still available, but prefer the 5.5 / 5.2 IDs for new work:

- `claude-fable-5-1`, `claude-fable-5` ($10 / $50)
- `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6` ($5 / $25); `claude-opus-4-5` (200k context)
- `claude-sonnet-5` ($2 / $10), `claude-sonnet-4-6` ($3 / $15)
- `claude-haiku-4-5-20251001` (200k context, $1 / $5)

## Retired (first-party API)

Do not use these IDs in new code or configs: `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-5`, `claude-sonnet-4-0` are retired on the Claude API (some remain on partner clouds). Older families (`claude-3-*`, `claude-2.*`, `claude-instant-1.2`) are also unavailable for new work.

## Tokenizer note

Claude 4.7 and later models (including all 5.x) use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from 4.6 or earlier.

## Defaults

- **Starting point for most workloads and agentic planning:** `claude-opus-5-5`
- **Everyday coding, speed-sensitive work:** `claude-sonnet-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-5`) for production stability; they are pinned snapshots. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Fable 5.2 and Opus 5.5 automatically fall back to Fable 5.1 / Opus 5 when safeguards flag a message as cryptanalysis (Claude Code 2.1.345).
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
