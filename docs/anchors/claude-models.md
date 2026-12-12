---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-12
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable 5.2 sits above Opus as the highest-capability generally available model. Start with Opus 5.5 for most workloads; step up to Fable 5.2 when evals on Opus 5.5 at higher effort still fall short. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias   | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|---------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable` | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-5`   | `opus`  | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet`| 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance; most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku` | 1M      | 128k       | $0.10 / $0.50 (prompts ≤100k; $0.50 / $2.50 above) | Fast, cheap, high-volume tasks: classification, extraction, routing, subagents |

All four use adaptive thinking, have a Jun 2026 knowledge cutoff, and are retirement-protected until at least Sep–Nov 2027. Claude Mythos 5.2 is the Fable-class model without dual-use safeguards; it is limited-availability (Cyber Verification Program) and not for general use. Prior generation still available: Fable 5.1, Fable 5, Opus 5, Sonnet 5, Opus 4.8.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases resolve to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on (e.g. `claude-opus-5-5`). Only the short aliases move. For reproducibility across alias promotions, use the full ID.

## Deprecated / retiring

Do not use these IDs in new code or configs.

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-sonnet-4-5` — retired on the Claude API (may remain on some cloud platforms)
- `claude-opus-4-5`, `claude-opus-4-6`, `claude-opus-4-7`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` — legacy, still available; migrate when convenient
- `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`
- `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

See the model-deprecations page for exact dates.

## Tokenizer note

Claude 4.7 and later (including all 5.x models) use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from 4.6 or earlier. Cache reads are discounted more steeply on 5.x (0.025x base input on Fable 5.2, 0.05x on Opus 5.5 / Sonnet 5.5, vs 0.1x elsewhere).

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Hard reasoning / most agentic workloads:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full IDs in production for stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Set `effort` explicitly when you need a level other than the model's default.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
