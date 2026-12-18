---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-18
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.5 is the current generation as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5. The Fable tier sits above Opus as the highest-capability generally available model. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

All current models share a 1M-token context window and 128k max output. Every model ID is a pinned snapshot; the API alias row repeats the ID.

| Tier   | Model ID            | Alias    | Input / Output (per MTok) | Default effort | Typical use case |
|--------|---------------------|----------|---------------------------|----------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | $8 / $40                  | high           | Demanding reasoning, long-horizon agentic work, adaptive thinking |
| Opus   | `claude-opus-5-5`   | `opus`   | $4 / $20                  | medium         | Long-running agentic coding and knowledge work; start here for most workloads |
| Sonnet | `claude-sonnet-5-5` | `sonnet` | $2 / $10                  | high           | Balanced default — speed and intelligence |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | $0.10 / $0.50 (≤100k prompt); $0.50 / $2.50 above | medium | High-volume, latency-sensitive tasks: classification, extraction, routing, subagents |

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited-availability (Cyber Verification Program) and not for general use.

Earlier generations remain listed: Fable 5.1 / 5 ($10 / $50), Opus 5 / 4.8 / 4.7 / 4.6 ($5 / $25), Sonnet 5 ($2 / $10), Sonnet 4.6 ($3 / $15), Haiku 4.5 ($1 / $5, 200k context, 64k output).

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended model for that tier and move when Anthropic promotes a new default. In Claude Code, `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` pin an alias to an older model.

## ID pinning behavior

Since the 4.6 generation, undated model IDs (e.g. `claude-opus-5-5`) are pinned snapshots, not moving pointers. Use them for stability without memorizing a dated ID. Only aliases move.

## Retirement and legacy

- Current models are committed through at least: Opus 5.5 — 2027-09-22; Sonnet 5.5 — 2027-09-28; Haiku 5.5 — 2027-10-07; Fable 5.2 — 2027-11-09.
- Retired on the Claude API (may remain on partner clouds): `claude-opus-4-0`, `claude-opus-4-1`, `claude-sonnet-4-0`, `claude-sonnet-4-5`. Do not use them in new code or configs.
- Legacy but listed: Opus 4.5–4.8, Opus 5, Sonnet 4.6, Haiku 4.5.
- Long gone — never use: `claude-3-*`, `claude-2.*`, `claude-instant-1.2`.

## Tokenizer note

Claude 4.7 and later models use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from Sonnet 4.6 or earlier.

## Pricing modifiers

- Batch API: 50% off input and output (not combinable with fast mode).
- Prompt-cache reads: 0.1x base input on most models; 0.05x on Opus 5.5 and Sonnet 5.5; 0.025x on Fable 5.2 / 5.1.
- Fast mode (up to 2.5x output speed, premium price): Fable 5.2 ($16 / $80) and Opus 5.5 ($8 / $40).
- US-only inference (`inference_geo: "us"`): 1.1x on all token prices (4.6 and later).

## Defaults

- **Start here for most workloads / agentic coding:** `claude-opus-5-5`
- **Balanced everyday tasks:** `claude-sonnet-5-5`
- **Hardest reasoning, long-horizon agents:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use undated IDs for production stability; aliases (`opus`, `sonnet`, etc.) move on promotion.
- Extended thinking (`budget_tokens`) is not accepted on newer models; use adaptive thinking steered by `effort`.
- When migrating between models, re-run your eval suite; prompts tuned for one family may need light adjustment.
