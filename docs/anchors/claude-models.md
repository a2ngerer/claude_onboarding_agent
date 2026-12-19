---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-19
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`: Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5. Fable sits above Opus as the highest-capability generally available tier. Start with Opus 5.5 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.5 at higher effort still falls short. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias   | Context | Max output | Input / Output (per MTok) | Default effort | Typical use case |
|--------|---------------------|---------|---------|------------|---------------------------|----------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable` | 1M      | 128k       | $8 / $40                  | high           | Maximum capability, long-horizon agentic work |
| Opus   | `claude-opus-5-5`   | `opus`  | 1M      | 128k       | $4 / $20                  | medium         | Long-running agentic coding, knowledge work, deep analysis |
| Sonnet | `claude-sonnet-5-5` | `sonnet`| 1M      | 128k       | $2 / $10                  | high           | Balanced default for most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku` | 1M      | 128k       | from $0.10 / from $0.50   | medium         | Fast, cheap, high-volume tasks and subagents |

All current models use adaptive thinking (always on for Fable and Opus). Every model ID is a pinned snapshot. Earlier 5.x IDs (`claude-fable-5-1`, `claude-fable-5`, `claude-opus-5`, `claude-sonnet-5`) remain available but are superseded.

`claude-mythos-5-2` (and earlier Mythos 5.x) is the same line as Fable without dual-use safety measures. It is limited availability, restricted to organizations verified through Anthropic's Cyber Verification Program, and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default. Behind a gateway, pin an older Opus or Sonnet with `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL`.

## ID pinning behavior

Since the 4.6 generation, undated model IDs (e.g. `claude-opus-5-5`) are pinned snapshots, not moving pointers. Use them when you want stability without memorizing a full dated ID. Aliases still move; for reproducibility across alias promotions, use the undated ID directly.

## Retirement and legacy

Do not use these IDs in new code or configs.

- Retired on the Claude API: `claude-opus-4-0`, `claude-opus-4-1`, `claude-sonnet-4-0`, `claude-sonnet-4-5`. Some persist on partner clouds — Opus 4.1 retires on Bedrock 2027-01-08 (already retired on Vertex).
- Legacy, still available: `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` (200k context, 64k output).
- Long retired: all `claude-3-*`, `claude-3-5-*`, `claude-2.*`, `claude-instant-1.2`.

Anthropic's minimum retirement commitments for current models: Opus 5.5 not before 2027-09-22, Sonnet 5.5 not before 2027-09-28, Haiku 5.5 not before 2027-10-07, Fable 5.2 not before 2027-11-09.

## Tokenizer note

The tokenizer introduced with Opus 4.7 (used by all current models) yields roughly 30% more tokens for the same text than earlier models: 1M tokens is about 555k words. Factor this into cost estimates when migrating from pre-4.7 models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-5`
- **Deep reasoning / long-running agentic planning:** `claude-opus-5-5`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use undated IDs (`claude-opus-5-5`) for production stability. Aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Claude Code may fall back automatically (e.g. Fable 5.2 to 5.1, Opus 5.5 to Opus 5) when safeguards flag a request as cryptanalysis; Anthropic's usage policy restricts that work.
- Extended thinking (`thinking.type: "enabled"` with `budget_tokens`) is not accepted on later models — use adaptive thinking steered by `effort`.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
