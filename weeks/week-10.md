# Week 10 — Inventory service

[Previous week](week-09.md) · [Next week](week-11.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** MedOps · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned tree bfs practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the inventory service increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://www.postgresql.org/docs/current/ddl-constraints.html). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)
- [ ] **2.** [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)
- [ ] **3.** [Path Sum](https://leetcode.com/problems/path-sum/)
- [ ] **4.** [Count Good Nodes In Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/)
- [ ] **5.** [Symmetric Tree](https://leetcode.com/problems/symmetric-tree/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Aggregation and windows #7](https://pgexercises.com/questions/aggregates/)
- [ ] **2.** [PostgreSQL Exercises · Aggregation and windows #8](https://pgexercises.com/questions/aggregates/)
- [ ] **3.** [Average Time Of Process Per Machine](https://leetcode.com/problems/average-time-of-process-per-machine/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Build stock adjustment endpoints backed by a transaction log.

**Acceptance check.** Concurrent withdrawals cannot create negative stock and an audit row matches each accepted adjustment.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. When would you use optimistic locking for inventory?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
