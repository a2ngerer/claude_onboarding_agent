---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-21
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current generation as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. Fable sits above Opus as the highest-capability tier. Default to the latest IDs below unless a project has pinned an older version for a specific reason. All current models use adaptive thinking and a 1M context window.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | $0.10 / $0.50 (prompts ≤100k; $0.50 / $2.50 above) | Fast, cheap, high-volume tasks and subagents |

`claude-mythos-5-2` is the Fable-class model without dual-use safeguards. It is limited-availability (Cyber Verification Program) and not for general use. Anthropic commits to not retiring the 5.5 models before Sept–Nov 2027.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used since the 4.6 generation (e.g. `claude-opus-5-5`). Aliases still move; use the explicit ID for reproducibility across alias promotions.

## Older / retired models

Do not use these in new code or configs.

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-sonnet-4-5` — retired on the Claude API (some remain on Bedrock / Google Cloud, which set their own dates)
- Still available but superseded: `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001`
- Long retired: all `claude-3-*`, `claude-2.*`, `claude-instant-1.2`

## Tokenizer note

Claude 4.7 and later (including all 5.x models) use a tokenizer that produces roughly 30% more tokens for the same text than Sonnet 4.6 and earlier. Factor this into cost estimates when migrating.

## Defaults

- **Most workloads and agentic coding:** `claude-opus-5-5` (Claude Code also offers `claude-sonnet-5-5` as the balanced option)
- **Hardest reasoning / long-horizon agents:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Prefer explicit IDs in production for stability; aliases move when defaults are promoted.
- Cache reads are cheap on 5.x (0.025x–0.05x of input price on Fable/Opus/Sonnet 5.5) — structure prompts for caching.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
