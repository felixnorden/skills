# Grilling

Interviews the user relentlessly about a plan, decision, or idea. Maps the topic as a design tree and works it in rounds: each round asks the whole frontier of questions that are currently unblocked, with a recommended answer for each.

## What it does

Treats every decision as a branch in a design tree. A question belongs to a round when its prerequisites are settled. Settled answers move the frontier outward and unblock the next round. Facts come from the environment; decisions come from the user. The session ends when the frontier is empty and the user confirms a shared understanding.

## How it is structured

```
skills/grilling/
├── SKILL.md       # the instruction file agents load
├── LICENSE        # upstream MIT license
└── evals/
    └── evals.json # trigger and output cases
```

## How to use it

Invoke the skill when stress-testing a plan, decision, or idea, or when the user uses a grill trigger phrase.

## Provenance

Vendored from `mattpocock/skills` at commit `1fffdf0c54d934d4cde43044cdf7477ec5284dfd`, path `skills/productivity/grilling/SKILL.md`.

The description is adapted to this repository's house style. The skill body stays harness neutral. Harness-specific question transport lives in the harness prompt, not in this skill.

See SKILL.md for the full agent-facing instructions.
