---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-16
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable 5.2 sits above Opus as the highest-capability generally available model. Start with Opus 5.5 for most workloads; move to Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.5 at higher effort still falls short. Pin to older IDs only for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias   | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|---------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable` | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-5`   | `opus`  | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet`| 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance; default effort `high` |
| Haiku  | `claude-haiku-5-5`  | `haiku` | 1M      | 128k       | from $0.10 / $0.50        | High-volume, latency-sensitive tasks: classification, extraction, routing, subagent scans |

Haiku 5.5 is priced by prompt length: prompts over 100k tokens cost $0.50 / $2.50. All other 4.6+ models bill the full 1M window at the standard rate. Thinking is adaptive on all current models. Earlier 5.x models (`claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`) remain available.

`claude-mythos-5-2` (and Mythos 5.1 / 5) is the Fable counterpart without dual-use safety measures. It is limited-availability, gated behind Anthropic's Cyber Verification Program, and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). In Claude Code, aliases resolve to the current recommended model for that tier and move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude API model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-5`). Only the Claude Code aliases above move. For reproducibility across alias promotions, use the full ID.

## Retirement

Do not use retired IDs in new code or configs.

- `claude-opus-4-1`, `claude-opus-4-0` (Opus 4), `claude-sonnet-4-0` (Sonnet 4), `claude-sonnet-4-5` — retired on the Claude API (some partner clouds still serve them).
- Legacy but still listed: `claude-opus-4-5`, `claude-opus-4-6`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` (200k context, 64k output, $1 / $5).
- Older 3.x, 2.x, and instant IDs (`claude-3-*`, `claude-2.*`, `claude-instant-1.2`) are long retired.

Current commitments: Fable 5.2 not retired before 2027-11-09, Opus 5.5 before 2027-09-22, Sonnet 5.5 before 2027-09-28, Haiku 5.5 before 2027-10-07.

## Tokenizer note

Claude 4.7 and later models use a newer tokenizer that produces roughly 30% more tokens for the same text than Sonnet 4.6 and earlier. Factor this into cost estimates when migrating from older models. Cache reads cost 0.1x base input on most models, but 0.05x on Opus 5.5 / Sonnet 5.5 and 0.025x on Fable 5.2.

## Defaults

- **Everyday agentic coding and most workloads:** `claude-opus-5-5` (or `claude-sonnet-5-5` when speed and cost matter more)
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full model IDs for production stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
- Extended thinking (`budget_tokens`) is not accepted on the latest models; use adaptive thinking and the `effort` parameter instead.
