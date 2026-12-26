---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-26
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Opus 5.6 is the recommended starting point for most workloads; Fable 5.2 is the highest-capability generally available tier for demanding reasoning and long-horizon agentic work. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

All current models have a 1M-token context window and 128k max output. Every ID is a pinned snapshot (dateless IDs included).

| Tier   | Model ID            | Alias    | Input / Output (per MTok) | Default effort | Typical use case |
|--------|---------------------|----------|---------------------------|----------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable`  | $8 / $40                  | high           | Demanding reasoning, long-horizon agentic work |
| Opus   | `claude-opus-5-6`   | `opus`   | $4 / $20                  | medium         | Long-running agentic coding and knowledge work; recommended default |
| Sonnet | `claude-sonnet-5-6` | `sonnet` | $2 / $10                  | medium         | Best speed/intelligence balance — most coding and general tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku`  | from $0.10 / $0.50        | medium         | Fast, cheap, high-volume tasks, classification, routing, subagents |

All four use adaptive thinking. `claude-mythos-5-2` is Fable's counterpart without dual-use safety measures; it is limited-availability (verified organizations only) and not recommended for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases point to the current recommended snapshot for that tier and move when Anthropic promotes a new default (Claude Code moved `opus`/`sonnet` to 5.6 in v2.1.354). On Enterprise plans the 5.6 models start disabled until an admin enables them; `/model claude-opus-5-5` returns to the previous Opus.

## ID pinning behavior

Since the 4.6 generation, dateless model IDs (e.g. `claude-opus-5-6`) are pinned snapshots, not moving pointers. Use them for stability; use aliases only when you want to follow promotions.

## Deprecated / retiring soon

Do not use these IDs in new code or configs.

- `claude-opus-4-1` — retired (Vertex Sept 2026; Bedrock retires 2027-01-08)
- `claude-opus-4-0`, `claude-sonnet-4-0` — retired except on Google Cloud (Google managed)
- `claude-sonnet-4-5` — retired except on Amazon Bedrock (bedrock-runtime)
- `claude-haiku-4-5-20251001` — superseded by Haiku 5.5 (200k context, 64k output)
- Legacy, still available: `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-fable-5`, `claude-fable-5-1`
- Pre-4 generations: `claude-3-*`, `claude-2.*`, `claude-instant-1.2`

Retirement commitments: Fable 5.2 not before 2027-11-09; Opus 5.6 and Sonnet 5.6 not before 2027-12-21; Haiku 5.5 not before 2027-10-07.

## Tokenizer note

Opus 4.7 and later use a tokenizer that produces roughly 30% more tokens for the same text than earlier models (1M tokens is about 555k words). Factor this into cost estimates when migrating from pre-4.7 models.

## Thinking and effort

Adaptive thinking is the mode on current models; manual `thinking.type: "enabled"` with `budget_tokens` is not accepted on later models. Steer cost and depth with the `effort` parameter instead of a token budget.

## Defaults

- **Everyday tasks and agentic coding (Claude Code default):** `claude-sonnet-5-6`
- **Most workloads / long-running agents:** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use dateless IDs in production; they are pinned snapshots.
- When migrating between models, re-run your eval suite; prompts tuned for one model may need light adjustment (e.g. 5.6 models can be overly cautious about rules — prune self-imposed constraints).
- Check data-retention requirements before adopting Opus 5.6 or Fable 5.2 under zero data retention.
