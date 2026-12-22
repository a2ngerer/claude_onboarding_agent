---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-22
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Fable 5.2 sits above Opus as the highest-capability generally available model. Default to the latest IDs listed below unless a project has pinned an older version for a specific reason. Every current model ID is a pinned snapshot, and all current models use adaptive thinking.

## Model IDs

| Tier   | Model ID            | Alias    | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|----------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | 1M      | 128k       | $8 / $40                  | Demanding reasoning and long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`   | `opus`   | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; recommended starting point |
| Sonnet | `claude-sonnet-5-6` | `sonnet` | 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | 1M      | 128k       | from $0.10 / $0.50        | Fast, cheap, high-volume tasks: classification, extraction, routing, subagents |

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited-availability (verified organizations only) and not recommended for general use.

Opus 5.6, Sonnet 5.6, and Haiku 5.5 default to `medium` effort on the API; Fable 5.2 defaults to `high`. Set effort explicitly to change it. Claude Code exposes this via `/effort`.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default (e.g. `opus` and `sonnet` moved to 5.6 in December 2026). On Bedrock, Google Cloud, and Foundry, aliases resolve to the session's version of that family.

## ID pinning behavior

From the 4.6 generation on, dateless model IDs (e.g. `claude-opus-5-6`) are pinned snapshots, not moving pointers. Use them for stability without memorizing a dated ID. Aliases still move; use the dateless ID if you need reproducibility across alias promotions.

## Previous generation (still available)

- `claude-fable-5-1`, `claude-fable-5` — $10 / $50
- `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`
- `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-sonnet-4-6`
- `claude-haiku-4-5-20251001` — 200k context, 64k output, $1 / $5

## Retired / deprecated

Do not use these IDs in new code or configs.

- `claude-opus-4-1` — retired on the Claude API; Bedrock retirement 2027-01-08
- `claude-opus-4-0`, `claude-sonnet-4-0` — retired (remain only on Google-managed Claude Models on Google Cloud)
- `claude-sonnet-4-5` — retired except on Amazon Bedrock (bedrock-runtime)
- `claude-3-opus-20240229`
- `claude-3-sonnet-20240229`
- `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`
- `claude-3-5-sonnet-20241022`
- `claude-3-5-haiku-20241022`
- `claude-2.1`
- `claude-2.0`
- `claude-instant-1.2`

Retirement commitments for current models (Anthropic-operated platforms): Fable 5.2 not before 2027-11-09, Opus 5.6 and Sonnet 5.6 not before 2027-12-21, Haiku 5.5 not before 2027-10-07.

## Tokenizer note

Opus 4.7 and every later model use a newer tokenizer that produces roughly 30% more tokens for the same text than pre-4.7 models. Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-6`
- **Long-running agentic coding / deep reasoning:** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs (`claude-opus-5-6`) for production stability; they are pinned snapshots. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Manual extended thinking (`thinking.type: "enabled"` + `budget_tokens`) is not accepted on later models; use adaptive thinking steered by `effort`.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
- Enterprise plans may need to enable new models in admin settings; some gateways need `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` overrides.
