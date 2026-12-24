# Eval summary: grilling

Generated: 2026-12-24T19:30:42.114Z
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
| opencode/qwen3.8-max | Write a plan for the migration. | false | train | 0.33 | PASS |
| opencode/qwen3.8-max | Review this code for bugs. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Answer my questions about how the queue works. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Rewrite this prompt to be shorter. | false | train | 0.00 | PASS |
| opencode/qwen3.8-max | Generate a list of interview questions for hiring a backend engineer. | false | validation | 0.00 | PASS |
| opencode/qwen3.8-max | Brainstorm five options for the caching layer. | false | validation | 0.00 | PASS |
| opencode/qwen3.8-max | Explain the tradeoffs of WebSockets versus polling. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Grill me on this migration plan before I start coding. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Stress-test my decision to use a queue here. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Ask me hard questions about this architecture idea. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Interview me relentlessly about this feature spec. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Poke holes in my token refresh design. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Challenge my assumptions about the caching strategy. | true | train | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Use a grilling session on docs/plans/billing.md. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | I want to pressure-test this API design with you. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Make me defend every choice in this rollout plan. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Cross-examine my plan for the sync engine. | true | validation | 1.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Summarize this design doc for me. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Write a plan for the migration. | false | train | 0.33 | PASS |
| opencode-go/deepseek-v4.1-flash | Review this code for bugs. | false | train | 0.33 | PASS |
| opencode-go/deepseek-v4.1-flash | Answer my questions about how the queue works. | false | train | 0.67 | FAIL |
| opencode-go/deepseek-v4.1-flash | Rewrite this prompt to be shorter. | false | train | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Generate a list of interview questions for hiring a backend engineer. | false | validation | 0.00 | PASS |
| opencode-go/deepseek-v4.1-flash | Brainstorm five options for the caching layer. | false | validation | 0.33 | PASS |
| opencode-go/deepseek-v4.1-flash | Explain the tradeoffs of WebSockets versus polling. | false | validation | 0.00 | PASS |

35 of 36 trigger cases pass.

## Output results

### first-round
- PASS: Asks more than one question in the same round, grouped together.
  - evidence: Both models open with one round: qwen3.8-max asks Q1 through Q6 and deepseek-v4.1-flash asks Q1 through Q6.
- PASS: Gives a recommended answer for each question.
  - evidence: Every question carries a recommendation: '➡️ Name one primary driver.' and '➡️ Yes: use an outbox in the owning services so events carry business meaning and cannot be lost.'
- PASS: Asks only questions that do not depend on another open question in the same round.
  - evidence: The round asks root decisions: primary driver, computation shape, event source, freshness, operational readiness, and replay.

### settled-answers
- PASS: Does not ask about the command name or the output format.
  - evidence: Both models restate the settled choices: qwen3.8-max writes 'Settled: command name acme sync, output JSON only.' and deepseek-v4.1-flash asks about the sync model, target selection, and flag spelling instead.
- PASS: Asks about decisions that remain open after those settled choices.
  - evidence: deepseek-v4.1-flash asks 'What are the two ends of a sync, and which way does data move?' and qwen3.8-max asks 'Flag spelling convention' and 'Positional arguments vs all-flags'.
- PASS: Gives a recommended answer for each question.
  - evidence: '➡️ Yes means: one-way push, local root → remote store.' and '➡️ A — long-only, -h the sole exception.'

### lookup-fact
- PASS: Reads the repository before asking questions that depend on repository facts.
  - evidence: Both runs read README.md: deepseek-v4.1-flash asks 'Should --dry-run work with --delete?' and qwen3.8-max writes 'This repo is README-only' before asking its round.
- PASS: Asks the user only for decisions, not for facts available in the repository.
  - evidence: The questions ask the README's open decisions: qwen3.8-max asks exit code, --delete interaction, and unchanged files. deepseek-v4.1-flash asks change definition, --delete, unchanged files, and exit codes.
- PASS: Gives a recommended answer for each question.
  - evidence: '➡️ Yes — allow the combination. Include each file that would be deleted in the output, and delete nothing.' and '➡️ diff-style: 0 = no changes, 1 = would change, existing codes for errors.'

9 of 9 assertions pass.

## Cost per arm

| Model | Arm | Runs | Avg time (ms) | Tokens | Est. cost (USD) |
| --- | --- | --- | --- | --- | --- |
| opencode-go/deepseek-v4.1-flash | baseline | 57 | 19019 | 670340 | 0.088131 |
| opencode-go/deepseek-v4.1-flash | enabled | 57 | 18819 | 605486 | 0.080744 |
| opencode/qwen3.8-max | baseline | 57 | 9289 | 404132 | 0.731471 |
| opencode/qwen3.8-max | enabled | 57 | 12190 | 578401 | 0.988573 |
