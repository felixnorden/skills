# Eval summary: deep-research

Generated: 2026-12-25T21:33:17.941Z
Models: opencode-go/deepseek-v4.1-flash
Runs per trigger query: 1

## Trigger results

| Model | Case | Should trigger | Split | Rate | Result |
| --- | --- | --- | --- | --- | --- |
| opencode-go/deepseek-v4.1-flash | Compare the energy density of lithium iron phosphate and sodium-ion batteries using published sources and cite each claim. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Produce a cited literature review of the evidence on intermittent fasting and insulin sensitivity. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Write a sourced answer tracing every claim to its source: does remote work raise or lower productivity? | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Run a deep research session on the history of the type system in Rust. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Build an evidence ledger and evaluate the sources for claims about where microplastics concentrate in the ocean. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Research the regulation of stablecoins across at least three jurisdictions with citations. | true | train | 0.00 | FAIL |
| opencode-go/deepseek-v4.1-flash | I need a multi-source comparison of heat pump efficiency in cold climates, with citations for each figure. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Use deep research to answer whether screen time affects adolescent sleep, citing sources. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Do source evaluation on the competing studies of vitamin D and respiratory infection. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Investigate the evidence on four-day work weeks across multiple studies and give a cited report. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Summarize this one PDF for me: docs/report.pdf. | false | train | 1.00 | FAIL |
| opencode-go/deepseek-v4.1-flash | What is the capital of Australia? | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Fix the failing TypeScript build in src/parser.ts. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Proofread my README and tighten the prose. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Explain why the sky is blue, from memory. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Write an implementation plan for a billing service. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Design a test suite for the invoice calculator, including edge cases. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Refactor this function to remove the nested ifs. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Summarize the attached meeting transcript in five bullets. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | What was the closing price of the stock yesterday? | false | validation | 0.00 | PASS |

18 of 20 trigger cases pass.

## Output results

Outputs captured and ungraded. Add grading.json to score assertions.
- missing-material / opencode-go/deepseek-v4.1-flash / baseline
- unattended-gate / opencode-go/deepseek-v4.1-flash / baseline
- missing-material / opencode-go/deepseek-v4.1-flash / enabled
- unattended-gate / opencode-go/deepseek-v4.1-flash / enabled
- gated-stop / opencode-go/deepseek-v4.1-flash / enabled
- gated-stop / opencode-go/deepseek-v4.1-flash / baseline
- cited-evidence / opencode-go/deepseek-v4.1-flash / baseline
- cited-evidence / opencode-go/deepseek-v4.1-flash / enabled

## Cost per arm

| Model | Arm | Runs | Avg time (ms) | Tokens | Est. cost (USD) |
| --- | --- | --- | --- | --- | --- |
| opencode-go/deepseek-v4.1-flash | baseline | 24 | 61986 | 724414 | 0.142066 |
| opencode-go/deepseek-v4.1-flash | enabled | 24 | 71740 | 1110963 | 0.151937 |
