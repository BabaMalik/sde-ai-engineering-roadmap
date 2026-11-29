# Week 22 — Streaming aggregation

[Previous week](week-21.md) · [Next week](week-23.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** HealthStream · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned weighted graphs practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the streaming aggregation increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://spark.apache.org/docs/latest/streaming/index.html). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Network Delay Time](https://leetcode.com/problems/network-delay-time/)
- [ ] **2.** [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/)
- [ ] **3.** [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)
- [ ] **4.** [Min Cost To Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/)
- [ ] **5.** [Is Graph Bipartite](https://leetcode.com/problems/is-graph-bipartite/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Timestamps #6](https://pgexercises.com/questions/date/)
- [ ] **2.** [Product Sales Analysis Iii](https://leetcode.com/problems/product-sales-analysis-iii/)
- [ ] **3.** [Classes More Than 5 Students](https://leetcode.com/problems/classes-more-than-5-students/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Compute event-time metrics with an explicit policy for late arrivals.

**Acceptance check.** Out-of-order test events produce documented window results and late events are counted.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. Explain event time, processing time, and the effect of a watermark.
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
