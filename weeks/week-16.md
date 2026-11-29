# Week 16 — Distributed workflow release

[Previous week](week-15.md) · [Next week](week-17.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** BioBatch · **Workload** 18–20 hours · **Interview** Scored mock

## Learning outcomes

- Solve the assigned greedy algorithms practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the distributed workflow release increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://www.rabbitmq.com/docs/confirms). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Merge Intervals](https://leetcode.com/problems/merge-intervals/)
- [ ] **2.** [Insert Interval](https://leetcode.com/problems/insert-interval/)
- [ ] **3.** [Non Overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)
- [ ] **4.** [Jump Game](https://leetcode.com/problems/jump-game/)
- [ ] **5.** [Gas Station](https://leetcode.com/problems/gas-station/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Aggregation and windows #19](https://pgexercises.com/questions/aggregates/)
- [ ] **2.** [PostgreSQL Exercises · Aggregation and windows #20](https://pgexercises.com/questions/aggregates/)
- [ ] **3.** [Average Selling Price](https://leetcode.com/problems/average-selling-price/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Package BioBatch with a worker, queue, state store, and recovery instructions.

**Acceptance check.** An acknowledgement-loss test demonstrates durable processing and duplicate handling.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. Trace the system from message delivery to durable state and acknowledgement.
- Use this week's longer format in the [mock schedule](../docs/INTERVIEW_PREP.md#longer-mock-interviews). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
