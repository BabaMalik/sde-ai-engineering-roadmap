# SDE & AI Engineering Roadmap

**Duration:** 8 months · 32 active learning weeks · 10 cumulative portfolio projects  
**Checkpoint:** 6 months (week 24) · **Commitment:** 16–18 focused hours/week  
**Status:** Planned; no completed work is inferred.

## 1. Mission and career direction

Build demonstrable software engineering and AI engineering capabilities from first principles. Target backend/platform and applied AI engineering positions according to actual readiness, then grow toward senior software engineer, senior AI engineer, founding engineer and lead AI architect through genuine professional delivery and leadership. The long-term US compensation goal is $200K+ total compensation, not a guaranteed outcome or an eight-month salary expectation.

All portfolio projects are personal educational projects. Never misrepresent project work as employment, fabricate metrics, credentials or commits, or publish confidential information. Record assistance honestly and be able to explain and reproduce every submission independently.

## 2. Curriculum references and design

This independent curriculum draws on the following public learning resources; it does not represent enrollment or certification from any provider.

| Reference | Curriculum emphasis |
|---|---|
| [roadmap.sh Backend](https://roadmap.sh/backend), [Computer Science](https://roadmap.sh/computer-science), [AI Engineer](https://roadmap.sh/ai-engineer), [System Design](https://roadmap.sh/system-design) | Programming, networking, databases, API design, scalability, AI prerequisites |
| [Crio.Do Backend](https://www.crio.do/backend-developer-track/) and [AI Engineering](https://www.crio.do/ai-engineering-detailed-curriculum/) | Practical Java/Spring and applied AI engineering |
| [Scaler Academy](https://www.scaler.com/scaler-academy-detailed-curriculum) | DSA, low-level/high-level design and interview preparation |
| [Harvard CS50 Python](https://cs50.harvard.edu/python/) | Programming, exceptions, testing, files and OOP |
| [MIT Missing Semester](https://missing.csail.mit.edu/) | Shell, Git, debugging, developer tooling |
| [Full Stack Deep Learning](https://fullstackdeeplearning.com/) | End-to-end AI product development and evaluation |
| [OWASP Top Ten](https://owasp.org/www-project-top-ten/) and [OWASP GenAI Security](https://genai.owasp.org/) | Secure development and AI risk awareness |

The 32 active weeks are arranged in eight four-week blocks, with remaining calendar time available for catch-up and release. Six months is a readiness checkpoint, not a deadline for mastering AI architecture. Prioritize depth in one backend stack and one deployment environment before adding frameworks.

## 3. Skills-gap assessment

Initial proficiency is unassessed. Rate each skill: 0 = cannot implement; 1 = guided; 2 = independent with documentation; 3 = independent with testing, debugging and explanation; 4 = demonstrated professional operational ownership. Record actual evidence, not self-assigned credentials.

| Skill | Priority | Diagnostic / evidence target | Initial score |
|---|---|---|---|
| Python | P0 | Blank-file CLI with validation and tests | — |
| SQL/PostgreSQL | P0 | Joins, CTEs, windows, constraints, indexes, transactions | — |
| Git/Linux | P0 | Branch, review, conflict resolution, shell and logs | — |
| DSA / computer science | P0 | Two unseen problems; complexity and edge cases | — |
| HTTP / networking | P0 | Explain HTTP, DNS/TCP, status codes and failure handling | — |
| Backend | P0 | Tested REST API with persistence, auth and deployment | — |
| Java | P1 | Independent domain model, collections, JUnit and Spring Boot API | — |
| DevOps | P1 | Docker, CI, secrets, logs and rollback | — |
| Distributed systems | P1 | Queue retries, idempotency, consistency, failure injection | — |
| Statistics / ML | P1 | Leakage-safe baseline, held-out evaluation, reproducible training | — |
| GenAI / LLMOps | P1 | Grounded retrieval, evaluation, safeguards, cost and latency | — |
| System architecture | P1 | Design doc, tradeoffs, threat model, runbook | — |
| Data infrastructure | P2 | Replayable ingestion, contracts, schema evolution and quality | — |
| Product / leadership | P2 | Real feedback, delivery decisions and later professional ownership | — |

**Primary stack:** Python, SQL/PostgreSQL, Git/Linux, FastAPI, pytest. **Secondary:** Java, Spring Boot, JUnit. Add Docker, GitHub Actions, minimal React/TypeScript, Kafka, one stream processor, scikit-learn, MLflow and pgvector as required by projects. Choose one cloud if deployment is needed. Kubernetes, Terraform, multi-cloud, fine-tuning and complex multi-agent orchestration are elective follow-on topics, not prerequisites for the first job.

## 4. Monthly roadmap

| Month | Active weeks | Focus | Deliverable |
|---|---|---|---|
| 1 | 01–04 | Python, SQL, Git, HTTP, DSA | FinLedger and CareQueue MVP |
| 2 | 05–08 | APIs, databases, Java/OOP | TrialTrack and PayFlow start |
| 3 | 09–12 | Transactions, security, UI, deployment | PayFlow and MedOps |
| 4 | 13–16 | LLD/HLD, concurrency, queues, reliability | BioBatch |
| 5 | 17–20 | Statistics, ML, serving, MLOps | FraudSignal |
| 6 | 21–24 | Streaming, data quality, analytics, interviews | HealthStream, TrialLens start, readiness assessment |
| 7 | 25–28 | Forecasting, LLMs, retrieval and RAG | TrialLens and copilot MVP |
| 8 | 29–32 | AI evaluation, bounded agents, security, architecture | BioMed Evidence Copilot release |

## 5. Ten major portfolio projects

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

## 6. Weekly mini-projects (32 weeks)

All acceptance criteria are targets, not claimed results. Scale data volumes to available hardware. Use synthetic payment/health records and appropriately licensed public research materials only; no real patient information, payment credentials, secrets or medical advice.

### Month 1 — Programming foundations

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 01 | FinLedger | Financial calculator | Python types, loops, functions, shell, Git, Decimal | CLI handles invalid input; five tested edge cases; record baseline |
| 02 | FinLedger | CSV reconciliation | Collections, files, OOP, exceptions, SQLite, pytest | Import synthetic CSV; reconcile totals; duplicate import safe; ten tests |
| 03 | CareQueue | Appointment database | SQL, joins, constraints, normalization, indexes | Seed synthetic records; ten queries; inspect EXPLAIN |
| 04 | CareQueue | Booking REST API | HTTP, DNS/TCP basics, FastAPI, transactions | CRUD and OpenAPI; prevent double booking; integration tests |

### Month 2 — Backend and Java

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 05 | TrialTrack | Clinical trial collector | External APIs, pagination, retries, timeouts, SQL upsert | Repeatable import of public data or fixtures; no duplicates |
| 06 | TrialTrack | Trial search service | CTEs, windows, filtering, pagination, basic HTML | Filter by status/phase; ten queries; demo and data limitations |
| 07 | PayFlow | Java banking model | Java, classes, interfaces, collections, Maven, JUnit | Model simulated accounts using BigDecimal; ten tests |
| 08 | PayFlow | Payment API | Spring Boot, DI, REST, DTOs, persistence | Validated transfer endpoint and integration tests |

### Month 3 — Secure applications and deployment

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 09 | PayFlow | Idempotent ledger | ACID, locking, isolation, SOLID, outbox | Repeated/concurrent transfers do not double-post; rollback verified |
| 10 | MedOps | Inventory service | Modular architecture, FastAPI, migrations, contracts | Stock CRUD, constraints, integration tests |
| 11 | MedOps | Secure inventory UI | Authentication, RBAC, OWASP, minimal React/TypeScript | Two roles, denied-access tests, usable UI with error handling |
| 12 | MedOps | Release pipeline | Docker, CI/CD, Linux, secrets, HTTPS concepts | Clean-clone startup, passing CI, deployment and rollback notes |

### Month 4 — Distributed systems and system design

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 13 | BioBatch | Laboratory state machine | LLD, state transitions, patterns, logging | Reject invalid transitions; trace synthetic sample lifecycle |
| 14 | BioBatch | Async retry worker | Queues, concurrency, backoff, DLQ | Duplicates safe; failed jobs replayable |
| 15 | BioBatch | Reliability lab | Caching, consistency, replication, load balancing, tracing | Failure injection, latency benchmark, design tradeoff diagram |
| 16 | BioBatch | Distributed workflow release | Docker networking, integration tests, runbook | Restart recovery, synthetic event processing, demo |

### Month 5 — AI/ML engineering

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 17 | FraudSignal | ML data pipeline | NumPy, pandas, probability, leakage, temporal split | Versioned preprocessing and logistic baseline |
| 18 | FraudSignal | Fraud model evaluation | Tree models, PR-AUC, precision/recall, calibration | Held-out comparison, reproducible metrics, justified threshold |
| 19 | FraudSignal | Prediction API | scikit-learn, serialization, FastAPI, versioning | Validated predictions, tests, measured latency |
| 20 | FraudSignal | ML lifecycle release | MLflow, drift, monitoring, rollback, CI | Track experiments, simulate drift, reproduce and roll back model |

### Month 6 — Data infrastructure and job readiness

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 21 | HealthStream | Synthetic event pipeline | Kafka, schemas, partitions, offsets | Produce/replay synthetic events; measure lag |
| 22 | HealthStream | Streaming aggregation | Spark Structured Streaming or Flink (one), state, late events | Aggregate events; test duplicate and late arrivals |
| 23 | HealthStream | Quality and recovery | Delta/Parquet, contracts, checkpoints | Reconcile counts, restart/replay, report measured throughput |
| 24 | TrialLens | Clinical research analysis | SQL, statistics, pandas, missingness, charts | Reproducible analysis/dashboard, data provenance, readiness mock |

### Month 7 — Generative AI engineering

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 25 | TrialLens | Forecasting and uncertainty | Temporal holdout, naive baseline, forecast errors | Compare forecasts; report uncertainty and bias |
| 26 | BioMed Evidence Copilot | LLM summarization | Tokens, transformer overview, prompting, structured output | Validated output, failure handling, fixed evaluation examples |
| 27 | BioMed Evidence Copilot | Semantic search | Chunking, embeddings, cosine similarity, pgvector | Compare lexical and vector retrieval on licensed documents |
| 28 | BioMed Evidence Copilot | Grounded RAG | Hybrid retrieval, reranking, citations, abstention | Traceable answers; refusal on unsupported queries; 20 evaluation cases |

### Month 8 — AI systems and architecture

| Week | Parent | Mini-project | Concepts | Acceptance criteria |
|---|---|---|---|---|
| 29 | BioMed Evidence Copilot | RAG evaluation and safeguards | Recall, groundedness, prompt injection, privacy, cost | 60 labeled cases including adversarial/unanswerable; actual scores |
| 30 | BioMed Evidence Copilot | Controlled research agent | Tool calls, state, bounded retries, approval, optional read-only MCP | One bounded task; compare simpler workflow; test failures |
| 31 | BioMed Evidence Copilot | AI serving and monitoring | Rate limits, caching, telemetry, version config, cost caps | Local or budgeted cloud demo; p95 and cost measurement; rollback |
| 32 | BioMed Evidence Copilot | Architecture and release | HLD, ADRs, threat model, evaluation, product feedback | Reproducible release, evaluation report, diagram, runbook, five-minute demo |

## 7. Technical interview preparation

Study in parallel with projects. Attempt problems independently before using assistance; redo difficult questions from a blank file within 48–72 hours.

| Weeks | DSA / CS | SQL / engineering design |
|---|---|---|
| 01–04 | Arrays, strings, hashing, two pointers, Big-O | Joins, constraints, transactions |
| 05–08 | Stacks, queues, linked lists, binary search, recursion | CTEs, windows, indexes, API contracts |
| 09–12 | Trees, BFS/DFS, heaps | LLD, SOLID, isolation, authorization |
| 13–16 | Graphs, greedy, backtracking | HLD, queues, caches, load balancing, reliability |
| 17–20 | Dynamic programming basics, mixed problems | ML metrics and serving |
| 21–24 | Timed medium problems | Streaming, data contracts, backend mocks |
| 25–28 | Mixed mock rounds | Retrieval, evaluation, AI design |
| 29–32 | Weak areas, mixed mocks | AI security, architecture and product tradeoffs |

Targets: 100–130 unique DSA problems, 50–60 SQL exercises, eight system designs, six mock interviews. Mock scoring: 0–4 each for correctness, reasoning, tests/edge cases, communication and independence; target 16/20 with no category below 2. For design, assess requirements, capacity assumptions, reliability, security and tradeoffs. Prepare six truthful behavioral stories based on verified work or clearly labeled academic/personal projects.

## 8. Readiness gates

- **Week 4:** independent CLI and SQL queries; booking API demonstration. Repeat fundamentals if necessary.
- **Week 8:** implement and test a Python or Java endpoint independently; explain HTTP, schemas and complexity.
- **Week 12:** clean-clone startup, authorization tests, deployment evidence; target 40–50 DSA and 20–25 SQL exercises.
- **Week 16:** explain races, retry behavior, queue semantics, failures and system tradeoffs; two scored mocks.
- **Week 24 (six-month checkpoint):** solve two unseen medium DSA problems in 70 minutes; score 8/10 on unfamiliar SQL questions; implement a tested endpoint; explain two projects and one design. If the gate fails, focus on gaps before increasing project scope. Apply to roles based on actual capability and eligibility.
- **Week 32:** ten scoped project releases, six scored mocks, flagship demo and evaluation report. For the copilot, aim for at least 85% citation support and 80% abstention on labeled unanswerable questions. Record actual metrics, denominator, evaluation method and failures even if targets are missed.

## 9. Repository organization and definition of done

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
│   ├── week-01/README.md
│   └── ... (through week-32)
└── interview-prep/
    ├── python/
    ├── java/
    ├── sql/
    ├── dsa/
    └── system-design/
```

Keep canonical source under its parent project; link from weekly logs rather than duplicate code. A weekly deliverable is complete only when:

- [ ] Requirements and acceptance criteria are met, or unmet criteria explicitly documented.
- [ ] Source and setup instructions are reproducible from a clean clone.
- [ ] Tests and actual results are recorded.
- [ ] Design choices, data provenance, limitations and AI assistance are disclosed as appropriate.
- [ ] One feature is demonstrated and explained independently.
- [ ] Progress evidence is linked; commits reflect real work and are made by the learner after review.

No artificial activity, backdated commits or unsupported production claims. Do not publish personal immigration documents or sensitive information.

## 10. Weekly operating schedule

| Day | Focus | Hours |
|---|---|---:|
| Monday | Fundamentals and DSA | 2 |
| Tuesday | SQL / Java / backend practice | 2 |
| Wednesday | Project implementation | 2 |
| Thursday | Project implementation and tests | 2 |
| Friday | Debugging and review | 1 |
| Saturday | Integration, documentation, project work | 3 |
| Sunday | Demo, mock, learning and weekly review | 4 |
| Total | Flexible around other commitments | 16 |

Protect sleep and health. For a busy week, prioritize the core acceptance criteria and record actual hours; move missed work to the buffer instead of fabricating completion.

## 11. Weekly progress tracker

| Week | Planned h | Actual h | Deliverable / evidence | Tests | DSA / SQL | Mock score | Status | Blocker / next action |
|---|---:|---:|---|---|---|---|---|---|
| 01 | 16 | — | — | — | — | — | Not started | — |
| 02 | 16 | — | — | — | — | — | Not started | — |
| 03 | 16 | — | — | — | — | — | Not started | — |
| 04 | 16 | — | — | — | — | — | Not started | — |
| 05 | 16 | — | — | — | — | — | Not started | — |
| 06 | 16 | — | — | — | — | — | Not started | — |
| 07 | 16 | — | — | — | — | — | Not started | — |
| 08 | 16 | — | — | — | — | — | Not started | — |
| 09 | 16 | — | — | — | — | — | Not started | — |
| 10 | 16 | — | — | — | — | — | Not started | — |
| 11 | 16 | — | — | — | — | — | Not started | — |
| 12 | 16 | — | — | — | — | — | Not started | — |
| 13 | 16 | — | — | — | — | — | Not started | — |
| 14 | 16 | — | — | — | — | — | Not started | — |
| 15 | 16 | — | — | — | — | — | Not started | — |
| 16 | 16 | — | — | — | — | — | Not started | — |
| 17 | 16 | — | — | — | — | — | Not started | — |
| 18 | 16 | — | — | — | — | — | Not started | — |
| 19 | 16 | — | — | — | — | — | Not started | — |
| 20 | 16 | — | — | — | — | — | Not started | — |
| 21 | 16 | — | — | — | — | — | Not started | — |
| 22 | 16 | — | — | — | — | — | Not started | — |
| 23 | 16 | — | — | — | — | — | Not started | — |
| 24 | 16 | — | — | — | — | — | Not started | — |
| 25 | 16 | — | — | — | — | — | Not started | — |
| 26 | 16 | — | — | — | — | — | Not started | — |
| 27 | 16 | — | — | — | — | — | Not started | — |
| 28 | 16 | — | — | — | — | — | Not started | — |
| 29 | 16 | — | — | — | — | — | Not started | — |
| 30 | 16 | — | — | — | — | — | Not started | — |
| 31 | 16 | — | — | — | — | — | Not started | — |
| 32 | 16 | — | — | — | — | — | Not started | — |

**Sunday review:** compare actual hours, acceptance criteria and linked evidence; demo one feature independently; revisit a bug; update skill scores; set one measurable next-week objective. Green = criteria met and at least 80% planned hours; amber = partial or 50–79%; red = blocked, failed gate or below 50%. Two red weeks trigger scope reduction or a schedule extension. Missing evidence is unverified, not completed.

## 12. Sponsorship-aware job search and professional growth

Use verified education, employment history and project evidence. Tailor applications to actual role readiness and employer-specific sponsorship requirements. Research employers via career sites, alumni referrals and official sponsorship-history sources. Confirm individual work authorization and any sponsorship route with qualified professionals before starting work; historical employer sponsorship does not guarantee eligibility or a future petition. Keep private legal information outside this public repository.

After the readiness gate, target 5–10 suitable eligible applications per week, three networking contacts and one interview practice session. If 30 matched applications yield fewer than two screens, reassess résumé and targeting. If three interviews fail on the same topic, dedicate two weeks to correcting that gap. Answer employment and authorization questions accurately.

Long-term growth requires genuine production ownership, incident response, reliability, code review, customer feedback and mentoring. Founding engineering adds product discovery and full-stack delivery; lead architecture adds sustained cross-team technical leadership, governance, cost and security. Seniority is not conferred by finishing a curriculum.

## 13. Primary technical resources

- [Python](https://docs.python.org/3/tutorial/), [Java](https://dev.java/learn/), [PostgreSQL](https://www.postgresql.org/docs/current/tutorial.html), [Git](https://git-scm.com/book/en/v2)
- [FastAPI](https://fastapi.tiangolo.com/tutorial/), [Spring guides](https://spring.io/guides), [Docker](https://docs.docker.com/get-started/), [GitHub Actions](https://docs.github.com/en/actions)
- [Kafka](https://kafka.apache.org/documentation/), [Spark](https://spark.apache.org/docs/latest/), [scikit-learn](https://scikit-learn.org/stable/user_guide.html), [MLflow](https://mlflow.org/docs/latest/)
- [Hugging Face LLM course](https://huggingface.co/learn/llm-course/), [pgvector](https://github.com/pgvector/pgvector), [ClinicalTrials.gov API](https://clinicaltrials.gov/data-api/api)

Prefer free local tools and set cloud/API budget caps before deploying. Study resources selectively to support current tasks; revise scope monthly according to genuine evidence. The target is a strong engineering foundation and portfolio within eight months, not instant mastery.
