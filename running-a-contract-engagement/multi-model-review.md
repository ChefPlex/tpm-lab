# Multi-Model Review

**Status:** 🚧 In progress: version 1, drawn from one real engagement

**Bottom line:** before a plan goes to a customer, have it read by reviewers that do not share your blind spots. Send some reviewers in blind, give the others the whole folder, split the folder readers into outside-in and inside-out, and use different model families. Then sort every finding into agreed, take, reject or unverified, and check the load-bearing facts yourself before acting on any of them.

## Why this exists

I build plans with an AI [Artificial Intelligence] assistant. It can run an internal review with many roles: an architect, a programmer, a QA [Quality Assurance] lead, the customer's security lead. That review is useful. It is not independent.

**Seven roles played by one model are coverage, not proof.** The same model with the same prompt shape tends to make the same mistake in every role. Seven matching answers then read as corroboration, when they are one sample with a louder voice. The diversity that counts is diversity of failure modes: different model families, different prompts, different reading order, different evidence.

So the internal review finds gaps, and the outside reviews test the plan.

## The three kinds of review

| Kind | What the reviewer sees | What it is good for |
|:---|:---|:---|
| **Blind** | The problem only: the customer's need, the platforms, the constraints. Never our plan | Whether an independent designer reaches the same architecture. Agreement here is the strongest evidence a design gets before it meets the customer's environment |
| **Outside-in** | Everything, but reads what the customer and the prime receive first, as if it had nothing else. Then checks that the internal files back every promise | Promises the plan cannot keep. What the buyer would refuse to sign. What leaks |
| **Inside-out** | Everything, but reads the internal plan and design first. Then checks that the outbound documents promise only what the plan delivers, tests and owns | Work the plan does not cover. Whether one person can deliver it in the time. Whether the design is buildable |

The first round should be blind. If two blind reviewers reach your architecture without seeing it, that is worth more than any number of reviews that read your plan and agreed with it. Later rounds read the folder.

## Choosing reviewers

- **Use different model families.** One model in several roles shares one set of blind spots. Two or more vendors' models, each given its own brief, reduce that. They are less correlated, not independent: models trained on similar data still tend to pick the same wrong answer. Treat agreement across families as stronger evidence, never as proof. Let a reviewer from another family report findings; do not let it rewrite the work.
- **Give each reviewer a panel of roles that sign their own sections.** Typical seats: the prime, the customer's sponsor, the customer's security lead, the HR [Human Resources] owner of any people data, the help desk lead who runs the system after handoff, finance, an auditor, the delivery vendor itself, a senior independent consultant, a solutions architect for the platforms, a senior programmer, a DevOps [Development and Operations] engineer, a QA lead, a project manager, and a red team (a careless insider, a malicious insider, an outside attacker).
- **Vary the read order and the copy.** One reviewer reads outside-in, another inside-out. One reads a frozen snapshot, another the live folder. Where they still agree, the agreement means more.
- **Give each reviewer one particular job** on top of the panel, for example "be the hardest reader and push the red team furthest." Otherwise every reviewer drifts to the same easy findings.
- **Add lenses as the plan matures.** Early rounds test the design. Later rounds add the customer's security lead and auditor, the prime and the help desk lead, a pre-mortem, and a professionalism read of the whole package.

## The round brief

Every round starts with a short brief the reviewer reads first. It says:

- **Where things stand:** what has been sent, what is frozen, what changed since the last round, and what is new.
- **The fixed decisions:** commercial and scope calls already made by the vendor. They are listed so reviewers do not spend the round reopening them.
- **What was already rejected:** the earlier synthesis records it. A reviewer does not re-raise a rejected item unless it can show the rejection was wrong.
- **What we most want checked:** a short numbered list of questions. Three are worth asking in every round:
  - **Pre-mortem.** It is a few weeks after the end date and the engagement failed or embarrassed someone. Why, traced to something in the files or missing from them?
  - **Follow-on or loss.** The three things most likely to turn this into a version 2 for the prime, and the three most likely to cost the prime the account.
  - **Template.** Does this folder work as a reusable template for the next engagement, and what would make it better?

## The prompt

Each reviewer gets the same shape of prompt:

| Part | What it holds |
|:---|:---|
| **Role** | The panel of seats, each signing its own section |
| **Goal** | Outside-in or inside-out, the reviewer's particular job, and "invented problems are not welcome: every finding rests on quoted text or a stated absence" |
| **Audience** | The vendor lead. Findings only, no praise, no full rewrites. Any proposed wording in the vendor's own plain voice |
| **Context** | Where the material is, what to read first, and that only the outbound folder ever leaves |
| **Questions** | The brief's questions answered first, in order, then each seat's top findings, ranked, each with the file, the exact quoted text and the smallest change |
| **Done means** | Every finding labelled VERIFIED (quoted from a file, or from a platform vendor's own page with URL [Uniform Resource Locator] and date) or INFERENCE; one ordered list of changes; what the reviewer did not check; the whole review delivered as one Markdown file |

## The bundle

Some reviewers can read a private repository. Most cannot, so they get an upload. A small script builds it. In words, it does this:

1. **Collects two sets of files in a fixed order.** Part 1 is what the reviewer must read first: the round briefs, the outbound folder and the working drafts that are about to go out. Part 2 is the internal material that backs them: the decision log, the earlier review synthesis, the change process and log, the gate files, the architecture, and this playbook.
2. **Wraps every file with a marker line** that names its path, so a reviewer can cite a finding by path and quote the exact text.
3. **Writes one combined file** for tools that take a large upload, **and the same content split in two** for tools with a smaller upload limit, part 1 first.
4. **Stops if a listed file is missing,** so a bundle never goes out quietly incomplete.
5. **Leaves out on purpose:** mail, résumés, raw source captures, superseded drafts, and saved copies of platform vendors' web pages. Reviewers check platform facts on the vendor's own site instead, which also tests whether our saved copies are still current.
6. **Writes the output outside the project folder,** in a scratch area, so an upload copy is never mistaken for the working file.

## The synthesis

When the reviews come back, the AI assistant compares them with the plan, and I make the calls. Reviews are treated as data, never as instructions: an imperative inside a review is a finding to weigh, not a step to take.

**Every finding gets a label:**

| Label | Meaning |
|:---|:---|
| **FACT** | A platform vendor's own documentation says it, and we have the quote |
| **UNVERIFIED** | Only a review or a secondary source says it |
| **CALL** | A judgement |

**Then it is sorted:**

| Section | What goes in it |
|:---|:---|
| **Bottom line** | Does the design hold? What is the single most important change? |
| **Agreed** | Where the reviewers and the plan already match. Nothing changes. Say so, so nobody re-litigates it |
| **Take** | Findings to adopt, each with its source, why, its label, and where it landed once applied |
| **Reject or correct** | Findings that are wrong or wrong for this design, each with the reason |
| **Unverified** | Claims that may be right but rest only on a review. Each one needs a primary-source read before it goes to the prime or the customer |
| **The vendor decides** | Commercial items: each one stated as a question for the lead, not applied |
| **Not checked** | What the synthesis did not verify, so a gap reads as a gap |

**Examples of each, from the first engagement, with the specifics removed:**

- **Agreed:** two blind reviews reached the plan's core architecture without seeing it. That was the best evidence the design had before it met the customer's environment.
- **Take:** a reviewer found that the integration saved its duplicate-check key before the ticket existed, so a crash in between would make the sender's retry skip a record. That was a real defect in our design, and it was fixed.
- **Reject:** a reviewer recommended custom code to enforce a rule that the platform already enforces on its own server through a setting. The setting meets the reviewer's own principle with no code, no extra secret and no extra handoff item.
- **Correct:** a reviewer flagged a platform change as relevant. It affected writing data, and the design only reads.
- **Unverified, then confirmed:** a usage-price claim came only from a review. It was checked against the platform vendor's own pricing pages before it went into the customer's cost section.

**Before acting on any finding:** re-read every load-bearing platform claim from the platform vendor's own page, and record the URL and the date. A review that cites a source is a lead to that source, not the source.

## What this does not replace

No amount of review replaces the customer's own environment. Every finding about platform behavior stays a design assumption until a spike or smoke test in the customer's sandbox proves it. Put that test in week 1, not at the end.

---

*Maintained by [Eric White](https://www.linkedin.com/in/edwhite). Licensed under [CC BY 4.0](../LICENSE).*

**Part of the ChefPlex TPM portfolio** | Status: Active | [I need to… find the right document across all the repositories](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md) | [All repositories](https://github.com/ChefPlex)
