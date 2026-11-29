# Week 29 — RAG evaluation and safeguards

[Previous week](week-28.md) · [Next week](week-30.md) · [Roadmap](../ROADMAP.md) · [Practice index](../PRACTICE.md) · [Progress](../PROGRESS.md)

**Project** BioMed Evidence Copilot · **Workload** 18–20 hours · **Interview** Practice

## Learning outcomes

- Solve the assigned tree review practice and explain the time and space costs of your approaches.
- Run and validate the assigned SQL queries, recording assumptions about rows and expected results.
- Deliver the rag evaluation and safeguards increment and demonstrate the acceptance check below.

## Study before practice

- [DSA pattern reference](https://neetcode.io/roadmap). Review the week’s coding topic and work through a small example by hand.
- [Project reading](https://genai.owasp.org/). Use the reference to implement this week’s project milestone.
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Use the SQL assignment category to choose the relevant sections.

## Coding practice

- [ ] **1.** [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)
- [ ] **2.** [Serialize And Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)
- [ ] **3.** [Flatten Binary Tree To Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)
- [ ] **4.** [House Robber Iii](https://leetcode.com/problems/house-robber-iii/)
- [ ] **5.** [Lowest Common Ancestor Of A Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)

Submit an independent solution for each problem, its time and space complexity, and one boundary case. Redo missed problems from a blank file within 48–72 hours.

## SQL practice

- [ ] **1.** [Movie Rating](https://leetcode.com/problems/movie-rating/)
- [ ] **2.** [Restaurant Growth](https://leetcode.com/problems/restaurant-growth/)
- [ ] **3.** [Friend Requests Ii Who Has The Most Friends](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/)

PostgreSQL category links use one-based exercise numbers. Use the [PostgreSQL practice dataset](https://pgexercises.com/gettingstarted.html) for those exercises. Save each query and a small test or expected result.

## Project lab

**Build.** Build a versioned evaluation set with citation-support, abstention, and untrusted-content cases.

**Acceptance check.** Publish denominators, misses, and regression examples and test that documents cannot override application instructions.

Submit source, a clean-start command, and test output. Record one design choice and any remaining gap in the project README or progress log.

## Interview and review

- Re-solve one of this week’s coding problems under time pressure and explain an alternative.
- Walk through one SQL result and explain how a boundary case changes it.
- Discuss this project prompt. How would you measure a safety regression while keeping retrieval quality visible?
- Use the 45–60 minute format in the [study guide](../docs/STUDY_GUIDE.md). Score the session with the [interview rubric](../docs/INTERVIEW_PREP.md).
- Update [PROGRESS.md](../PROGRESS.md) with attempts, test evidence, interview score, and one next action.
