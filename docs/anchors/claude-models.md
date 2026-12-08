---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-08
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current family as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. All have a 1M context window, 128k max output, and adaptive thinking. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning and long-horizon agentic work |
| Opus   | `claude-opus-5-5`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; recommended starting point |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | 1M      | 128k       | $2 / $10                  | Balanced default: best mix of speed and intelligence |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | High-volume, latency-sensitive tasks: classification, extraction, routing, subagents |

`claude-mythos-5-2` is the Fable-class model without dual-use safety measures. It is limited-availability (verification programs only) and not recommended for general use. Earlier 5.x IDs (`claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`) remain listed but are superseded.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases always point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default.

## ID pinning behavior

Since the 4.6 generation, undated model IDs (e.g. `claude-opus-5-5`) are pinned snapshots, not moving pointers. Use them when you want stability without memorizing a full dated ID. Aliases still move; if you want reproducibility across alias promotions, use the undated or dated ID directly.

## Deprecated / retiring soon

Do not use these IDs in new code or configs.

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-0` — retired on the Claude API
- `claude-sonnet-4-5` — retired except on Amazon Bedrock (bedrock-runtime)
- `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` — legacy, still available
- Claude 3.x, 2.x, and Instant IDs — long deprecated

Minimum retirement commitments (Claude API): Fable 5.2 not before 2027-11-09, Opus 5.5 not before 2027-09-22, Sonnet 5.5 not before 2027-09-28, Haiku 5.5 not before 2027-10-07.

## Tokenizer note

Models from Opus 4.7 onward use a newer tokenizer: 1M tokens is roughly 555k words, versus about 750k on older models. Factor this into cost estimates when migrating from older models.

## Defaults

- **Recommended starting point / long-running agentic coding:** `claude-opus-5-5`
- **Everyday tasks and balanced speed (Claude Code default tier):** `claude-sonnet-5-5`
- **Demanding reasoning, long-horizon agents:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Every current model ID is a pinned snapshot; aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Thinking is adaptive and steered by `effort`; manual extended thinking (`budget_tokens`) is not accepted on later models.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
