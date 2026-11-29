# Week 21 — Synthetic event pipeline

[Previous week](week-20.md) · [Next week](week-22.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** HealthStream · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned advanced windows practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the synthetic event pipeline increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://kafka.apache.org/documentation/). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Find All Anagrams In A String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)
- [ ] **2.** [Permutation In String](https://leetcode.com/problems/permutation-in-string/)
- [ ] **3.** [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
- [ ] **4.** [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
- [ ] **5.** [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Timestamps #5](https://pgexercises.com/questions/date/)
- [ ] **2.** [Number Of Unique Subjects Taught By Each Teacher](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/)
- [ ] **3.** [User Activity For The Past 30 Days I](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Publish synthetic events with versioned schemas, event keys, and reproducible fixtures.

**Acceptance check.** A replay of the same fixture set is deterministic and invalid events are recorded separately.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. How do partition keys affect ordering and throughput?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
