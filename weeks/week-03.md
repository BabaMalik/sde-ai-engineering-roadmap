# Week 03 — Appointment database

[Previous week](week-02.md) · [Next week](week-04.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** CareQueue · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned sliding windows practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the appointment database increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://www.postgresql.org/docs/current/ddl-constraints.html). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Best Time To Buy And Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
- [ ] **2.** [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/)
- [ ] **3.** [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
- [ ] **4.** [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)
- [ ] **5.** [Maximum Number Of Vowels In A Substring Of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Basic queries #7](https://pgexercises.com/questions/basic/)
- [ ] **2.** [PostgreSQL Exercises · Basic queries #8](https://pgexercises.com/questions/basic/)
- [ ] **3.** [PostgreSQL Exercises · Basic queries #9](https://pgexercises.com/questions/basic/)
- [ ] **4.** [Big Countries](https://leetcode.com/problems/big-countries/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Write migrations and seed data for appointment slots, users, and bookings.

**Acceptance check.** The database rejects invalid references and double booking even when two inserts race.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. Why enforce a booking invariant in the database?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
