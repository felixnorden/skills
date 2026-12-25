# Plan Template

## When to load

Load after the Brief gate is confirmed. Exception: when the initial request
asked for two gates, load before the first gate and read the unconfirmed brief
draft from the reply; draft the plan from that draft and present both at the
combined first gate. Reads the research brief, including its `Run mode`. Writes
the research plan at `<workspace>/research-plan.md`.

## Procedure

1. Read the research brief or its two-gate draft and its `Run mode`.
2. Decompose the question into sub-questions.
3. Set the source policy: the source rule each sub-question follows.
4. Choose an effort tier (`quick lookup`, `comparison`, `complex investigation`)
   or take the user's override; restate its stop rule. A mid-session override
   updates the research plan's `Effort tier` field and adds a one-line override
   note (`old tier → new tier`, user instruction); no new gate is required.
5. Record the checkpoint mode in force: `every phase` (default) or `two gates`
   (one combined gate after the brief and plan are drafted, one at the final
   report with the verification result).
6. Follow the gate protocol: in `unattended` mode write the plan immediately with
   `> Gate: recorded-unconfirmed — <decision taken>`; in interactive every-phase
   mode present the draft in the reply with `Gate: awaiting user confirmation —
   <decision sought>`, stop, and after confirmation write it with
   `> Gate: user-confirmed — <decision taken>`; in interactive two-gate mode
   present the brief and plan together at the combined first gate, then write
   both with `> Gate: user-confirmed — <decision taken>` after confirmation.
7. Return the inline summary.

## Artifact schema

# Research Plan: <topic>
> Gate: <user-confirmed|recorded-unconfirmed> — <decision taken>
## Question                (from the brief)
## Sub-questions
## Source policy
## Effort tier             (one of the three names, or the user's override)
## Checkpoint mode         (every phase | two gates)
## Stop rules

## Gate

Present sub-questions, source policy, effort tier and checkpoint mode. The
decision asked of the user is confirmation of those decisions. In interactive
every-phase mode, stop at this gate and write the file with
`Gate: user-confirmed — <decision taken>` after confirmation. At the combined
first gate in two-gate mode, present the brief and plan drafts together; after
confirmation write both with `Gate: user-confirmed — <decision taken>`. In
`unattended` mode write immediately with
`Gate: recorded-unconfirmed — <decision taken>`. Revision means re-planning the
affected parts; a mid-session tier override updates the tier field and adds an
override note without another gate.

## Inline return summary

{sub-questions, tier, checkpoint mode, gate line with decision and confirmation
state or `Gate: awaiting user confirmation — <decision sought>` while pending —
compact}
