# Deep Research

Runs a staged deep research session that turns a question into a workspace of a
research brief, a research plan, an evidence ledger, a cited report and a
verification record.

## What it does

The skill runs six gated phases — Brief, Plan, Evidence, Evaluation, Synthesis
and report, Verification — each with a template and one workspace artifact:
`research-brief.md`, `research-plan.md`, `evidence-ledger.md`,
`source-evaluation.md`, `cited-report.md` and `verification-record.md`. The
evidence floor uses stable `E-<n>` records with verbatim excerpts, locators and
uncertainty states, and `G-<n>` gap records when material is missing. The cited
report attributes every substantive claim to its evidence record, and the
verification pass traces each cited claim through record to source, corrects
the report and closes the session.

## What problem it solves

Research does not need a hosted platform or a search tool. The skill runs in any
harness, delegates work packages when workers are available and works inline
when they are not, completes even when no search capability exists by recording
`not searched` gaps, and makes every claim trace to a record and a source with
explicit gaps instead of invented answers.

## How it is structured

```
skills/deep-research/
├── SKILL.md
├── README.md
├── templates/
│   ├── brief.md
│   ├── plan.md
│   ├── evidence.md
│   ├── evaluation.md
│   ├── report.md
│   └── verification.md
├── references/
│   ├── evidence-contract.md
│   └── effort-and-stop-rules.md
└── evals/
    ├── evals.json
    └── fixture/
        ├── cited-evidence/
        │   └── sources.md
        ├── missing-material/
        │   └── sources.md
        └── unattended-gate/
            └── notes.md
```

## How to use it

Invoke the skill on a question that needs multi-source research with citations,
a comparison or literature review, or a researched answer that traces every
claim to a source. The default workspace is `research/<topic-slug>/` under the
current working directory; another path can be configured. The default is one
gate per phase, or two gates on request. A session with no search capability
still completes and states what was not searched.
