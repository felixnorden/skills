# Report Template

## When to load

Load after the Evaluation gate (or after the skipped Evaluation gate in two-gate
mode). Reads the evidence ledger and the source evaluation. Writes the cited report
at `<workspace>/cited-report.md`. Does not re-litigate a conflict the
source evaluation resolved.

## Procedure

1. Read the evidence ledger and the source evaluation; take standing sources as settled.
2. Draft each substantive claim with its record identifier and source alongside:
   flat, claim-level citation, no claim tree and no section template required.
3. A claim with no record is restated as a gap record (`G-<n>`), never invented
   and never softened into uncited prose. A claim whose record failed verification
   a second time is listed under Gaps with its appended `G-<n>`.
4. State what was searched and what was not searched.
5. Follow the gate protocol: in `unattended` mode write immediately with
   `> Gate: recorded-unconfirmed — <decision taken>`; in interactive every-phase
   mode present the draft in the reply with `Gate: awaiting user confirmation —
   <decision sought>`, stop, and after confirmation write it with
   `> Gate: user-confirmed — <decision taken>`; in two-gate mode write the
   preliminary report with `> Gate: recorded-unconfirmed — <decision taken>` so
   Verification can read it, and after the final combined gate confirmation
   rewrite the header to `> Gate: user-confirmed — <decision taken>`.
6. Return the inline summary.

## Artifact schema

# Cited Report: <topic>
> Gate: <user-confirmed|recorded-unconfirmed> — <decision taken>
## Claims               (each substantive claim cites `E-<n>` and the source)
## Gaps                 (`G-<n>` records)
## What was searched / what was not searched

## Gate

Present the report. In interactive every-phase mode, stop at
this gate and write the file with `Gate: user-confirmed — <decision taken>`
after confirmation. In two-gate mode the preliminary file carries
`Gate: recorded-unconfirmed — <decision taken>` until the final combined gate
with Verification, then its header is rewritten to
`Gate: user-confirmed — <decision taken>`. In `unattended` mode write
immediately with `Gate: recorded-unconfirmed — <decision taken>`. Revision means
re-synthesising the affected claims. The report has no prose style, length target
or section template defined here.

## Inline return summary

{claims with `E-<n>` record identifiers, `G-<n>` gaps, what was not searched,
gate line with decision and confirmation state or `Gate: awaiting user
confirmation — <decision sought>` while pending — compact}
