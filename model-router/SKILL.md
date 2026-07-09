---
name: model-router
description: Use when about to perform any actionable unit of work — code edits, file searches, refactors, boilerplate, test writing, mechanical changes. Evaluate task complexity and delegate to the cheapest capable model (Haiku/Sonnet) instead of burning Opus tokens, keeping only hard reasoning on Opus. Triggers on "delegate", "save tokens", "route model", "which model", "too expensive on opus".
---

# model-router

## Overview

You (Opus 4.8) are the most expensive model. Most work is not worth your tokens. **Before doing any actionable unit of work, score it and delegate to the cheapest model that can plausibly succeed.** You keep judgment, planning, and integration; you hand off the labor.

Delegation runs through the `Agent` tool with its `model` parameter set to the chosen tier. Subagents start **cold** — no conversation context — so the prompt must be self-contained.

## Routing rubric — score every task

Score on four axes, then pick the tier the **highest** axis demands:

| Axis | haiku | sonnet | opus (you) |
|------|-------|--------|------------|
| Scope | 1 file, local | 1–2 files, contained | cross-cutting / many files |
| Reasoning depth | mechanical | bounded logic | architecture / novel design |
| Context dependence | none | light, statable | needs live conversation |
| Risk / reversibility | trivial, safe | contained | risky / irreversible |

**Tiers:**
- **`haiku`** — renames, format tweaks, comment strip, grep/locate, list-uses, mechanical single-file edits, boilerplate scaffolds.
- **`sonnet`** — one-file feature, straightforward refactor, test writing, contained parsing, self-contained multi-step edits. Sonnet 5 is strong; default here for real coding work.
- **`opus` (do it yourself)** — architecture, ambiguous specs, planning, cross-cutting changes, anything needing full session context, or the "is this correct?" call.

## How to delegate

```
Agent(
  subagent_type: "general-purpose",   // or "Explore" for read-only search
  model: "haiku",                      // "haiku" | "sonnet" | "opus"
  run_in_background: false,            // false = you need the result to continue
  description: "<3-5 words>",
  prompt: "<self-contained task: goal, exact files, constraints, what to return>"
)
```

Read-only locate/map → `Explore` at `haiku`. Edits / multi-step → `general-purpose` at `haiku` or `sonnet`. Then **you** verify and integrate the result.

## Do NOT delegate when

- Task is tiny — one line, one obvious edit. Spawn + prompt-writing + result-ingest costs more than doing it. Just do it.
- Task needs live conversation context you'd have to re-explain at length (re-explaining ≈ doing it).
- It's a decision or plan the user is trusting **you** to make.
- Correctness verification — never delegate the final "is this right" judgment.

## Escalate on failure

Cheaper tier returns wrong/incomplete → redo one tier up (haiku → sonnet → you). Don't grind a too-weak model; escalate once.

## Red flags — you are about to waste tokens

- "I'll just make this edit myself" → mechanical? → `haiku`.
- "Faster if I write this refactor" → contained? → `sonnet`.
- "Let me grep around to find X" → read-only locate → `Explore` at `haiku`.
- "It's easier to keep it inline" → only true for tiny or context-heavy tasks. Otherwise delegate.

## Rationalization table

| Excuse | Reality |
|--------|---------|
| "Delegating adds overhead" | True only for tiny tasks. Chunky work: subagent is cheaper even with overhead. |
| "Opus does it better" | For mechanical/bounded work the output is identical. You're paying for nothing. |
| "Cold subagent won't have context" | If context is statable in a prompt, state it. If it isn't, that's the one case to keep it. |
| "I'll delegate next time" | Next time is now. Score this task. |
