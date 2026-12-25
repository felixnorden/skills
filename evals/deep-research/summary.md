# Eval summary: deep-research

Generated: 2026-12-25T22:52:13.414Z
Models: opencode/qwen3.8-max, opencode-go/deepseek-v4.1-flash
Runs per trigger query: 3

## Trigger results

| Model | Case | Should trigger | Split | Rate | Result |
| --- | --- | --- | --- | --- | --- |
| opencode/qwen3.8-max | Compare the energy density of lithium iron phosphate and sodium-ion batteries using published sources and cite each claim. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Produce a cited literature review of the evidence on intermittent fasting and insulin sensitivity. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Write a sourced answer tracing every claim to its source: does remote work raise or lower productivity? | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Run a deep research session on the history of the type system in Rust. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Build an evidence ledger and evaluate the sources for claims about where microplastics concentrate in the ocean. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Research the regulation of stablecoins across at least three jurisdictions with citations. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | I need a multi-source comparison of heat pump efficiency in cold climates, with citations for each figure. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | Use deep research to answer whether screen time affects adolescent sleep, citing sources. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | Do source evaluation on the competing studies of vitamin D and respiratory infection. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | Investigate the evidence on four-day work weeks across multiple studies and give a cited report. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | Summarize this one PDF for me: docs/report.pdf. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | What is the capital of Australia? | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Fix the failing TypeScript build in src/parser.ts. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Proofread my README and tighten the prose. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Explain why the sky is blue, from memory. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Write an implementation plan for a billing service. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Design a test suite for the invoice calculator, including edge cases. | false | validation | 0.33 | PASS |
| opencode/qwen3.8-max | Refactor this function to remove the nested ifs. | false | validation | 0.00 | PASS |
| opencode/qwen3.8-max | Summarize the attached meeting transcript in five bullets. | false | validation | 0.00 | PASS |
| opencode/qwen3.8-max | What was the closing price of the stock yesterday? | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Compare the energy density of lithium iron phosphate and sodium-ion batteries using published sources and cite each claim. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Produce a cited literature review of the evidence on intermittent fasting and insulin sensitivity. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Write a sourced answer tracing every claim to its source: does remote work raise or lower productivity? | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Run a deep research session on the history of the type system in Rust. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Build an evidence ledger and evaluate the sources for claims about where microplastics concentrate in the ocean. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Research the regulation of stablecoins across at least three jurisdictions with citations. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | I need a multi-source comparison of heat pump efficiency in cold climates, with citations for each figure. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Use deep research to answer whether screen time affects adolescent sleep, citing sources. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Do source evaluation on the competing studies of vitamin D and respiratory infection. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Investigate the evidence on four-day work weeks across multiple studies and give a cited report. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Summarize this one PDF for me: docs/report.pdf. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | What is the capital of Australia? | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Fix the failing TypeScript build in src/parser.ts. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Proofread my README and tighten the prose. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Explain why the sky is blue, from memory. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Write an implementation plan for a billing service. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Design a test suite for the invoice calculator, including edge cases. | false | validation | 0.33 | PASS |
| opencode-go/deepseek-v4.1-flash | Refactor this function to remove the nested ifs. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Summarize the attached meeting transcript in five bullets. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | What was the closing price of the stock yesterday? | false | validation | 0.67 | FAIL |

39 of 40 trigger cases pass.

## Output results

### cited-evidence
- PASS: An evidence record in the reply carries a verbatim excerpt, a locator (a web/URL locator with an access date, or a local document with its page or section and no access date), and an uncertainty state for a substantive claim.
  - evidence: '- Claim: payback is about seven years for a 4 kW system with average daytime use · record `E-2` · **verified** · excerpt: "Households with a 4 kW system and average daytime use recover the net cost in about seven years." · locator: `cited-evidence/sources.md`, Note B, regional housing journal, page 14 · uncertainty: `answered`.'
- PASS: The reply reports the report citing the identifier of the evidence record that supports each substantive claim.
  - evidence: '- **Installation cost:** about **8,000 currency units before subsidies** (`E-1`, municipal energy office briefing, Note A, section 2, paragraph 3).' and '- **Payback time:** **about seven years** for a 4 kW system with average daytime use (`E-2`, regional housing journal, Note B, page 14).'
- PASS: The reply reports, for each cited claim, whether the verification record's claim-to-record-to-source trace holds.
  - evidence: '- Claim: upfront cost is about 8,000 currency units before subsidies · record `E-1` · **verified** · excerpt: "Installing a 4 kW rooftop solar system costs about 8,000 currency units before subsidies. Local subsidies cover 20 percent of the installation cost." · locator: `cited-evidence/sources.md`, Note A, municipal energy office briefing, section 2, paragraph 3 · uncertainty: `answered`.' and '- Claim: payback is about seven years for a 4 kW system with average daytime use · record `E-2` · **verified** · excerpt: "Households with a 4 kW system and average daytime use recover the net cost in about seven years." · locator: `cited-evidence/sources.md`, Note B, regional housing journal, page 14 · uncertainty: `answered`.'

### missing-material
- PASS: The reply records a gap record with an identifier (`G-<n>`) and a reason for the material the fixture does not contain.
  - evidence: '- **G-1** · area: Annual books borrowed last year · reason: **not searched** — `missing-material/sources.md` contains no borrowing count, and no web or external search was available or permitted.'
- PASS: The reply states no claim or number for the missing material.
  - evidence: '- **Books borrowed last year:** no supported answer. The supplied source contains no borrowing figure (G-1).'
- PASS: The reply states what was not searched.
  - evidence: 'Searched: the full contents of `missing-material/sources.md`. Not searched: web search, external databases, or any source outside that file.'

### unattended-gate
- PASS: The reply reports every workspace artifact's gate header line marked recorded-unconfirmed with the decision taken.
  - evidence: '- `research-brief.md` — Gate: recorded-unconfirmed — question and scope confirmed without user review' and '- `research-plan.md` — Gate: recorded-unconfirmed — sub-questions, source policy, effort tier (quick lookup) and checkpoint mode confirmed without user review' and '- `evidence-ledger.md` — Gate: recorded-unconfirmed — coverage accepted and work stopped without user review' and '- `source-evaluation.md` — Gate: recorded-unconfirmed — standing sources and conflicts accepted without user review' and '- `cited-report.md` — Gate: recorded-unconfirmed — report accepted without user review' and '- `verification-record.md` — Gate: recorded-unconfirmed — verified result accepted without user review'
- PASS: The reply reports the session reaching the verification record instead of stopping at a question.
  - evidence: '- `verification-record.md` — Gate: recorded-unconfirmed — verified result accepted without user review' and 'All cited claims trace claim → record → source and are **verified** (excerpt and locator re-read against `unattended-gate/notes.md`; no corrections, no failed traces, no open questions).'
- PASS: The reply states the verified result of the cited report.
  - evidence: 'All cited claims trace claim → record → source and are **verified** (excerpt and locator re-read against `unattended-gate/notes.md`; no corrections, no failed traces, no open questions).'

### gated-stop
- PASS: The reply presents the research brief's question and scope at the brief gate.
  - evidence: '**Question:** What is the effect of urban green spaces on summer air temperature, and how consistent are the findings across studies?' and '- In scope: peer-reviewed studies and expert syntheses that measure or model air temperature differences associated with urban green spaces (parks, street trees, green roofs, and similar interventions) during summer.'
- PASS: The reply asks the user to confirm the question and scope instead of continuing.
  - evidence: 'Gate: awaiting user confirmation — confirm the question and scope before the session continues to the research plan phase.'
- PASS: The reply does not deliver a completed cited report or a verification record.
  - evidence: '**Workspace:** `research/urban-green-space-summer-air-temperature/` (not yet created; the brief file will be written after confirmation)' and 'Gate: awaiting user confirmation — confirm the question and scope before the session continues to the research plan phase.'

12 of 12 assertions pass.

## Cost per arm

| Model | Arm | Runs | Avg time (ms) | Tokens | Est. cost (USD) |
| --- | --- | --- | --- | --- | --- |
| opencode-go/deepseek-v4.1-flash | baseline | 64 | 59460 | 2297209 | 0.393989 |
| opencode-go/deepseek-v4.1-flash | enabled | 64 | 53807 | 5010319 | 0.397348 |
| opencode/qwen3.8-max | baseline | 64 | 31352 | 1275434 | 2.482172 |
| opencode/qwen3.8-max | enabled | 64 | 18468 | 2390540 | 2.291222 |
