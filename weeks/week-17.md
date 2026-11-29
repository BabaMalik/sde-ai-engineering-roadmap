# Week 17 — ML data pipeline

[Previous week](week-16.md) · [Next week](week-18.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** FraudSignal · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned one-dimensional dp practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the ml data pipeline increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://scikit-learn.org/stable/common_pitfalls.html). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)
- [ ] **2.** [Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/)
- [ ] **3.** [House Robber](https://leetcode.com/problems/house-robber/)
- [ ] **4.** [House Robber Ii](https://leetcode.com/problems/house-robber-ii/)
- [ ] **5.** [Delete And Earn](https://leetcode.com/problems/delete-and-earn/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Aggregation and windows #21](https://pgexercises.com/questions/aggregates/)
- [ ] **2.** [PostgreSQL Exercises · Aggregation and windows #22](https://pgexercises.com/questions/aggregates/)
- [ ] **3.** [Project Employees I](https://leetcode.com/problems/project-employees-i/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Build a reproducible fraud-data preparation pipeline with a time-based holdout.

**Acceptance check.** Training and holdout are disjoint and learned preprocessing is fitted only on training data.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. Give two examples of leakage in transaction scoring and explain how you prevented them.
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
