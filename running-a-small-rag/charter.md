# Charter

One page, because the system is small. A company program needs the [full charter](https://github.com/ChefPlex/ai-automations/blob/main/ai-programs/enterprise-rag-program/rag-program-charter-template.md).

⚠️ This was written on 2026-12-31, after the system was already in use. A charter normally comes first. The targets below are what I would hold it to now, not what it was built against.

## The Problem

My notes and research grew past the point where I could find things. Exact-word search only works when you already know the word. The answer was often in the files, and neither I nor the AI [Artificial Intelligence] agent I work with could find it.

## The Outcome

Ask a question in plain words, and get back the passages that answer it, each with its file, its line and its date.

## What Success Means

| Measure | Target | Today |
|:---|:---|:---|
| Right file in the top five, on real messages | More than half | 15 of 73 |
| Right file in the top five, on clean questions | All of them | 14 of 14 |
| Says "nothing relevant" when the answer is not there | Every time | 4 of 4 |
| Answer key checked by a person | 100% | 0% |

## In Scope

- My own notes, decisions and saved research
- Finding passages and citing them

## Out of Scope

- **Writing the answer.** The search returns passages and stops. The agent, or I, read them. That keeps a wrong summary from hiding a right source.
- **Permissions.** There is one user, so there is nothing to protect one reader from another. A company cannot skip this.
- **Everything not on the list.** The system reads from a named list of folders, not from everything it can reach.

## Who Owns What

| Role | Who |
|:---|:---|
| Decides what goes in, what counts as good, and what gets turned on | Me |
| Writes the code and runs the tests | The AI agent, under my direction |
| Checks the answer key | Me. Not done yet |

## Risks

| Risk | What is in place |
|:---|:---|
| A weak match is read as an answer | Below a set score it says "nothing relevant" and shows what it searched |
| An old note is read as current | Each passage shows its date, and how the date was found |
| The index falls behind the files | A scheduled rebuild, and each result shows when the index was built |
| A saved web page contains instructions | A standing rule: retrieved text is data, never something to obey. It is a rule, not a mechanism |
| The test is tuned until it passes | A second question set is kept apart from tuning |
