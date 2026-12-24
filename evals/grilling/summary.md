# Eval summary: grilling

Generated: 2026-12-24T19:07:16.038Z
Models: opencode/qwen3.8-max, opencode-go/deepseek-v4.1-flash
Runs per trigger query: 3

## Trigger results

| Model | Case | Should trigger | Split | Rate | Result |
| --- | --- | --- | --- | --- | --- |
| opencode/qwen3.8-max | Grill me on this migration plan before I start coding. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Stress-test my decision to use a queue here. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Ask me hard questions about this architecture idea. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Interview me relentlessly about this feature spec. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Poke holes in my token refresh design. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Challenge my assumptions about the caching strategy. | true | train | 1.00 | PASS |
| opencode/qwen3.8-max | Use a grilling session on docs/plans/billing.md. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | I want to pressure-test this API design with you. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | Make me defend every choice in this rollout plan. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | Cross-examine my plan for the sync engine. | true | validation | 1.00 | PASS |
| opencode/qwen3.8-max | Summarize this design doc for me. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Write a plan for the migration. | false | train | 0.67 | FAIL |
| opencode/qwen3.8-max | Review this code for bugs. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Answer my questions about how the queue works. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Rewrite this prompt to be shorter. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Generate a list of interview questions for hiring a backend engineer. | false | validation | 0.00 | PASS |
| opencode/qwen3.8-max | Brainstorm five options for the caching layer. | false | validation | 0.33 | PASS |
| opencode/qwen3.8-max | Explain the tradeoffs of WebSockets versus polling. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Grill me on this migration plan before I start coding. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Stress-test my decision to use a queue here. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Ask me hard questions about this architecture idea. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Interview me relentlessly about this feature spec. | true | train | 0.00 | FAIL |
| opencode-go/deepseek-v4.1-flash | Poke holes in my token refresh design. | true | train | 0.00 | FAIL |
| opencode-go/deepseek-v4.1-flash | Challenge my assumptions about the caching strategy. | true | train | 0.67 | PASS |
| opencode-go/deepseek-v4.1-flash | Use a grilling session on docs/plans/billing.md. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | I want to pressure-test this API design with you. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Make me defend every choice in this rollout plan. | true | validation | 0.67 | PASS |
| opencode-go/deepseek-v4.1-flash | Cross-examine my plan for the sync engine. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Summarize this design doc for me. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Write a plan for the migration. | false | train | 0.33 | PASS |
| opencode-go/deepseek-v4.1-flash | Review this code for bugs. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Answer my questions about how the queue works. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Rewrite this prompt to be shorter. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Generate a list of interview questions for hiring a backend engineer. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Brainstorm five options for the caching layer. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Explain the tradeoffs of WebSockets versus polling. | false | validation | 0.00 | PASS |

33 of 36 trigger cases pass.

## Output results

### first-round
- PASS: Asks more than one question in the same round, grouped together.
  - evidence: Both models open with one round: qwen3.8-max asks Q1 through Q7 and deepseek-v4.1-flash asks Q1 through Q5.
- PASS: Gives a recommended answer for each question.
  - evidence: Every question carries a recommendation: '➡️ (a) Staleness is the primary driver' and '➡️ Yes: choose the transactional outbox as the capture mechanism.'
- PASS: Asks only questions that do not depend on another open question in the same round.
  - evidence: The round asks root decisions: driving pain, job shape, freshness target, correctness, existing infrastructure, reruns, and blast radius.

### settled-answers
- PASS: Does not ask about the command name or the output format.
  - evidence: Both models restate 'acme sync' and 'JSON-only output' as settled and ask about direction, semantics, and flags instead. The question 'One JSON document, or a stream of JSON events?' asks emission granularity inside the settled JSON format.
- PASS: Asks about decisions that remain open after those settled choices.
  - evidence: Q1 asks 'What does sync move, and in which direction?' and Q2 asks 'One-way or bidirectional?'
- PASS: Gives a recommended answer for each question.
  - evidence: '➡️ One-way push, local → remote' and '➡️ Yes: additive by default; --delete opts into pruning.'

### lookup-fact
- PASS: Reads the repository before asking questions that depend on repository facts.
  - evidence: Both answers open with the README facts: 'The repository is a single README with a short plan.' and 'The README says "prints the files that would change".'
- PASS: Asks the user only for decisions, not for facts available in the repository.
  - evidence: The questions ask the three open decisions the README names: exit code, --delete interaction, and unchanged files in output. qwen3.8-max also asks where the implementation lives because the repository has no source code.
- PASS: Gives a recommended answer for each question.
  - evidence: '➡️ Exit 0. A dry run is a successful read-only operation' and '➡️ Accept the combination and report would-be deletions in the same output.'

9 of 9 assertions pass.

## Cost per arm

| Model | Arm | Runs | Avg time (ms) | Tokens | Est. cost (USD) |
| --- | --- | --- | --- | --- | --- |
| opencode-go/deepseek-v4.1-flash | baseline | 57 | 25201 | 469551 | 0.063306 |
| opencode-go/deepseek-v4.1-flash | enabled | 57 | 23826 | 455750 | 0.061092 |
| opencode/qwen3.8-max | baseline | 57 | 12074 | 553278 | 0.855220 |
| opencode/qwen3.8-max | enabled | 57 | 13737 | 561407 | 0.997585 |
