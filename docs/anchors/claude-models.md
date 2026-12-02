---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-02
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current generation as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5. Default to Opus 5.5 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.5 evals at higher effort still fall short. Pin older versions only for a specific reason.

## Model IDs

| Tier   | Model ID           | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|--------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2` | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; adaptive thinking always on |
| Opus   | `claude-opus-5-5`  | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-5`| `sonnet` | 1M      | 128k       | $2 / $10                  | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5` | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | High-volume, latency-sensitive tasks, classification, routing, subagents |

Haiku 5.5 is priced by prompt length: prompts over 100k tokens cost $0.50 / $2.50. Cache reads cost 0.05x base input on Opus 5.5 and Sonnet 5.5, 0.025x on Fable 5.2, and 0.1x on other models.

`claude-mythos-5-2` is the Fable-class model without dual-use safety measures. It is limited-availability (verified organizations only) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default. Some third-party platforms map aliases differently (for example, the `sonnet` alias on Amazon Bedrock may remain on an older version).

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used since the 4.6 generation. Use the dateless ID for stability; use aliases only when you want to follow promotions.

## Thinking and effort

Current models use adaptive thinking (extended thinking with `budget_tokens` is not accepted on later models). Default effort: `high` for Fable 5.2 and Sonnet 5.5, `medium` for Opus 5.5 and Haiku 5.5. Set effort explicitly to change it; `max` effort can burn the whole token budget on reasoning.

## Previous generation / deprecated

Do not use these IDs in new code or configs.

- `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5` — superseded by the 5.2/5.5 releases
- `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5` — legacy, still available
- `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` — legacy, still available
- `claude-sonnet-4-5` — retired on the Claude API (still on Amazon Bedrock `bedrock-runtime`)
- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-0` — retired (remain only on some cloud platforms)
- `claude-3-*`, `claude-2.*`, `claude-instant-1.2` — retired/legacy

Retirement commitments for current models: Fable 5.2 not before 2027-11-09, Opus 5.5 not before 2027-09-22, Sonnet 5.5 not before 2027-09-28, Haiku 5.5 not before 2027-10-07.

## Tokenizer note

Claude 4.7 and later models use a newer tokenizer that produces roughly 30% more tokens for the same text than Sonnet 4.6 and earlier. Factor this into cost estimates when migrating from older models.

## Defaults

- **Most workloads and agentic coding:** `claude-opus-5-5`
- **Everyday balanced tasks:** `claude-sonnet-5-5`
- **Hardest reasoning / long-horizon agents:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-5`) for production stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Fast mode (up to 2.5x output speed at premium pricing) is available for Fable 5.2 and Opus 5.5.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
