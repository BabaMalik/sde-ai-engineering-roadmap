# Week 01 — Financial calculator

[Next week](week-02.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** FinLedger · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned arrays practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the financial calculator increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://cs50.harvard.edu/python/2022/weeks/0/). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Two Sum](https://leetcode.com/problems/two-sum/)
- [ ] **2.** [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
- [ ] **3.** [Valid Anagram](https://leetcode.com/problems/valid-anagram/)
- [ ] **4.** [Running Sum Of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/)
- [ ] **5.** [Fizz Buzz](https://leetcode.com/problems/fizz-buzz/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [PostgreSQL Exercises · Basic queries #1](https://pgexercises.com/questions/basic/)
- [ ] **2.** [PostgreSQL Exercises · Basic queries #2](https://pgexercises.com/questions/basic/)
- [ ] **3.** [PostgreSQL Exercises · Basic queries #3](https://pgexercises.com/questions/basic/)
- [ ] **4.** [Recyclable And Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Write a Decimal-based calculator CLI with a repeatable test command.

**Acceptance check.** Check rounding, invalid input, negative values, empty input, and zero divisors.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. When does a hash map improve on a nested loop, and why use Decimal for money?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.

## Practice log

- **December 4, 2026.** Attempted Two Sum with brute force and got an incorrect result. Used AI to explain the solution and understood the reasoning. Completed with assistance. Independent retry pending. Practiced SQL, with exercise names and outcomes pending.

### Two Sum daily review

For the next seven study days, spend five minutes recalling the rule before opening notes. For each number, subtract it from the target to get the number you need. Check whether you already saw that number, then store the current number and its index if you did not find a pair. Checking first prevents reusing the current index.

Trace a different example each day. Every few days, write the solution from a blank file and test `[3, 3]` with target `6`. Check off Two Sum when you can solve it and explain the check-before-store rule unaided.
