# Technical interview preparation

[Back to roadmap](../ROADMAP.md)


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

Targets: 160 unique coding problems, 104 unique SQL problems, eight system designs, 32 weekly interview sessions (including eight longer scored mocks). Mock scoring: 0–4 each for correctness, reasoning, tests/edge cases, communication and independence; target 16/20 with no category below 2. For design, assess requirements, capacity assumptions, reliability, security and tradeoffs. Prepare six truthful behavioral stories based on verified work or clearly labeled academic/personal projects.

## Longer mock interviews

Use the same 20-point rubric for each mock and record scores, missed topics, and a practice task for the next session.

| Week | Duration | Format |
|---|---:|---|
| 8 | 90 min | 35 min coding, 20 min SQL, 25 min API discussion, 10 min behavioral |
| 12 | 90 min | 35 min coding, 20 min SQL, 25 min deployment and authorization discussion, 10 min behavioral |
| 16 | 90 min | 30 min coding, 15 min SQL, 35 min distributed-system design, 10 min behavioral |
| 20 | 90 min | 30 min coding, 15 min SQL, 35 min ML evaluation and serving, 10 min behavioral |
| 24 | 180 min | 70 min for two unseen coding problems, 40 min SQL, 40 min endpoint implementation and tests, 20 min project and design discussion, 10 min behavioral |
| 28 | 90 min | 30 min coding, 15 min SQL, 35 min retrieval and evaluation design, 10 min behavioral |
| 31 | 90 min | 30 min coding, 15 min SQL, 35 min AI serving and observability design, 10 min behavioral |
| 32 | 120 min | 35 min coding, 20 min SQL, 45 min flagship demo and architecture review, 20 min behavioral and reflection |

Split Weeks 24 and 32 across the weekend as needed. Count each mock as one weekly interview session.

## System design practice

Use the following default sequence and revise it if the original weekly plans already assign equivalent design work. For each design, save a one-page write-up and diagram covering requirements, workload assumptions, interfaces and data flow, one failure mode and recovery behavior, security, and a tradeoff. Reuse a project design where it fits.

| Week | Design |
|---|---|
| 8 | Payment API and ledger boundaries |
| 12 | Inventory service deployment and rollback |
| 16 | Asynchronous workflow with retries and duplicate handling |
| 20 | Fraud scoring API and model monitoring |
| 24 | Replayable event pipeline and data quality |
| 28 | Retrieval and citation pipeline |
| 31 | AI serving, latency budgets, and observability |
| 32 | Flagship architecture and release readiness |

## Readiness gates

- **Week 4:** independent CLI and SQL queries; booking API demonstration. Repeat fundamentals if necessary.
- **Week 8:** implement and test a Python or Java endpoint independently; explain HTTP, schemas and complexity.
- **Week 12:** clean-clone startup, authorization tests, deployment evidence; target 60 coding and 44 SQL questions.
- **Week 16:** explain races, retry behavior, queue semantics, failures and system tradeoffs; four scored weekly sessions in the month (including the longer week 16 mock).
- **Week 24 (six-month checkpoint):** solve two unseen medium DSA problems in 70 minutes; score 8/10 on unfamiliar SQL questions; implement a tested endpoint; explain two projects and one design. If the gate fails, focus on gaps before increasing project scope. Apply to roles based on actual capability and eligibility.
- **Week 32:** ten scoped project releases, 160 coding and 104 SQL questions, 32 weekly interview sessions (eight longer scored mocks), flagship demo and evaluation report. For the copilot, aim for at least 85% citation support and 80% abstention on labeled unanswerable questions. Record actual metrics, denominator, evaluation method and failures even if targets are missed.
