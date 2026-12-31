# Running a Small RAG

**Status:** 🚧 In progress: one real system, tested 2026-12-31. The test set is small and no person has checked its answer key yet.

**The question:** you built a RAG [Retrieval-Augmented Generation: the model is given the right pages before it answers] system. How do you know it works, and which part is doing the work?

I run one on my own Mac, over about 16,000 passages of my notes and saved research. It is small, it has one user, and it is not production software. That makes it a good place to practice the part most programs rush: proving that it works.

## What the Test Found

| Finding | Result |
|:---|:---|
| **Clean questions flattered it** | On 14 questions written for a test, the right file was in the top five 14 times. On 73 messages I had really typed, 15 times. |
| **The simple part did at least as much as the clever part** | Plain word search found a few more than search by meaning on both question sets. Adding a second model on top gained 2 questions on one set and 1 on the other. These differences are small enough to be luck. |
| **Better sorting could not fix most misses** | In 46 of the 87 questions, the right file never reached the list being sorted. |
| **It can say "nothing relevant"** | On 12 questions built to test this, it answered the 8 it should and refused the 4 it should. |

The first row is the one I would take into any RAG program. If I had only tested with clean questions, I would have reported a perfect score.

## What Is Here

| Page | What it covers |
|:---|:---|
| [Charter](charter.md) | The problem, what success means, what is out of scope, and who owns what |
| [How it works](how-it-works.md) | The path from a question to the passages, and why each step is there |
| [Test results](test-results.md) | The method, all the numbers including the weak ones, and what they do not prove |

## What I Would Do Differently

1. **Collect real questions first.** Real messages are long, vague and full of context that is not in the words. Clean questions do not show that.
2. **Test each part alone before stacking them.** Otherwise the newest part gets the credit for what a simpler part did.
3. **Measure the candidate list separately from the order.** They are different problems with different fixes, and one score hides which one you have.
4. **Have a person check the answer key.** Until that happens, the score is a direction and not a grade.

## The Full-Size Version

This is the small case. For a company program, with data owners, permissions, budgets and a pilot, start with the [Enterprise RAG Program](https://github.com/ChefPlex/ai-automations/tree/main/ai-programs/enterprise-rag-program). The hard parts at that size are the ones my system does not have: who owns the pages, whether they are current, and who is allowed to see them.

Everything here is from my own setup. Nothing describes an employer's systems or figures.

---

*Maintained by [Eric White](https://www.linkedin.com/in/edwhite). Licensed under [CC BY 4.0](../LICENSE).*

**Part of the ChefPlex TPM portfolio** | Status: Active | [I need to… find the right document across all the repositories](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md) | [All repositories](https://github.com/ChefPlex)
