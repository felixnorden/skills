# Brief Template

## When to load

Load at session start, before any other template. Reads the user request and the
session configuration (workspace path, search availability, whether the initial
request asked for two gates and whether it asked for an unattended run). Writes
the research brief at `<workspace>/research-brief.md` in the default workspace
`research/<topic-slug>/`.

## Procedure

1. Set the workspace directory for the session (default `research/<topic-slug>/`).
   If it already exists, choose the smallest free numeric suffix in every mode
   (`research/<topic-slug>-2/`, then `-3`, and so on); never overwrite an existing
   workspace and record the chosen path in the brief.
2. Record the run mode: `interactive` (default) or `unattended` — `unattended`
   only when the user's request explicitly asks for an unattended or
   non-interactive run. A harness that cannot ask the user is not such a request:
   without an explicit unattended request, stay in `interactive` mode.
3. Record whether a search capability is available; when it is not, record the
   search restriction.
4. State the question in one sentence and the scope as in-scope / out-of-scope.
5. Follow the gate protocol for the mode: in `unattended` mode write the brief
   immediately with `> Gate: recorded-unconfirmed — <decision taken>` and proceed;
   in interactive every-phase mode present the draft in the reply with
   `Gate: awaiting user confirmation — <decision sought>`, stop, and after the
   user confirms write the file with `> Gate: user-confirmed — <decision taken>`;
   in interactive two-gate mode keep the draft in the reply, load the Plan
   template to draft the plan from it, and present both at the combined first
   gate before writing either file.
6. Return the inline summary below.

## Artifact schema

# Research Brief: <topic>
> Gate: <user-confirmed|recorded-unconfirmed> — <decision taken>
## Question
## Scope
## Run mode               (interactive | unattended; default interactive)
## Workspace              (chosen path)
## Search restriction      (only when no search capability exists)
## Assumptions

## Gate

Present the question and scope. The decision asked of the user is confirmation
of the question and scope. In `interactive` every-phase mode, present
`Gate: awaiting user confirmation — <decision sought>` and stop at this gate;
after confirmation write the file with
`Gate: user-confirmed — <decision taken>`. In two-gate mode the brief and plan
share the combined first gate and both files are written with
`Gate: user-confirmed — <decision taken>` after that confirmation. Only when
the request explicitly asks for an unattended or non-interactive run, write the
file immediately with `Gate: recorded-unconfirmed — <decision taken>` and
proceed. A harness that cannot ask the user is not an unattended request;
without an explicit unattended request, stay in `interactive` mode and stop at
this gate. A revision means re-framing the question and rewriting the brief.

## Inline return summary

{artifact path, question, scope, workspace, search status, Run mode, gate line
with decision and confirmation state or `Gate: awaiting user confirmation —
<decision sought>` while pending — compact, no body copy}
