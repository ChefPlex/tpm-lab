# Change Control, From the Vendor's Side

**Status:** 🚧 In progress

**Bottom line:** a delivery vendor does no added work until the change is written, sized, priced and signed by two people. The vendor raises the change itself, early, and sizes it within 2 business days. Anything not done now is priced and kept on the V2 [version 2] list, which is the vendor's pipeline. After acceptance, every change is T&M [Time and Materials].

[Method](method.md) answers how far one more change moves the finish date and what it costs. It is written for the buyer. This page is the process a vendor runs once a change is asked for, so that it never does unpriced work and is never blamed for a date the customer moved. Use the method for the sizing. Use this page for everything around it.

## Who is who

| Party | Role in a change |
|:---|:---|
| **Customer** | Asks for the change. Its sponsor approves scope and dates |
| **Prime** | Holds the customer contract and sets the price the customer pays. Its owner approves the price. On a direct contract, the vendor is the prime |
| **Vendor** | Does the work. Writes, sizes and logs every CR [Change Request] |

**Name the contract model before you write anything about hours.** On a fixed bid, the customer bought a defined scope for a defined window. It does not hold a bank of hours to spend as it likes, so "a few more hours" means nothing. Anything outside the scope is a change that gets re-bid.

## The rules

1. **The baseline is the scope.** Anything outside it is a CR, sized before work starts. A verbal "one small thing" from the customer's staff gets *"happy to, let me size it"*, never unpaid work. Say this at kickoff, because the customer's own staff are the usual source.
2. **The vendor raises CRs early, itself.** Scope creep, a late dependency, or a surprise (a plan tier, a missing test environment, a new platform feature worth a change of course) each becomes a written CR the day it is seen. A change the vendor finds and prices the same day reads as control. One found at invoice time reads as an overrun.
3. **Sized within 2 business days.** The customer decides within an agreed window after it receives the priced CR. With no decision, work continues on the baseline and the CR goes to the V2 list.
4. **Two signatures before any work.** The customer sponsor approves scope and dates in writing. The prime approves the price. Work starts on the second signature, not the first.
5. **Customer-caused delays are logged the same day.** Every customer dependency (an account, a test environment, a data extract, a decision) has a due date agreed at kickoff. When one is late, the vendor tells the prime that day and logs it. No approval is needed: it is a fact. The vendor's weekly hours continue and go to work that is not blocked. The end date moves only by written agreement.
6. **The customer sees hours. The prime sees hours times rate.** See the next section.
7. **Deferred and out-of-scope items are priced and kept.** Each goes on the V2 list with hours and run cost, so the next proposal starts from numbers, not guesses. The V2 list is the pipeline.
8. **A change freeze before release.** Set a date after which no new scope is approved. A CR raised after it goes to the V2 list. Defect fixes are not new scope and continue.
9. **Acceptance is one event, inside the contract, before the end date.** Not a clock per deliverable. **Any change after acceptance is T&M**, agreed separately.

## Who sees what

Two forms, never one form with a line to delete. One forgotten deletion exposes the prime's cost base.

| Audience | Sees | Never sees |
|:---|:---|:---|
| **Customer** | The change, the **hours** it adds, its effect on the end date, its run cost after handoff, the prime's price | The vendor's rate, any figure for the vendor's time, internal effort estimates |
| **Prime** | Everything above, plus **the vendor's hours × the vendor's rate** | Internal effort estimates |

The vendor sets only what it charges the prime. What the prime charges the customer is the prime's business.

## The process

![Flowchart of change control. A requested change is written down, sized within 2 business days, checked for security triggers, priced, and offered as options: add or swap, absorb, or defer. No work starts until every needed signature is in, and deferred changes go to the version 2 list.](images/change-control.png)

| Step | What happens | Who | Clock |
|:---|:---|:---|:---|
| 1. Write it down | One paragraph: what changes, who asked and why, needed by when. Logged with a CR number | Vendor | The day it is seen |
| 2. Size it | Hours added or saved, float used, fixed dates crossed, using [method](method.md) steps 2 to 5. Add the customer's run cost after handoff | Vendor | 2 business days |
| 3. Check the triggers | Does it touch security or access? If so, the customer's security approver signs too, whatever its size | Vendor | With the sizing |
| 4. Price it | The prime sets the customer price from the vendor's hours | Prime | The prime's call |
| 5. Offer options | Add, swap, defer to V2, or absorb (below) | Vendor drafts, prime sends | With the price |
| 6. Decide | Approved, rejected, or deferred to V2 | Customer sponsor and prime | Agreed window |
| 7. Work starts | Only after every needed signature | Vendor | Second signature |
| 8. Report | The CR appears in the weekly hours report, with hours this week, hours to date and the forecast | Vendor | Weekly |

## The options

| Option | What it means | Who signs |
|:---|:---|:---|
| **Add** | Take it. Hours are added and the date may move | Customer sponsor and prime |
| **Swap** | Take it and drop scope of the same size, from a cut order written in advance | Customer sponsor and prime |
| **Defer to V2** | Not now. Sized and kept on the V2 list | Customer sponsor |
| **Absorb** | Done inside existing work at no charge. Only if it is within scope, adds no hours, moves no date and hits no security trigger. Listed in the weekly status with a running total | Prime, on the vendor's sizing |
| **Reduce** | Less work than planned. The hours go to other agreed work. Reported to the prime | Vendor, reported to the prime |

**Security triggers** need the customer's security approver whatever the size: a new data source or field read, a new data destination or export, a new AI tool or connector, a wider scope for any service account, or any change to who may approve access.

**Never traded away by a CR:** the approval controls, the customer's ownership of every account, and the handoff.

## Change log template

One row per CR, from the baseline on. Nothing is built from a row until its Decision column says Approved.

| ID | Raised | Type | Raised by | Scope affected | Change | Hours | Date impact | Run cost after handoff | Option | Decision | Approved by (customer · prime) |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| CR-001 | | | | | | | | | | | |

Type is one of: **Customer request** · **Customer-caused delay** (no approval needed; the dates move) · **Discovered** (plan tier, environment, platform change).

**V2 list**

| Item | Source | Hours | Run cost | Notes |
|:---|:---|:---|:---|:---|
| | | | | |

## Worked example

**Fictional.** A vendor is building a new-hire onboarding workflow on the service desk platform for a fictional customer, through a prime. Fixed bid, a 12-week window, 35 hours a week. The change freeze is the end of week 9. The vendor has 8 hours of float before the freeze.

**Week 4. A late dependency.** A test account in the HR [Human Resources] system was due at the end of week 3. It has not arrived. The vendor tells the prime that day and logs CR-002. No approval is needed. The vendor's hours that week go to the ticket forms, which are not blocked. The account arrives two days later. The record shows why the data work started late.

**Week 5. A request in the chat tool.** The customer's IT [Information Technology] lead asks: "Can the workflow also message the new hire's manager on day one?" The vendor answers *"happy to, let me size it"* and logs CR-003 the same day.

- **Sizing, next business day:** 6 hours. It fits in the 8 hours of float, so the end date holds, but 6 of the 8 hours are spent. It reads the manager field from the HR system, which is a new field read: **a security trigger.**
- **Customer form:** 6 hours added, no effect on the end date, no run cost, security review needed.
- **Prime form:** the same, plus 6 hours × the vendor's rate.
- **Options:** add, or defer to V2. Absorb is not allowed: it adds hours and hits a trigger.
- **Decision:** the customer sponsor, the customer's security approver and the prime all sign. Work starts on the last signature.

**Week 10. After the freeze.** The IT lead asks for a second language in the welcome message. It is new scope after the freeze, so it goes to the V2 list, sized at 10 hours.

**After acceptance.** The customer asks for a report on onboarding times. Acceptance has happened, so it is T&M, quoted separately.

| ID | Raised | Type | Raised by | Scope affected | Change | Hours | Date impact | Run cost after handoff | Option | Decision | Approved by (customer · prime) |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| CR-002 | Week 4 | Customer-caused delay | Vendor | HR data load | Test account 2 days late | 0 | Data work starts 2 days late; end date holds | None | n/a | Logged | n/a |
| CR-003 | Week 5 | Customer request | IT lead | Day-one notices | Message the manager on day one | +6 | None; 6 of 8 float hours used | None | Add | Approved | Sponsor and security · Prime |
| CR-004 | Week 10 | Customer request | IT lead | Welcome message | Second language | +10 | n/a | None | Defer to V2 | Deferred (after freeze) | Sponsor |

| Item | Source | Hours | Run cost | Notes |
|:---|:---|:---|:---|:---|
| Second language in the welcome message | CR-004 | 10 | None | Raised after the freeze |
| Onboarding time report | After acceptance | Quoted as T&M | Small | Quoted separately |
| Leavers and role changes | Baseline out-of-scope | Not sized yet | Not sized yet | Size before the V2 proposal |

The V2 list now holds three priced or named items. That is the start of the next proposal, written by the customer's own requests.

## Keep it current

Log every CR, including the absorbed ones and the delays. Report hours before anyone asks: the prime should never be surprised by an invoice. Review the V2 list each month and size anything still marked "not sized yet".

Examples are illustrative. Nothing here describes a specific employer's or client's systems or figures.
