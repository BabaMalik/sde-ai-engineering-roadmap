# Week 23 — Quality and recovery

[Previous week](week-22.md) · [Next week](week-24.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** HealthStream · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned linked-list review practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the quality and recovery increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://kafka.apache.org/documentation/). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [3sum](https://leetcode.com/problems/3sum/)
- [ ] **2.** [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
- [ ] **3.** [Sort List](https://leetcode.com/problems/sort-list/)
- [ ] **4.** [Reorder List](https://leetcode.com/problems/reorder-list/)
- [ ] **5.** [Copy List With Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Timestamps #7](https://pgexercises.com/questions/date/)
- [ ] **2.** [Find Followers Count](https://leetcode.com/problems/find-followers-count/)
- [ ] **3.** [Biggest Single Number](https://leetcode.com/problems/biggest-single-number/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Add schema checks, checkpoints, error routing, and replay to HealthStream.

**Acceptance check.** Restart after a forced interruption and show reconciled output counts and duplicate behavior.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. How would you prove a replay restored data without double counting?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
