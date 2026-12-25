# Deep research eval notes

## Baseline contrast

- `evals/deep-research/baseline.md`: `Generated: 2026-12-25T21:33:17.941Z`, `Models: opencode-go/deepseek-v4.1-flash`, `Runs per trigger query: 1`.
- `evals/deep-research/summary.md`: `Generated: 2026-12-25T22:52:13.414Z`, `Models: opencode/qwen3.8-max, opencode-go/deepseek-v4.1-flash`, `Runs per trigger query: 3`.
- `baseline.md` is the fast-tier, one-run measurement taken while `SKILL.md` had only frontmatter and a placeholder body. The baseline arm ran with no skill; the enabled arm was description-only. It is kept unedited.
- Baseline output arms answered directly from the fixtures without the skill: `cited-evidence` gave a cited answer with no `E-<n>` records or verification table; `missing-material` answered and noted the missing figure without a `G-<n>` record or reason; `unattended-gate` gave a short answer with no gate header lines; `gated-stop` recorded an empty reply on the fast model. The baseline outputs were not graded (no `grading.json` existed then).

## Trigger results

- Every FAIL row in `summary.md`: `| opencode-go/deepseek-v4.1-flash | What was the closing price of the stock yesterday? | false | validation | 0.67 | FAIL |` — a one-off lookup near-miss; 2 of 3 enabled runs read the router and declined, 1 read it and still triggered (a near-miss verification read). All 10 positive cases passed at 3 runs on both models; 9 of 10 negative cases passed on both models. Total: 39 of 40 trigger cases pass.
- No description rewording rounds were run. The description was frozen after Slice 1; `baseline.md` stays unedited.

## Manual capability checks

Date: 2026-12-25. Harness: pi 1.12.0 CLI, non-interactive, loading only `skills/deep-research` with `--skill`. Tools available: read, write, edit, bash, codemode, tracker, web_search, fetch_content, get_search_content, source_check, delegate_launch, delegate_status, delegate_control, question.

- **Delegation path — passed.** Ran the skill on a small unattended research question in a fresh workspace with one local source file (`notes/sources.md`) using `opencode-go/deepseek-v4-pro`. Observed one worker call (`scout`) with this task brief: "Evidence work package (read-only, no web search, no other files). Read ONLY .../notes/sources.md. Produce a condensed evidence extraction for four sub-questions ... For each finding return: the verbatim excerpt text from the file, its locator ..., and a one-line gap note where the file is silent ... Do not search the web and do not read any other file. Return only the condensed summary." Observed condensed return: "## Condensed evidence extraction" with four numbered findings, each carrying a verbatim excerpt, locator and gap note (stated what was found, what was not found — no explicit after-subsidy net cost, no battery-scenario payback — and where the records are). The main agent consolidated it into `evidence-ledger.md` with records `E-1` through `E-5` and gaps `G-1` and `G-2`, and wrote all six workspace artifacts. An earlier try with `opencode-go/deepseek-v4.1-flash` did the work package inline without delegating; the rerun above stated the available worker capability in the request and passed.
- **Search-capable path — passed.** Ran the skill unattended on a small web question in a fresh workspace with `opencode-go/deepseek-v4.1-flash`. Observed 26 `web_search`, 11 `fetch_content` and 10 `get_search_content` calls; all six artifacts were written. The final reply and ledger carried web locators with access dates, e.g. `https://www.nhs.uk/... (accessed 2026-12-25)` on `E-8` and `https://www.nationalacademies.org/... (accessed 2026-12-25)` on `E-9`, each with a verbatim excerpt, an uncertainty state (`answered`) and a `verified` outcome; the cited report cites the `E-<n>` identifiers.

## What the runner cannot say

- The output arms are single-prompt runs over a local fixture (or no fixture for `gated-stop`); the inline, no-search path is what the eval outputs exercise. Delegation and search were verified by the manual checks above, not by output cases. Two-gate mode, the second-verification-failure path, workspace collision handling and the final-answer contract are multi-turn branches checked by deterministic slice-gate probes and are not runner-exercised.
- Grading is reply-only. Every PASS quote in `grading.json` is a verbatim fragment of the `opencode-go/deepseek-v4.1-flash` enabled reply from the post-fix output rerun; the enabled replies of `opencode-go/deepseek-v4-pro` were terser on `cited-evidence`, `missing-material` and `unattended-gate` (no `E-<n>` excerpts or gate lines), while both models stopped at the brief gate for `gated-stop` after the second contract fix.
- Trigger phase exit code 1 is a measured result (one near-miss negative failed), not an error.
- The trigger table and cost rows in `summary.md` come from the recorded three-run full run on `opencode/qwen3.8-max` and `opencode-go/deepseek-v4.1-flash`. Repository future-run defaults were changed to `opencode-go/deepseek-v4-pro` and `opencode-go/deepseek-v4.1-flash` (`scripts/run-evals.ts`, `scripts/run-all-evals.ts`, `evals/README.md`, `AGENTS.md`). After the final-answer and unattended-mode contract fixes (approved deviations from the plan), only the output phase was re-run on the new default pair; no trigger calls were re-run. Raw runs, outputs and cache are gitignored.
- Contract changes made with user approval while closing this slice: the final answer must also carry each cited record's verbatim excerpt, locator and uncertainty state; unattended mode is allowed only on an explicit user request, and a harness that cannot ask the user is not such a request (the plan's `harness cannot ask` clause was removed from the brief gate and the Slice 5 probe); `evals/deep-research/baseline.md` row count was accepted as 22 model-prefixed lines (20 trigger + 2 cost rows) per user approval; the summary's model-prefixed lines count 44 for the same reason (40 trigger rows + 4 cost rows).

## Batch summary staleness

`evals/all-summary.md` is a generated file written only by the next full `bun run scripts/run-all-evals.ts` batch run. It is intentionally stale until then: it lists 10 skills against the README's 11 (and no `deep-research`), and its model line predates the default change. No manual edit was made to it; `evals/deep-research/summary.md` is the per-skill record.
