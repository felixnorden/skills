# Verification Template

## When to load

Load after the Report gate (or after the preliminary report in two-gate mode).
Reads the cited report, the evidence ledger and the cited sources. Writes the
verification record at `<workspace>/verification-record.md`. Closes the session;
no separate closeout artifact.

## Procedure

1. List every cited claim and resolve its citation to its record (`E-<n>`).
2. Re-read the cited source: use delegated independent re-reads where a subagent
   capability exists, inline otherwise. In a no-search session check only material
   that exists.
3. State whether the trace claim → record → source holds (`verified` or `failed`),
   checking the record's excerpt and uncertainty state.
4. When one or more records fail, finish the pass, then batch all failed records
   into the one send-back to the Evidence phase permitted per session. On re-entry
   Evidence revises each in place, keeping its `E-<n>` identifier, and the
   Evidence gate re-confirms the revised records.
5. A second verification failure is not retried: append a new `G-<n>` gap record
   with reason `verification failed` to the ledger (append-only; never rewrite
   existing records), remove the claim's supported status and list it under the
   report's Gaps, record the open question here, and list it in the final answer.
   The session finishes instead of looping.
6. Corrections applied to the report are listed here; existing ledger records are
   not rewritten and verification adds no new claims.
7. Follow the gate protocol: in `unattended` mode write the record immediately
   with `> Gate: recorded-unconfirmed — <decision taken>`; in interactive
   every-phase mode present the draft in the reply with `Gate: awaiting user
   confirmation — <decision sought>`, stop, and after confirmation write it with
   `> Gate: user-confirmed — <decision taken>`; in two-gate mode present the
   cited report and verification result together at the final combined gate,
   after confirmation write this record with `> Gate: user-confirmed — <decision
   taken>` and rewrite the report header to `> Gate: user-confirmed — <decision
   taken>`. Return the inline summary.
8. After the gate is confirmed and the verification record is written (or
   immediately after recording the gate in unattended mode), assemble the final
   answer under the router's final-answer contract: restate all six workspace
   artifacts' gate header lines with decision and confirmation state, every
   `G-<n>` gap record with its reason, and the verification outcome for each
   cited claim with its `E-<n>` identifier, its evidence record's verbatim
   excerpt, locator and uncertainty state. Check the assembled final answer
   against that contract before finishing.

## Artifact schema

# Verification Record: <topic>
> Gate: <user-confirmed|recorded-unconfirmed> — <decision taken>
## Traces
- claim · record `E-<n>` · trace: verified | failed · correction: <if any>
## Unresolved trace failures
## Open questions          (second verification failures, recorded unresolved)
## Gates recorded unconfirmed

## Gate

The user receives the verified result. In interactive every-phase mode, stop at
this gate and write the record with
`Gate: user-confirmed — <decision taken>` after confirmation. In two-gate mode
this is the final combined gate with the report: after confirmation write this
record with `Gate: user-confirmed — <decision taken>` and rewrite the report's
header to `Gate: user-confirmed — <decision taken>`. Only in `unattended` mode
write immediately with `Gate: recorded-unconfirmed — <decision taken>`. Revision
means correcting the record or the claim and re-verifying. The final answer
restates all six gate lines, every `G-<n>` gap with its reason, each cited
claim's verification outcome, its evidence record's verbatim excerpt, locator
and uncertainty state, and any second verification failure as an open question.

## Inline return summary

{verified, failed and corrected traces with claim and `E-<n>` record identifiers,
open questions, gaps with `G-<n>` and reason, all six gate lines with decision
and confirmation state or `Gate: awaiting user confirmation — <decision sought>`
while pending — compact}
