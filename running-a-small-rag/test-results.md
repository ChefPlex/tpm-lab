# Test Results

**Run on 2026-12-31** against that morning's index. The first numbers came from the AI agent that built the ranking. A separate script, written later the same day, ran every question again and got the same totals.

## The Method

- **87 questions, one known file each.** A question passes if that file is among the first five passages.
- **Two sets.** The first (44) was used while choosing the settings. The second (43) was kept apart.
- **Four versions of the same search**, so each part's share can be seen.

## The Results

| Version | First set (44) | Second set (43) |
|:---|:---|:---|
| Meaning only | 16 | 3 |
| Words only | 19 | 5 |
| Both, combined | 19 | 7 |
| **Both, then re-sorted (what I use)** | **21** | **8** |
| *Right file anywhere in the 50 candidates* | *25* | *16* |

## Real Messages Against Clean Questions

The first set was a mix. Splitting it explains most of the gap between the two sets.

| Kind of question | Right file in the top five |
|:---|:---|
| Written for a test | 14 of 14 |
| Really typed, first set | 7 of 30 |
| Really typed, second set | 8 of 43 |

The real messages were pulled from work sessions. Many are not questions at all: they are instructions, half of a conversation, or a long paragraph with one request inside it. That is what people really type.

## Where the Misses Come From

| | First set | Second set | Both |
|:---|:---|:---|:---|
| Found, in the top five | 21 | 8 | 29 |
| In the 50 candidates, sorted too low | 4 | 8 | 12 |
| Never in the 50 candidates | 19 | 27 | **46** |

Better sorting can only help the middle row. The bottom row needs a different fix: rewriting the message into a clear question before searching, or better labels on the files. Rewriting is the next thing I would test.

## Knowing When to Say No

A separate check used 12 questions: 8 the notes can answer, and 4 on topics they do not cover. It answered all 8 and refused all 4. Those 8 are also part of the 14 clean questions above.

## What This Does Not Prove

- **The differences are small.** No step from one version to the next is large enough to rule out luck, by a standard sign test. The closest is meaning only against the final version on the first set (5 gained, none lost, p = 0.06).
- **The answer key is not confirmed.** For the real messages, the "right" file is the one the agent opened in that session. For the clean questions, an agent drafted it. No person has checked them.
- **One right answer is strict.** A useful passage from a different file counts as a miss, so real usefulness may be higher.
- **The final answers were not graded.** This measures finding the passages, not what the agent did with them.

## Against My Own Standard

My [enterprise evaluation plan](https://github.com/ChefPlex/ai-automations/blob/main/ai-programs/enterprise-rag-program/rag-evaluation-plan-template.md) sets the bar for a company system. This test does not meet it yet.

| The plan asks for | This test |
|:---|:---|
| At least 100 questions | 91, counting the 4 it should refuse |
| 100% from real users | 73 of 91 |
| 100% reviewed by a subject expert | None |
| 10 to 15% with no answer in the files | 4 of 91 |
| A held-out set of 20 to 30%, run only at milestones | 43 of 91, already run more than once |

The last row matters. Each extra run of a held-out set makes it a little less independent.
