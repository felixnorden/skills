---
name: deep-research
description: Runs a staged deep research session that turns a question into a workspace of a research brief, a research plan, an evidence ledger, a cited report and a verification record. Use when a question needs multi-source research with citations, a comparison or literature review, or a researched answer that traces every claim to a source, or when the user mentions deep research, an evidence ledger, or source evaluation. Not for code changes.
---

# Deep Research

A staged, gated research session. The workspace is the session's memory; the
main agent's context holds only the plan, the decisions and the gate exchanges.
Load only the template for the current phase.

## Lifecycle

| Phase | Purpose | Artifact | Default gate | Template |
| --- | --- | --- | --- | --- |
| Brief | Question framing | research brief (`research-brief.md`) | User confirms question and scope | [templates/brief.md](templates/brief.md) |
| Plan | Sub-questions, source policy, effort tier, checkpoint mode | research plan (`research-plan.md`) | User confirms sub-questions, policy and effort | [templates/plan.md](templates/plan.md) |
| Evidence | Iterative search and evidence collection | evidence ledger (`evidence-ledger.md`) | User reviews coverage and gaps; continue or stop | [templates/evidence.md](templates/evidence.md) |
| Evaluation | Source evaluation and conflict resolution | source evaluation (`source-evaluation.md`) | User confirms which sources stand and which conflicts remain | [templates/evaluation.md](templates/evaluation.md) |
| Synthesis and report | Synthesis into the cited report | cited report (`cited-report.md`) | User reviews the report | [templates/report.md](templates/report.md) |
| Verification | Verification pass | verification record (`verification-record.md`) | User receives the verified result | [templates/verification.md](templates/verification.md) |

## Workspace and gate header

The workspace is a configurable session directory; the default is
`research/<topic-slug>/` under the current working directory, set at session
start. If it already exists, choose the smallest free numeric suffix in every
mode (`research/<topic-slug>-2/`, then `-3`, and so on), never overwrite an
existing workspace, and record the chosen path in the brief. Each phase reads
its inputs from the workspace and writes its artifact there. Every artifact
opens with its H1 title, immediately followed by one gate header:
`> Gate: user-confirmed — <decision taken>` or
`> Gate: recorded-unconfirmed — <decision taken>`.

In interactive mode, present the draft in the reply with
`Gate: awaiting user confirmation — <decision sought>` and write the file only
after the user confirms; the file then carries
`> Gate: user-confirmed — <decision taken>`. Unattended gates and skipped gates
in two-gate mode write immediately, carrying
`> Gate: recorded-unconfirmed — <decision taken>`.

## Checkpoints and run mode

By default every phase ends at a human gate. When the initial request asks for
two gates, draft the brief and then the plan in the reply before any gate and
present both at one combined first gate; after that confirmation write both
files with `Gate: user-confirmed — <decision taken>`. Evidence and Evaluation
are skipped gates and write `Gate: recorded-unconfirmed — <decision taken>`.
At the final gate present the cited report and verification result together;
after confirmation rewrite the report header to
`Gate: user-confirmed — <decision taken>` and write the verification record
with `Gate: user-confirmed — <decision taken>`. The research plan records the
mode in force.

The research brief records `Run mode: interactive | unattended`, default
`interactive`. Unattended is allowed only when the user's request explicitly asks
for an unattended or non-interactive run. A harness that cannot ask the user is
not such a request: without an explicit unattended request, stay in interactive
mode, present the pending gate in the reply and stop. In interactive mode the
session stops at each gate and waits for confirmation. Unattended mode
dominates checkpoint mode: all six artifacts carry
`Gate: recorded-unconfirmed — <decision taken>` and the session proceeds.
`recorded-unconfirmed` means any decision taken without per-gate user
confirmation, whether unattended or skipped in two-gate mode. The final answer
lists every gate recorded as unconfirmed.

## Delegation

Delegation is a capability, not a tool. Where the harness can run workers, the
main agent briefs bounded work packages: objective, sub-question or claim served,
source rule, exact evidence and gap format, workspace write location, task boundaries.
A worker returns a condensed summary — what was found, what was not found, where
the records are — never a transcript. Where no such capability exists, the main
agent does the same work packages inline. Workers never decide; they write
fragments to the locations the brief names, and the main agent consolidates them
into the ledger at the gate.

## Evidence floor

Every substantive claim carries an evidence record: stable `id` (`E-<n>`), which
stays unchanged when a record is revised, verbatim `excerpt`, `locator` (a web or
URL reference with its access date, or a local document with its page or section
and no access date), `uncertainty` state, and `source`. Where evidence is missing,
a gap record (`G-<n>`) with a reason replaces the claim; `not searched` is
distinct from `not found after search`, and `verification failed` is appended only
when a claim fails verification a second time. Conflict rules apply in order:
prefer the more authoritative source; when authority is comparable, prefer the
more recent source; when the conflict still cannot be settled, report both and
mark `conflict unresolved`. A mid-session tier override updates the research
plan's tier and adds an override note with no new gate.

## Inline returns and final answer

Every template's inline return summary carries the facts the output assertions
grade: the gate line with decision and confirmation state, or
`Gate: awaiting user confirmation — <decision sought>` while pending, record IDs
(`E-<n>`) / gap IDs (`G-<n>`) where relevant, and the verification result
(verified, failed or corrected traces). Assertions depend only on the captured
final reply.

The final answer restates all six workspace artifacts' gate header lines with
their decisions and confirmation states, every `G-<n>` gap record with its
reason, and the verification outcome for each cited claim with its `E-<n>`
identifier, its evidence record's verbatim excerpt, locator and uncertainty
state. The Verification gate checks the assembled final answer against this
contract before finishing.

## Verification loop

Verification may send failed records back to Evidence once per session in total,
batching all failed records from its pass into that single send-back. On re-entry
Evidence revises each failed record in place, keeping its `E-<n>` identifier, and
the Evidence gate re-confirms the revised record (`recorded-unconfirmed` where
unattended or where the gate is skipped). A second verification failure is not
retried: append a new `G-<n>` gap with reason `verification failed`, remove the
claim's supported status and list it in the report's Gaps, record an explicit
open question in the verification record, and list it in the final answer. The
session finishes instead of looping.

## No search

Without a search capability the session still runs: work user-supplied or local
material, record every unsearched area as a `not searched` gap, and state what
was not searched in the report.

## References

| Reference | Read on demand |
| --- | --- |
| Evidence contract | [references/evidence-contract.md](references/evidence-contract.md) |
| Effort and stop rules | [references/effort-and-stop-rules.md](references/effort-and-stop-rules.md) |

The full definitions live in these two leaves; the templates restate only the
minimum.
