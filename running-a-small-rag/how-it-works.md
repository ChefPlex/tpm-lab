# How It Works

**The path:** question → two searches → one combined list → re-sort → fill a fixed budget → passages with their sources

![Flowchart. A question goes to a search by meaning. If the best match is not close enough, the system says "nothing relevant" and stops. If it is, a search by exact words runs, the two lists are combined, the best 50 passages are re-sorted by a second model, a budget of about 2,400 tokens is filled best first, and the passages come back with their file, line and date.](images/small-rag-flow.png)

| Step | What happens | Why it is there |
|:---|:---|:---|
| 1. Split and index | About 1,600 files become about 16,700 passages. Each one is stored with its file, line and date. | A whole file is too much to hand over. A passage can be cited. |
| 2. Search by meaning | A small model turns the question and each passage into numbers and finds the closest. | Finds "terminate my agreement" when you asked about "cancel my subscription". |
| 3. Refuse if weak | If the best match scores too low, it stops and says "nothing relevant". | The nearest passage always exists. It is not always an answer. |
| 4. Search by exact words | A standard word-ranking method (BM25 [Best Match 25]) runs on the same passages. | Names, codes and acronyms are easy to miss by meaning alone. |
| 5. Combine | The two lists are merged by position, and the best 50 passages go forward. | The two kinds of score cannot be compared. Their order can. |
| 6. Re-sort | A second small model reads the question and each passage together and puts the 50 in order. | It compares more closely than step 2, and is too slow to run on everything. |
| 7. Fill the budget | Passages are taken in order until about 2,400 tokens are used. | More text costs more, and extra pages can bury the right one. |

In the test, a question took about two seconds once the models were loaded. Both search models are small and run on the Mac, so the search sends nothing to an outside service. The agent that reads the passages afterward is a separate, hosted model.

## Three Design Choices Worth Copying

1. **It shows its limits every time.** Each result says how many passages were searched and when the index was built. "Nothing found" is a statement about the index, not about the world.
2. **It fails to something simpler, out loud.** If the second model is missing, it says so and uses the plain ranking.
3. **It keeps the source and the reading apart.** The search never rewrites what it found.

## Sources

Three early papers behind RAG. I had the abstract and opening sections of each checked on 2026-12-31, not the full papers.

| Paper | What it adds |
|:---|:---|
| [REALM](https://arxiv.org/abs/2002.08909) (Guu and others, 2020) | Why look things up instead of making the model memorize them |
| [Dense Passage Retrieval](https://arxiv.org/abs/2004.04906) (Karpukhin and others, 2020) | How to search by meaning. The authors call it "complementary" to word search |
| [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) (Lewis and others, 2020) | Puts a retriever and a writer together, under the name RAG |

The passage-and-cite approach was inspired by Qendresa Hoti's [Past-You Searcher](https://github.com/kju4q/ai-weekend-builds). The code is separate.
