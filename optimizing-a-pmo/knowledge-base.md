# The PMO Knowledge Base

**Status:** 🚧 In progress

An inherited PMO already holds most of what a new leader needs to know. It is spread across years of status reports, charters, decks, steering notes and post-mortems that nobody has time to read. A large language model (LLM) can read all of it. So in the first 30 days, load everything that already exists into an AI workspace that answers from those documents and cites them.

This is the part of building a PMO that was not possible a few years ago. A new leader used to spend the first month in interviews and data calls, rebuilding a picture that was already written down somewhere. Now that picture can be assembled in days, and the interviews can start from it. The knowledge base becomes the PMO's memory: where the diagnosis starts, where the first standards come from, and what the hand-off dashboard is built on.

## What it is for

- **Capture everything in existence.** Every program and project the documents mention, with its owner, its last reported state and the standards that already exist on paper.
- **Find what works and what does not.** Patterns across many status reports that no single reader would see: work that stayed red for months, the same risk raised in three programs, the same dependency late every quarter, decisions requested and never made.
- **Research older programs and projects.** What earlier efforts tried, why they stopped, and the lessons learned that were written down and never read.
- **Draft the first standards.** Compare how the charters and status reports were actually written, take the best of them, and post the result as draft standards for the teams to correct.
- **Build the hand-off dashboard.** Take the current state of each program from its latest status report, instead of starting a new round of data calls.
- **Prepare for the interviews.** Bring what the knowledge base found into each conversation, so people confirm or correct it instead of starting from zero.

## Choosing the tool

Two shapes work. Start with whichever one the company has already approved. This should not turn into a procurement project.

| Shape | What it is | When it fits |
|:---|:---|:---|
| **AI notebook** | Load documents, ask questions in plain language, and every answer points to the passage it came from. Google NotebookLM is the best-known example; many enterprise AI suites now offer a similar project or notebook workspace. | The first 30 days. Hundreds of documents, a fast start, no engineering work. |
| **Private LLM over a document index** | An internal service that searches the company's documents and passes the relevant passages to a model, which answers from them. This is often called retrieval-augmented generation (RAG). | When the material is too large for a notebook, must stay on company infrastructure, or will become the PMO's permanent memory. Needs a platform team. |

Whatever the tool, it has to do four things:

- **Cite its sources** for every answer, down to the document and the passage.
- **Stay inside the company's tenant,** under a tool approved for internal data.
- **Respect existing access.** Nobody should be able to read a document through the knowledge base that they could not open directly.
- **Be refreshable and deletable,** so old material can be replaced and removed.

## What goes in

| Source | What it tells you |
|:---|:---|
| Status reports, the last 12 to 24 months | The path of each program, how long it stayed red, and what was reported against what happened |
| Charters and business cases | The scope, dates and money that were promised |
| Steering and portfolio review decks and notes | Which decisions were made, deferred or never taken |
| Post-mortems, correction-of-error reviews and lessons learned | Why things failed, and whether the same causes came back |
| Risk, issue and dependency logs | Risks that recur across programs |
| Process pages, templates and standards on the wiki | Which standards exist on paper, and which are followed |
| Roadmaps and plans | What was planned, to compare with what was delivered |
| Tracker exports | Useful, but [sample the error rate first](playbook.md#weeks-3-to-6-diagnose) before any of it feeds a dashboard |

**Leave out:** personnel files, performance reviews, compensation, anything under legal hold, customer data, and credentials or secrets that turn up in old documents.

## Building it in 30 days

- **Week 1: initiate.** Confirm which tool is approved for internal data. Name one owner. Send one request to program owners for their documents: a single export, not a new data call. Start with the status reports, because they hold the most.
- **Week 2: plan and load.** Put the program, the date and the document type in each file name, so answers can be sorted and checked. If the tool limits how much one workspace holds, use one per portfolio.
- **Weeks 3 and 4: execute.** Run the questions below. Check each answer against its source. Write down what was found, with links to the documents.
- **Day 30: follow up.** The knowledge base is working, its findings go into the interviews, the first draft standards are posted, and the first version of the hand-off dashboard exists.

## Questions to ask it

Start with these, then follow what they turn up.

1. "List every program and project in these documents, with its owner, its last reported status and the date of its last report."
2. "Which programs were reported red or yellow for more than three reporting periods in a row? What reason was given each time?"
3. "Which risks or dependencies appear in more than one program?"
4. "Which decisions were requested in steering meetings and never recorded as made?"
5. "What did earlier improvement efforts in this PMO try, and why did they stop?"
6. "Compare the charters. Which sections appear in all of them? Draft a standard charter outline from the most complete ones, and cite the documents each section came from."
7. "From the latest status report for each program, build a table: program, owner, status, next milestone, top risk, decision needed."
8. "Where does a status report say green while notes from the same period describe slipped dates or open blockers?" This is the [green on the outside, red on the inside](first-principles.md#reading-red-yellow-and-green) check.

## Trust the sources, not the answers

- **Every answer is a lead, not a finding.** Open the cited passage before repeating it.
- **An LLM fills gaps confidently.** Ask "which document says that?" If it cannot point to one, drop the claim.
- **Old documents describe what people believed then, not what is true now.** Keep the date beside every finding.
- **It only knows what was loaded.** A program it cannot find is a gap in what was loaded, not proof the program does not exist.

## After day 30

The knowledge base does not end with the diagnosis. It becomes the PMO's memory, and it supports every stage of the work:

- **Initiating:** before a new charter is written, ask whether anyone has done this before and what happened.
- **Planning:** pull the risks and dependencies that earlier, similar work ran into.
- **Executing and monitoring:** new status reports go in as they are written, so the dashboard and the patterns stay current. The portfolio view becomes [self-serve](operating-model.md#dashboards-and-comparisons): anyone can ask for the view they need, from a dashboard for one portfolio to talking points for an executive, built from the same sources.
- **Closing:** every closing report and lessons-learned review goes in, so the next team can find it.

Give it a named owner and a refresh schedule, and record it in the [AI use register](operating-model.md#ai-in-the-pmo) like any other place where AI does part of the work. When it costs more to keep current than it returns, retire it.

## Related

- [The 90-Day Playbook](playbook.md)
- [Operating Model](operating-model.md)
- [A Charter in One Conversation](charter-in-a-conversation.md)
- [First Principles](first-principles.md)
