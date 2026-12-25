# Evaluation Template

## When to load

Load after the Evidence gate (or after the skipped Evidence gate in two-gate
mode). Reads the evidence ledger. Writes the source evaluation at
`<workspace>/source-evaluation.md`. It does not rewrite the evidence ledger.

## Procedure

1. Read the evidence ledger.
2. List each source with its role under the source-role hierarchy.
3. Decide which sources stand.
4. For each conflict, the rules are applied in order: prefer the more authoritative
   source; when authority is comparable, prefer the more recent source; when
   the conflict still cannot be settled, report both and flag it
   `conflict unresolved`.
5. Follow the gate protocol: in `unattended` mode or when the gate is skipped
   in two-gate mode write immediately with
   `> Gate: recorded-unconfirmed — <decision taken>`; in interactive
   every-phase mode present the draft in the reply with `Gate: awaiting user
   confirmation — <decision sought>`, stop, and after confirmation write it with
   `> Gate: user-confirmed — <decision taken>`.
6. Return the inline summary.

## Artifact schema

# Source Evaluation: <topic>
> Gate: <user-confirmed|recorded-unconfirmed> — <decision taken>
## Sources              (standing, with role)
## Conflicts            (`E-<n>` record identifiers; rule applied, or `conflict unresolved`)

## Gate

Present which sources stand and which conflicts remain. In `interactive`
every-phase mode, stop at this gate; after confirmation
write `Gate: user-confirmed — <decision taken>`. In two-gate mode this gate is
skipped: write immediately with `Gate: recorded-unconfirmed — <decision taken>`.
Only in `unattended` mode record the decision immediately and write
`Gate: recorded-unconfirmed — <decision taken>` in the same way. Revision means
re-deciding a source or a conflict.

## Inline return summary

{standing sources with roles, conflicts with `E-<n>` record identifiers and the
rule applied or `conflict unresolved`, gate line with decision and confirmation
state or `Gate: awaiting user confirmation — <decision sought>` while pending —
compact}
