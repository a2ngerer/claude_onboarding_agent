---
name: claude-models
description: Current Claude model IDs, aliases, context limits, and recommended defaults
last_updated: 2026-12-25
sources:
  - https://docs.claude.com/en/docs/about-claude/models
  - https://docs.claude.com/en/docs/about-claude/pricing
version: 3
---

## Latest family

Claude 5.x is the current family as of `last_updated`. Start with Opus 5.6 for most workloads; use Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.6 at higher effort still falls short. Default to the latest IDs below unless a project has pinned an older version for a specific reason.

## Model IDs

| Tier   | Model ID            | Alias   | Context | Max output | Input / Output (per MTok) | Typical use case |
|--------|---------------------|---------|---------|------------|---------------------------|------------------|
| Fable  | `claude-fable-5-2`  | `fable` | 1M      | 128k       | $8 / $40                  | Demanding reasoning, long-horizon agentic work; default effort `high` |
| Opus   | `claude-opus-5-6`   | `opus`  | 1M      | 128k       | $4 / $20                  | Long-running agentic coding and knowledge work; default effort `medium` |
| Sonnet | `claude-sonnet-5-6` | `sonnet`| 1M      | 128k       | $2 / $10                  | Balanced default — speed plus intelligence for most coding tasks |
| Haiku  | `claude-haiku-5-5`  | `haiku` | 1M      | 128k       | from $0.10 / $0.50        | Fast, cheap, high-volume tasks (classification, extraction, routing) and subagents |

All current models use adaptive thinking. `claude-mythos-5-2` is the limited-availability sibling of Fable 5.2 (verified organizations only, e.g. Cyber Verification Program) and is not for general use.

## Aliases

The `model:` field accepts short aliases (`fable`, `opus`, `sonnet`, `haiku`) plus `inherit` (take the parent agent's model). Aliases always point to the current recommended snapshot for that tier — they move when Anthropic promotes a new default (Claude Code moved `opus`/`sonnet` to 5.6 on 2026-12-21). Use `/model claude-opus-5-5` to pin the previous Opus.

## ID pinning behavior

Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on. On the Claude API, the "alias" for a dateless model is the same string. Only Claude Code's short aliases (`opus`, `sonnet`, …) move. For reproducibility across alias promotions, use the full ID.

## Retired / legacy

Do not use these IDs in new code or configs.

- Retired on Anthropic's platforms (may linger on partner clouds): `claude-opus-4-0`, `claude-sonnet-4-0`, `claude-opus-4-1`, `claude-sonnet-4-5`
- Previous generation, still available: `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-fable-5-1`, `claude-fable-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`
- `claude-haiku-4-5-20251001` — 200k context / 64k output; superseded by Haiku 5.5
- Older generations (`claude-3-*`, `claude-2.*`, `claude-instant-1.2`) are gone

Retirement commitments (not sooner than): Fable 5.2 — 2027-11-09; Opus 5.6 and Sonnet 5.6 — 2027-12-21; Haiku 5.5 — 2027-10-07.

## Tokenizer note

Opus 4.7 and later (including all 5.x models) use a newer tokenizer: 1M tokens is roughly 555k words, versus about 750k on earlier models. Factor this into cost estimates when migrating from older models.

## Defaults

- **Everyday tasks and agentic coding:** `claude-sonnet-5-6`
- **Deep reasoning / agentic planning:** `claude-opus-5-6`
- **Maximum capability:** `claude-fable-5-2`
- **Fast / cheap subagent scans:** `claude-haiku-5-5`

## Tips

- Use full IDs for production stability; every ID is a pinned snapshot. Short aliases (`opus`, `sonnet`, etc.) move when defaults are promoted.
- Batch API requests are 50% off; prompt-cache reads cost 10% of base input (5% on Opus 5.x/Sonnet 5.x, 2.5% on Fable 5.x).
- When migrating between models, re-run your eval suite; prompts tuned for one model family may need light adjustment. After a Claude Code default-model change, re-check `/effort` and `/autocompact` settings.
