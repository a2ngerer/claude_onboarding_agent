---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-23
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Anthropic recommends starting with Opus 5.6 for most workloads; Fable 5.2 sits above it for demanding reasoning and long-horizon agentic work. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID              | Alias   | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|-----------------------|---------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`    | `fable` | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`     | `opus`  | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-6`   | `sonnet`| 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most coding tasks |
| Haiku  | `claude-haiku-5-5`    | `haiku` | 1M      | 128k       | from $0.10 / $0.50 (higher above 100k-token prompts) | Fast, cheap, high-volume tasks, classification, routing, subagents |

`claude-mythos-5-2` is the Fable 5.2 counterpart without dual-use safety measures. It is limited-availability (verified organizations only) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Claude Code aliases move when Anthropic promotes a new default; for example Opus 5.5 and Sonnet 5.5 selections moved to 5.6 in Claude Code 2.1.354. To stay on an older model, set `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` or pick the full ID with `/model`.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used since the 4.6 generation. Use the full ID when you want reproducibility; aliases in Claude Code are the part that moves.

## Thinking and effort

Thinking is adaptive on all current models, steered by the `effort` parameter. Manual extended thinking (`thinking.type: "enabled"` + `budget_tokens`) is deprecated on Opus 4.6 / Sonnet 4.6 and rejected on later models.

## Deprecated / retiring soon

Do not use these IDs in new code or configs.

- `claude-opus-4-1`, `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-sonnet-4-5` — retired on the Claude API (may remain on some cloud platforms)
- `claude-opus-4-5`, `claude-opus-4-6`, `claude-opus-4-7`, `claude-opus-4-8`, `claude-sonnet-4-6`, `claude-haiku-4-5` — legacy, still available
- `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-fable-5`, `claude-fable-5-1` — superseded, still available
- `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- `claude-3-5-sonnet-20240620`, `claude-3-5-sonnet-20241022`, `claude-3-5-haiku-20241022`
- `claude-2.1`, `claude-2.0`, `claude-instant-1.2`

Earliest announced retirement for current models: Haiku 5.5 not before 2027-10-07, Fable 5.2 not before 2027-11-09, Opus 5.6 / Sonnet 5.6 not before 2027-12-21.

## Tokenizer note

Claude 4.7 and later models use a newer tokenizer that produces roughly 30% more tokens for the same text. Factor this into cost estimates when migrating from 4.6 or older.

## Cost levers

- Prompt cache reads cost 0.025x (Fable 5.2), 0.05x (Opus/Sonnet 5.5 and 5.6), or 0.1x (others) of base input price.
- Batch API is 50% off input and output.
- Fast mode (up to 2.5x output speed) costs 2x on Fable 5.2 and Opus 5.6.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-6`
- **Deep reasoning / agentic planning (Anthropic's general starting point):** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full IDs for production stability; aliases move when defaults are promoted.
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment.
