# Ten major portfolio projects

[Back to roadmap](../ROADMAP.md)


| # | Project | Weeks | Domain | Core outcome |
|---|---|---|---|---|
| 1 | FinLedger | 01–02 | Fintech | Tested transaction reconciliation CLI |
| 2 | CareQueue | 03–04 | Healthtech | Transaction-safe scheduling API |
| 3 | TrialTrack | 05–06 | Biotech | Public clinical-trial registry explorer |
| 4 | PayFlow | 07–09 | Fintech | Java simulated payments and ledger service |
| 5 | MedOps | 10–12 | Healthcare | Secure inventory web application |
| 6 | BioBatch | 13–16 | Biotech | Resilient asynchronous laboratory workflow |
| 7 | FraudSignal | 17–20 | Fintech | Evaluated AI/ML scoring service |
| 8 | HealthStream | 21–23 | Healthtech | Replayable data engineering pipeline |
| 9 | TrialLens | 24–25 | Pharma | Reproducible data science and forecasting |
| 10 | BioMed Evidence Copilot | 26–32 | Pharma/healthtech | Evaluated GenAI research assistant |

The first six projects develop core software engineering. The last four cover AI/ML, data engineering, data science and GenAI respectively. Each weekly mini-project is an independently runnable increment of a parent project, not a separate production-scale application.

Use synthetic payment/health data and appropriately licensed public materials only. No real patient information, payment credentials, secrets or medical advice.

## Repository organization and definition of done

Suggested structure; create directories as work begins, not as false evidence of completion.

```text
sde-ai-engineering-roadmap/
├── README.md
├── ROADMAP.md
├── PROGRESS.md
├── projects/
│   ├── 01-finledger/
│   ├── 02-carequeue/
│   ├── 03-trialtrack/
│   ├── 04-payflow/
│   ├── 05-medops/
│   ├── 06-biobatch/
│   ├── 07-fraudsignal/
│   ├── 08-healthstream/
│   ├── 09-triallens/
│   └── 10-biomed-evidence-copilot/
├── weeks/
│   ├── week-01.md
│   └── week-32.md (with one Markdown file per week)
└── interview-prep/
    ├── python/
    ├── java/
    ├── sql/
    ├── dsa/
    └── system-design/
```

Keep canonical source under its parent project; link from weekly logs rather than duplicate code. A weekly deliverable is complete only when:

- [ ] All mandatory requirements and acceptance criteria pass. Record unmet criteria in the progress tracker and mark the deliverable partial or blocked until resolved.
- [ ] Source and setup instructions are reproducible from a clean clone.
- [ ] Tests and actual results are recorded.
- [ ] Design choices, data provenance, limitations and AI assistance are disclosed as appropriate.
- [ ] One feature is demonstrated and explained independently.
- [ ] Progress evidence is linked; commits reflect real work and are made by the learner after review.

No artificial activity, backdated commits or unsupported production claims. Do not publish personal immigration documents or sensitive information.
