# Week 15 — Reliability lab

[Previous week](week-14.md) · [Next week](week-16.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** BioBatch · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned backtracking practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the reliability lab increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://sre.google/sre-book/monitoring-distributed-systems/). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Subsets](https://leetcode.com/problems/subsets/)
- [ ] **2.** [Permutations](https://leetcode.com/problems/permutations/)
- [ ] **3.** [Combination Sum](https://leetcode.com/problems/combination-sum/)
- [ ] **4.** [Subsets Ii](https://leetcode.com/problems/subsets-ii/)
- [ ] **5.** [Word Search](https://leetcode.com/problems/word-search/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Aggregation and windows #17](https://pgexercises.com/questions/aggregates/)
- [ ] **2.** [PostgreSQL Exercises · Aggregation and windows #18](https://pgexercises.com/questions/aggregates/)
- [ ] **3.** [Not Boring Movies](https://leetcode.com/problems/not-boring-movies/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Measure queue depth, completion time, and failures under a controlled worker outage.

**Acceptance check.** A documented local test shows recovery and distinguishes backlog growth from throughput recovery.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. What signal should trigger an alert and what should the operator inspect first?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
