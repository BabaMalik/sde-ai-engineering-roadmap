# Week 08 — Payment API

[Previous week](week-07.md) · [Next week](week-09.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** PayFlow · **Workload** 18–20 hours · **Interview** Scored mock

## Learning outcomes

- Solve the assigned binary search on answers practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the payment api increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://spring.io/guides/gs/rest-service). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Search In Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
- [ ] **2.** [Find Minimum In Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
- [ ] **3.** [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/)
- [ ] **4.** [Find Peak Element](https://leetcode.com/problems/find-peak-element/)
- [ ] **5.** [Sort Colors](https://leetcode.com/problems/sort-colors/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Aggregation and windows #2](https://pgexercises.com/questions/aggregates/)
- [ ] **2.** [PostgreSQL Exercises · Aggregation and windows #3](https://pgexercises.com/questions/aggregates/)
- [ ] **3.** [PostgreSQL Exercises · Aggregation and windows #4](https://pgexercises.com/questions/aggregates/)
- [ ] **4.** [Customer Who Visited But Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Expose a simulated transfer endpoint with request validation and transaction-backed writes.

**Acceptance check.** A failed transfer leaves no partial ledger entries and the integration test checks error responses.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. Design the payment API and trace where a failed request rolls back.
- Use this week's longer format in the [mock schedule](../docs/INTERVIEW_PREP.md#longer-mock-interviews). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
