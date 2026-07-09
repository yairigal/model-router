# model-router

A Claude Code **skill** that makes the expensive main model (Opus) delegate work to the
cheapest capable model instead of doing everything itself — saving tokens without losing quality.

## What it does

Opus 4.8 is the priciest model in the Claude Code lineup. Most tasks — mechanical edits,
searches, boilerplate, contained refactors — don't need it. This skill installs an **always-on
routing policy**: before any actionable unit of work, the main thread scores the task and
delegates it to the right tier via the `Agent` tool's `model` parameter.

| Tier | Model | Handles |
|------|-------|---------|
| Mechanical | `haiku` (Haiku 4.5) | renames, formatting, grep/locate, boilerplate, mechanical single-file edits |
| Bounded logic | `sonnet` (Sonnet 5) | single-file features, refactors, test writing, contained parsing |
| Hard thinking | `opus` (Opus 4.8, itself) | architecture, planning, ambiguous/cross-cutting/risky work |

Opus always keeps final judgment, planning, and integration — it hands off the labor, not the decisions.

It's **skill-only** (no hooks, no `settings.json` changes): just instructions with a routing
rubric, a "don't delegate when" guard, red-flag list, and rationalization table so the policy
survives long sessions.

## Install

Copy (or symlink) the `model-router/` folder into your personal skills directory:

**Windows (PowerShell)**
```powershell
Copy-Item -Recurse model-router "$env:USERPROFILE\.claude\skills\model-router"
```

**macOS / Linux**
```bash
cp -r model-router ~/.claude/skills/model-router
# or symlink to keep it in sync with this repo:
ln -s "$(pwd)/model-router" ~/.claude/skills/model-router
```

Restart Claude Code (or start a new session). The skill loads by description and applies
automatically when you start actionable work.

## How delegation works

The skill drives the built-in `Agent` tool:

```
Agent(
  subagent_type: "general-purpose",  // or "Explore" for read-only search
  model: "haiku",                     // "haiku" | "sonnet" | "opus"
  run_in_background: false,
  description: "short label",
  prompt: "self-contained task — subagents start with no conversation context"
)
```

## Repo layout

```
model-router-skill/
├── README.md
├── LICENSE
└── model-router/
    └── SKILL.md      # the skill itself
```

## Notes / limitations

- **Skill-only enforcement.** A skill is guidance, not a hard gate — the model can still drift
  deep into a long session. The rubric + red-flag table are written to resist that, but if you
  want hard enforcement you'd add a `UserPromptSubmit` hook that re-injects the policy each turn.
- Delegation only saves tokens when the delegated work is **chunky enough** to offset the
  spawn + prompt + result-ingest overhead. The skill's "Do NOT delegate when" section keeps tiny
  tasks inline for exactly this reason.
- Model names (`haiku`/`sonnet`/`opus`) are the `Agent` tool's `model` enum values, current as of
  the Claude Opus 4.8 / Sonnet 5 / Haiku 4.5 generation.

## License

MIT — see [LICENSE](LICENSE).
