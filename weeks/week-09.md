# Week 09 — Idempotent ledger

[Previous week](week-08.md) · [Next week](week-10.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** PayFlow · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned tree dfs practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the idempotent ledger increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://www.postgresql.org/docs/current/transaction-iso.html). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Maximum Depth Of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
- [ ] **2.** [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
- [ ] **3.** [Same Tree](https://leetcode.com/problems/same-tree/)
- [ ] **4.** [Diameter Of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)
- [ ] **5.** [Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Aggregation and windows #5](https://pgexercises.com/questions/aggregates/)
- [ ] **2.** [PostgreSQL Exercises · Aggregation and windows #6](https://pgexercises.com/questions/aggregates/)
- [ ] **3.** [Rising Temperature](https://leetcode.com/problems/rising-temperature/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Add a persisted idempotency key and request fingerprint to PayFlow.

**Acceptance check.** Concurrent identical requests produce one transfer, while a reused key with a changed payload is rejected.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. Is idempotency still required when you use database transactions?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
