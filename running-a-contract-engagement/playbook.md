# Playbook: Running a Contract Engagement as the Vendor

**Status:** 🚧 In progress: version 1, drawn from one real engagement

**Bottom line:** write down what you are paid for, date every customer dependency, raise your own change requests early, report hours before anyone asks, and make acceptance one event before the end date. Everything else on this page supports those five.

This is the repeatable method, written from the vendor's side. A good first contract leads to a version 2, to enhancements, or to the prime's next customer. The method is what makes the second one faster than the first.

## The parties

| Party | Who it is | Owns |
|:---|:---|:---|
| **Customer** (the buyer) | The organization that will run the system | Scope, acceptance, its systems, its accounts, its run costs |
| **Prime** (when there is one) | The firm that holds the customer contract and subcontracts delivery | The customer contract, the price to the customer, the relationship |
| **Delivery vendor** | Me, with an AI [Artificial Intelligence] assistant | Design, build, test, handoff; the hours billed to the prime |

With no prime, I hold both roles and the customer signs with me directly.

## Who does what inside the vendor

I work with Claude, an AI assistant. The split is fixed before the work starts.

| Me (the human lead) | Claude (the AI assistant) |
|:---|:---|
| Every conversation, send and decision. **Under a prime, the prime owns the customer relationship:** technical questions go to the customer directly with the prime copied; scope, dates and money go through the prime | Research from primary sources, with quotes, URLs [Uniform Resource Locators] and dates |
| Everything inside the customer's systems: every click, sign-in and credential | Drafts: replies, proposals, requirements, change requests, runbooks, status notes |
| Says **go**; approves anything with a price, a date or a scope in it | Designs, diagrams, test scripts and the code |
| Invoices and the contract | Reviews: traceability, gaps, internal multi-role reviews; the weekly hours report |

**The AI never signs in to a customer system and never holds a customer credential.** If the customer approves AI use, the assistant works through its own scoped, revocable service identity in the customer's sandbox. The customer decides whether that identity exists at all.

## The phases

| # | Phase | The vendor produces | What it looks like |
|:---|:---|:---|:---|
| 0 | **Lead and fit** | An honest fit answer within 24 hours: experience including the gaps, hours, rate, conflicts, and the up-front asks | One reply that says yes, no, or yes with named gaps |
| 1 | **Quick design** | Research from the vendors' own documentation; a day-by-day build plan; an internal multi-role review | A research folder with saved sources, and a build plan with dates |
| 2 | **Independent review** | Outside reviews, commissioned **blind**. The AI assistant compares them: agreed, take, reject, unverified | A synthesis file. See [Multi-model review](multi-model-review.md) |
| 3 | **Proposal** | Versioned, never edited once sent: functional and non-functional requirements, scope in and out, RACI [Responsible, Accountable, Consulted, Informed], start-up inputs with dates, the customer's decisions, milestones, **the customer's cost of ownership**, change terms, commercials | A numbered document in the outbound folder, issued as PDF [Portable Document Format] |
| 4 | **Contract** | With the prime or the customer: rate, hours, invoicing, NDA [Non-Disclosure Agreement], IP [Intellectual Property] ownership, how acceptance works, the contracting entity (personal or LLC [Limited Liability Company]), insurance, and any limits from my other work | A pre-start checklist, with IP ownership written into the proposal itself |
| 5 | **Rounds, business DoD [Definition of Done], baseline** | A proposal version per round, recording who asked for what; then the requirements frozen as what the vendor is paid to deliver | A proposal history, then one baseline |
| 6 | **Architecture and software design** | Versioned diagrams, ADRs [Architecture Decision Records], and a traceability check before go: every requirement maps to a build item and a test | One architecture file per version, plus a decision log |
| 7 | **Fast start** | Every account, service identity, environment and approval, tiered DAY 0, WEEK 1 and LATER, **each with a due date, sent at signature** | A dated access list the customer can work through on day one |
| 8 | **Build** | Gate files: item, owner, output, done-when; internal checkpoints; a Friday status with **hours used against the agreed weekly budget**, never against the internal estimate | One file per gate, and a weekly status that leads with the verdict |
| 9 | **Change control** | Change requests raised by the vendor, priced in 2 business days, two signatures before work starts; customer-caused delays logged the same day | A change process and a change log |
| 10 | **Test, pilot, acceptance** | Pass marks agreed before building, with a rubric and a named grader. **Acceptance is one event before the end date:** the customer tests, moves to production and accepts, inside the contract | A test gate with pass marks, a pilot report and one signed acceptance |
| 11 | **Handoff and close** | Runbook, admin guide, evidence pack; the customer runs one change unaided; **my access removed and the system proven still working**; final invoice; the close-out checklist below | The last gate file, with every close-out item ticked |
| 12 | **Lessons and the next engagement** | Changes to this playbook; the priced version 2 list turned into the next proposal; a note to the prime on what else we can do | A lessons note, and the version 2 list |

## Habits that protect the vendor

- **Scope is what you are paid for.** An unwritten ask is unpaid work. Answer with *"happy to, let me price it."*
- **Every customer dependency has a date in the proposal.** When one slips, the dates move and the record says why. This is the single biggest protection on an integration job.
- **Raise change requests early, yourself.** A change the vendor finds and prices the same day reads as control. One discovered at invoice time reads as an overrun.
- **Report hours before anyone asks.** The prime should never be surprised by an invoice.
- **Acceptance is one event, inside the contract, before the end date.** Not a clock per deliverable. Any change after acceptance is time and materials.
- **Name the contract model before writing anything about hours.** On a time-bound fixed bid, the prime budgets the whole window and the customer accepts it. The customer holds no bucket of hours, so an offer to "add hours above the allocation" means nothing. My assistant got this wrong for a full day before I caught it.
- **Two pricing layers, never mixed.** What the prime charges its customer is the prime's business. The vendor sets only what it charges the prime. Finishing early lets the vendor give the prime a break at its own discretion; nothing outbound promises one.
- **No free support after handoff, and say it plainly.** Do not mention a "burn-in" period at all. It reads as a promise to one reader and as harsh to another. Support after the end date is agreed separately by all three parties.
- **Ownership:** the customer owns everything made under the contract: configuration, prompts, code, repository, tests and runbook. The vendor keeps its general designs, methods and templates, including all work done before the contract.
- **Disclose the customer's costs before they sign:** seats the vendor uses, usage meters, run costs after handoff, and billing dates. Quote the platform vendor's own pricing page, with the date you checked it. A customer surprised by a bill blames whoever built the system.
- **Customer-owned from day one.** Nothing the system needs belongs to the vendor or the prime. At handoff, remove the vendor's access and prove the system still works. That ends the vendor's liability cleanly.
- **Commit to two things only: the delivery date, and the hours a week.** Show the planned milestones, labelled as planned points rather than commitments. Say how quality is assured: pass marks, hard-case testing, customer testing, pilot, release on evidence, rollback, and proof at handoff.
- **Two kinds of hours, never mixed.** The engagement hours (the weekly budget the prime bid, and what I bill the prime) are outbound and settled at signing. The internal effort estimate is for planning only and never leaves the folder. How the billed hours divide between building, explaining, reviewing, confirming and selling is the vendor's business, and the AI assistant does not police it.
- **Never promise the AI's speed outbound.** Time the AI frees goes to more testing, hardening and agreed enhancements, never to an earlier promised date. A fast promise undercuts the hours and becomes the bar you are held to.
- **Outbound documents speak as the human lead alone.** I hold the contract. AI is a tool I use, disclosed so the customer can approve it, never a named party.
- **Under a prime, the customer's pages are the prime's offer, in the prime's voice.** I work behind the scenes for the prime. The customer pages never say "I" or name me, so the prime can lift them straight into its own proposal.
- **The version 2 list is the pipeline.** Every deferred change and every out-of-scope item is priced and kept.

## Checks from the team review

Before the proposal went out, the AI assistant ran a seven-role internal review over the whole engagement folder. These are the findings that apply to any integration engagement, written as checks to run next time. Each one cost a finding the first time.

| Check | Phase | What went wrong last time |
|:---|:---|:---|
| **Write an environment matrix:** what runs where (sandbox, production), when each moves, and who approves the move. Production goes live after the customer's security approval, never before | 6 | A production feed from the HR [Human Resources] system was due before the security approval, and would have run live over a holiday |
| **Design the promotion, not just "rehearse it."** List what is rebuilt and what is installed | 6 | Moving from sandbox to production was one line in a test gate |
| **Customer-owned source repository from the first spike.** The customer's admin deploys production | 6 | The integration code lived only on the vendor's own machine, with no handover path |
| **Check that every integration identity can SEE what it creates,** including restricted records | 6 | The integration could not read the restricted tickets it created, so checking by search would have created duplicates |
| **Verify by the stored key from the create response, never by search** | 6 | Search can lag behind a fresh create |
| **Close the build spec before coding:** worker, lease, job identity, a key formula that survives date changes, retry budget, timestamp window | 6 | Two engineers would have built it two ways, and one of the two created duplicates |
| **Design the alert carrier, outside the thing it watches.** A ticket in a monitored queue is the simplest | 6 | The heartbeat was checked by the job it watched, and nothing carried the alert |
| **Secrets that are shown only once (webhook keys) need a two-key rotation** | 6 | "Rotate the integration first" cannot work when a new key means a new webhook |
| **Build-time accounts reach the sandbox only, and the account enforces it, not the tool** | 7 | The scope said the AI had no production access, while the vendor lead's own token and browser had it |
| **The customer chooses how much access the vendor holds to sensitive systems,** with the pluses, minuses, setup and removal written out | 7 | The vendor holding a key to the HR system contradicted the scope; it became the customer's choice |
| **The access list starts with identity:** email and identity-provider accounts for the vendor and the test users, the same address in every tool | 7 | No row asked for it, and every other account depends on it |
| **Name who installs each app, and their admin level** | 7 | Nobody on the access list had the rights to install the app the design needed on the service desk platform |
| **Capacity table: count only the weeks the vendor works, and keep float before every blackout.** Budget zero hours in holiday periods; any holiday work is catch-up | 3, 8 | The plan had no float before a holiday and counted holiday weeks as working hours |
| **Name a chaser for customer inputs due while the vendor is away** | 7 | Customer inputs fell due in a week the vendor was away, with nobody named to chase them |
| **Pass marks: a rubric, a named grader, a sealed test set run only at the gates, and questions the system should decline** | 10 | The builder graded his own work against a test set he also tuned on |
| **The customer's own testing gets a script,** with entry and exit criteria and a defect owner | 10 | "Customer testing complete" was a milestone with no work item behind it |
| **Every platform fact that drives the design has a saved source,** or is listed as a spike | 1, 6 | Several design-critical claims had no source |

**The seven reviewers were one model in seven roles.** Treat their agreement as coverage, not proof. The outside reviews and the customer's own environment are the independent checks. [Multi-model review](multi-model-review.md) covers how to get those.

## Method sources

My own templates, read from the vendor's side: RACI, ADR, RAID [Risks, Assumptions, Issues, Dependencies], a kickoff checklist and a close-out, in [tpm-templates](https://github.com/ChefPlex/tpm-templates). The vendor and SOW [Statement of Work] material there is written for the buyer, so turn each check around. The [Change Impact](../change-impact/) method in this lab prices a change against the schedule.

**PMI [Project Management Institute] is the cross-check.** Consider every PMI process at the start and again mid-way, then include it or record why not.

## Starting a new engagement

**The rule that makes the folder safe to work in: only `outbound/` ever leaves.** Everything else may name the AI assistant, internal gates, effort estimates and the rate. Outbound documents are written for their reader, carry document control and a revision history, go out as PDF, and pass a leak check before they go.

**The skeleton.** The outbound documents are the reusable templates in the [Engagement Kit](https://github.com/ChefPlex/tpm-templates/tree/main/engagement-kit). Rename `-prime` to the prime's name.

```
<client>/
  README.md            status, parties, position, next step, the one rule
  outbound/            ONLY files that leave. Each has document control
    01-proposal-to-prime.md         the vendor to the prime, first person
    02-scope-of-services.md         the prime to its customer, in the prime's voice
    03-how-it-is-built.md           every component, where it lives and where it runs
    04-accounts-and-access.md       dated list, sent at signature
    05-change-request.md            customer form, hours only
    06-change-pricing-prime.md      prime only: hours times rate
    07-weekly-status.md             verdict first
    08-weekly-hours-prime.md        prime only
    issued/                         PDFs as sent, never edited
  execution/           internal: gate files, decisions, fast-start master, AI work plan
  architecture/        internal design, one file per version
  change-control.md    internal change process
  changes/             change log and the version 2 list
  proposal/            the email-thread versions and superseded drafts
  research/            vendor-documentation research, with saved sources
  review-prompts/      review briefs and prompts
```

**Voice.** Outbound documents are professional and plain, not consulting boilerplate. To the prime: first person, warm and direct. In the customer pages: the prime's voice, impersonal, short, plain, no contractions. Document control, revision history, assumption lists and milestone tables were my own practice long before AI.

**The invoice** (to the prime only, like 06 and 08). Each invoice shows: who it goes to, the period, my hours by week from the weekly hours report, the rate, the total, the entity and its tax details, and the payment terms. It goes with the hours report, at the cadence agreed in the contract. Decide the cadence and payment terms before work starts, so the proposal never goes out with "to be agreed" on payment. The first invoice sets the template.

**Close-out checklist** (phases 11 and 12). Each item has an owner and lands in the last gate file.

- [ ] LEAD · Final invoice sent to the prime, with the final hours report.
- [ ] LEAD · The vendor's access removed everywhere, and the system proven still working.
- [ ] LEAD · Signed acceptance and the critical-control sign-offs filed.
- [ ] LEAD + AI · The version 2 list handed to the prime, priced, with a note on the next proposal.
- [ ] AI · Lessons note written, and this playbook changed to match what happened.
- [ ] AI · Customer material removed from the vendor's working files, or kept only where the contract allows.

**Steps:**

1. Copy the skeleton. Replace the client name and the placeholders in `outbound/`.
2. Copy the phases table. Fill in the "what it looks like" column as the work happens.
3. At close, read this playbook against what actually happened and change it. That is phase 12.

---

*Maintained by [Eric White](https://www.linkedin.com/in/edwhite). Licensed under [CC BY 4.0](../LICENSE).*

**Part of the ChefPlex TPM portfolio** | Status: Active | [I need to… find the right document across all the repositories](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md) | [All repositories](https://github.com/ChefPlex)
