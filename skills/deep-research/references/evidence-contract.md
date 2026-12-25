# Evidence Contract

<!-- Canonical definitions. Restated only in minimum form elsewhere. This leaf
     links nowhere; the router is the only route here. -->

## Evidence records

- Identity: `E-<n>`, assigned in the ledger (`id`). A record keeps its stable
  `E-<n>` identifier across revisions: re-entry updates the existing record and
  its fields without renumbering or creating a replacement identifier.
- Minimum fields: `id`, `source`, `locator`, `excerpt`, `uncertainty`.
- `excerpt` is verbatim, never paraphrased.
- `locator`: for a web or URL source, the reference with its access date; for a
  local document, the document with its page or section and no access date.

## Uncertainty states

`answered` · `not found after search` · `not applicable` · `proxy used` · `inferred` · `conflict unresolved`

## Gap records

- Identity: `G-<n>`; fields `id`, `area`, `reason`.
- `not searched` means no search ran; it is not `not found after search`, which means a search ran and returned nothing.
- `verification failed` is appended only when the same record fails verification a second time. Append a new `G-<n>` without rewriting existing ledger records.

## Source-role hierarchy

Ordered: earlier roles outrank later ones. Global for the session; the research plan may override the ordering per sub-question.

1. `primary` — the record issued by the body that owns the fact (statute, filing, dataset, official report); may support whatever it states or measures directly.
2. `expert synthesis` — a peer-reviewed study, systematic review or textbook; may support attributed findings and stated conclusions, never override a `primary` record about its own facts.
3. `secondary report` — independent reporting or commentary that cites its sources; may support attributed statements only; its cited source is pursued for any substantive claim.
4. `unattributed` — marketing, SEO content or unsourced aggregation; may support only that the claim was made there, never a substantive claim.

## Conflict resolution

The rules are applied in order:

1. prefer the more authoritative source
2. when authority is comparable, prefer the more recent source
3. when the conflict still cannot be settled, report both and flag the conflict as `conflict unresolved`

## Citation contract

- Every substantive claim cites the identifier of its evidence record alongside the source.
- A claim with no record is restated as a gap record, never invented or softened into prose.
- Verification resolves every cited record identifier to a record and checks the excerpt supports the claim.
