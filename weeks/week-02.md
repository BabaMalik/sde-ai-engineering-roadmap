# Week 02 — CSV reconciliation

[Previous week](week-01.md) · [Next week](week-03.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** FinLedger · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned two pointers practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the csv reconciliation increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://cs50.harvard.edu/python/2022/weeks/6/). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
- [ ] **2.** [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)
- [ ] **3.** [Move Zeroes](https://leetcode.com/problems/move-zeroes/)
- [ ] **4.** [Remove Duplicates From Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
- [ ] **5.** [Squares Of A Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Basic queries #4](https://pgexercises.com/questions/basic/)
- [ ] **2.** [PostgreSQL Exercises · Basic queries #5](https://pgexercises.com/questions/basic/)
- [ ] **3.** [PostgreSQL Exercises · Basic queries #6](https://pgexercises.com/questions/basic/)
- [ ] **4.** [Find Customer Referee](https://leetcode.com/problems/find-customer-referee/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Reconcile two CSV exports by transaction ID and emit unmatched and duplicate records.

**Acceptance check.** A fixture with duplicate IDs and malformed amounts produces explicit errors without silently dropping rows.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. How would you reconcile files too large for memory?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
