---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-09
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current family as of `last_updated`. Fable 5.2 is the highest-capability generally available model; start with Opus 5.5 for most workloads and move to Fable 5.2 when evals at higher effort still fall short. All current models have a 1M context window, 128k max output, and adaptive thinking.

## Model IDs

| Tier   | Model ID            | Alias    | Input / Output (per MTok) | Default effort | Typical use case |
|--------|---------------------|----------|---------------------------|----------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | $8 / $40                  | high           | Demanding reasoning, long-horizon agentic work |
| Opus   | `claude-opus-5-5`   | `opus`   | $4 / $20                  | medium         | Long-running agentic coding and knowledge work |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | $2 / $10                  | high           | Best speed/intelligence balance — most coding tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | from $0.10 / $0.50        | medium         | High-volume, latency-sensitive tasks, subagent scans |

`claude-mythos-5-2` is Fable's counterpart without dual-use safety measures. It is limited-availability (verified organizations only) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on. Use the dateless ID for stability; use aliases only if you want to follow promotions.

## Retired / legacy

Do not use these IDs in new code or configs.

- Retired on the Claude API: `claude-opus-4-0`, `claude-opus-4-1`, `claude-sonnet-4-0`, `claude-sonnet-4-5` (some remain on partner clouds)
- Previous generation, still available: `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001`
- Long gone: `claude-3-*`, `claude-2.*`, `claude-instant-1.2`

Current models are committed available not sooner than: Opus 5.5 2027-09-22, Sonnet 5.5 2027-09-28, Haiku 5.5 2027-10-07, Fable 5.2 2027-11-09.

## Tokenizer note

Opus 4.7 and later models use a newer tokenizer that produces roughly 30% more tokens for the same text than earlier models (1M tokens ≈ 555k words). Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Most workloads / long-running agentic coding:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-5`) for production stability; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Manual extended thinking (`budget_tokens`) is not accepted on newer models; use adaptive thinking and the `effort` parameter.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
