# Week 28 — Grounded RAG

[Previous week](week-27.md) · [Next week](week-29.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** BioMed Evidence Copilot · **Workload** 18–20 hours · **Interview** Scored mock

## Learning outcomes

- Solve the assigned heaps practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the grounded rag increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://github.com/pgvector/pgvector). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Find K Pairs With Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)
- [ ] **2.** [Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)
- [ ] **3.** [Reorganize String](https://leetcode.com/problems/reorganize-string/)
- [ ] **4.** [Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/)
- [ ] **5.** [Kth Largest Element In A Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · String operations #2](https://pgexercises.com/questions/string/)
- [ ] **2.** [Employees Whose Manager Left The Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/)
- [ ] **3.** [Exchange Seats](https://leetcode.com/problems/exchange-seats/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Return answers with retrieved evidence and abstain when support is insufficient.

**Acceptance check.** An evaluation fixture includes answerable and unanswerable prompts and checks citations and abstentions.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. Design the retrieval-to-answer flow and locate the highest-leverage debugging point.
- Use this week's longer format in the [mock schedule](../docs/INTERVIEW_PREP.md#longer-mock-interviews). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
