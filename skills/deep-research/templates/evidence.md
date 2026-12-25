# Evidence Template

## When to load

Load after the Plan gate is confirmed. Reads the research plan and the brief's
`Run mode`. Writes the evidence ledger at `<workspace>/evidence-ledger.md`.
In two-gate mode this gate is skipped: write the ledger with
`> Gate: recorded-unconfirmed — <decision taken>` and proceed.

## Procedure

1. Read the research plan and work its sub-questions in work-package rounds.
2. Where a subagent capability exists, brief each work package with: objective,
   sub-question or claim served, source rule, exact evidence and gap format,
   workspace write location, task boundaries. A return is a condensed summary:
   what was found, what was not found, where the records are.
3. Where no subagent capability exists, do the same work packages inline.
4. Workers write fragments only to the locations the brief names; the main agent
   assigns `E-<n>` and `G-<n>` and consolidates the fragments into the ledger at
   the gate (no worker writes the shared ledger).
5. Without a search capability, work the user-supplied or local material and
   record every unsearched area as a gap with reason `not searched`.
6. Repeat work packages until the tier's stop rules hold.
7. Verification batches all failed records into its one permitted send-back per
   session: revise each failed record in place, keeping its `E-<n>` identifier,
   then re-confirm the gate (`recorded-unconfirmed` in unattended mode or when
   the gate is skipped in two-gate mode).
8. Present or write the ledger under the gate protocol: interactive every-phase
   drafts stay in the reply until confirmation; unattended and skipped gates
   write immediately with `Gate: recorded-unconfirmed`; after every-phase
   confirmation write with `Gate: user-confirmed`.

## Artifact schema

# Evidence Ledger: <topic>
> Gate: <user-confirmed|recorded-unconfirmed> — <decision taken>
## Source notes
## Evidence records
- id: `E-<n>` · source: <…> · locator: <web/URL reference + access date, or local document + page/section, no access date> · excerpt: <verbatim> · uncertainty: <state>
## Gap records
- `G-<n>` · area: <…> · reason: <not searched | not found after search | verification failed>

Uncertainty states: `answered`, `not found after search`, `not applicable`,
`proxy used`, `inferred`, `conflict unresolved`.

## Gate

Present coverage and gaps. The decision asked of the user is `continue` or
`stop`. In `interactive` every-phase mode, present
`Gate: awaiting user confirmation — <decision sought>` and stop at this gate;
after confirmation write the file with `Gate: user-confirmed — <decision taken>`.
In two-gate mode this gate is skipped: write immediately with
`Gate: recorded-unconfirmed — <decision taken>` and proceed. In `unattended`
mode write immediately with `Gate: recorded-unconfirmed — <decision taken>`.
Revision means another work-package round or a corrected record. On re-entry
after Verification sends one batched set of failed records back (permitted once
per session), revise each record in place keeping its `E-<n>` and re-confirm
the gate (record `recorded-unconfirmed` where unattended or skipped).

## Inline return summary

{coverage, each `E-<n>` record with locator, uncertainty state and verbatim
excerpt, each `G-<n>` gap with its reason, gate line with decision and
confirmation state or `Gate: awaiting user confirmation — <decision sought>`
while pending — compact}
