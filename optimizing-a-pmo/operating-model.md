# Operating Model

**Status:** 🚧 In progress

## The lever

Without a lever, a PMO can only produce reports, and reports alone do not change outcomes. Name one lever in the charter in the first month. For example: no commitment on the riskiest tier is accepted until its dependencies are signed by the teams that will deliver them, and the portfolio review can stop or delay a program on that tier. That is a gate. Call it one, and keep it to that tier. The lesson from companies that removed central review bodies is not to gate everything, not that a gate is never right.

## The money ledger

A CFO will ask what this returns. Agree a ledger with Finance and review it every quarter.

| Line | What it counts |
|:---|:---|
| PMO cost | The office's own fully loaded annual cost |
| Capacity freed | Work stopped or merged through portfolio decisions, and time, money or people released from work that stays green because it was given more than it needed, at loaded engineering cost |
| Cost of delay | On the five biggest programs, estimated the way Finance and Product agree to |
| Spend avoided | Commitments not made, vendors not engaged, duplicate work stopped |
| Data still flowing | Capitalization and audit evidence confirmed intact |

Targets on the PMO's own measures are fine. Targets on team delivery metrics are not: once a measure becomes a target, people steer the number instead of the result. Even the PMO's own measures can be gamed, so pair each one with a definition someone outside the PMO checks.

## Governance tiers

| Tier | Typical work | Governance |
|:---|:---|:---|
| 1 | Regulatory, security-critical, payments, multi-year platform change; five or more teams; hard to reverse | Charter, sponsor, the gate, dependency records, a readiness review (also a gate), a decision log. The PMO owns the evidence trail; the control owner keeps the approval |
| 2 | Cross-functional; three or more teams, or a scarce shared team | Short charter, a named owner, a dependency list, the monthly portfolio review |
| 3 | One or two teams; easy to reverse | The team's plan, a named owner, visible in the portfolio view |
| 4 | One team, local | Nothing from the PMO |
| V | Delivered by a vendor or contractor | Contract milestones, acceptance criteria, change control and a named internal owner. Team ownership does not transfer to a fixed-price vendor |

Meet internal audit and security in the first week. Regulated change still needs documented approval by an authorized person, so self-service checklists replace approvals only where no outside party requires one.

## Dashboards and comparisons

- **Keep one portfolio view with red, yellow and green.** Change what drives the colour: forecast against the team's own history, dependency age, decisions overdue, risks past their trigger date, and spend against budget. Read the colours as a pattern over time, as in [First Principles](first-principles.md#reading-red-yellow-and-green). Run it beside the old dashboard for a quarter before retiring the old one. If the dashboard goes first, the people who still need that information will rebuild it in their own spreadsheets, and the data splits.
- **Make the portfolio view self-serve, built on the knowledge base.** With the status reports, charters, risks and decisions in the [knowledge base](knowledge-base.md), AI can build a view for almost any question: a dashboard for one portfolio, one partner group or one risk, or talking points for an executive before a review. Anyone who needs a view builds it themselves, from the same sources, instead of waiting on the PMO. This is how the reporting scales, and it gives each [stakeholder](stakeholders.md) the view it needs without a new report for each one. Every number still shows its source.
- **Compare groups on forecast reliability, not output.** Does each group hit its own forecasts, and does its stated confidence come true about as often as it says? Ranking teams on output pushes them to optimize the ranking instead of the result.
- **No targets on team delivery metrics.** Trends, owned by the teams, shown at team level. The full set of measures, and which carry targets, is in [Measuring a PMO](metrics.md).
- **Check the data before it goes upward.** Sample the tracker data and publish the error rate before any automated status reaches leadership.
- **Start with conversations, not integrations.** Build the data pipeline once you know which numbers matter.

## Risk and cost

Risk and cost oversight is one of the six reasons a PMO exists ([First Principles](first-principles.md#why-a-pmo-exists)), so it gets its own mechanism, not a line inside a status report.

- **Risks as short records:** the risk, its owner, how likely and how bad, the response, and the date by which it turns into an issue if nothing is done. Each program keeps its own.
- **Cross-program risks go to the portfolio review.** A risk that appears in two or more programs, or that one program cannot manage alone, is raised there with one owner and a date. That is the delegated oversight at work: the executive hears about it before it lands.
- **Budget against plan for tiers 1 and 2.** Spend against the budget in the charter, every month, using Finance's numbers, with the forecast to completion shown as a range. A program trending over its range is a decision for the portfolio review, not a surprise at close.
- **Keep the record.** Closed risks, what was tried and what worked go into the [knowledge base](knowledge-base.md), so the next program starts from them.

## Capacity, dependencies and decisions

- **Capacity in layers:** run-the-business, regulatory and security, committed, discretionary, and a protected buffer for unplanned work at the team's own historical rate. Count skills on teams, not interchangeable headcount. Leave slack on purpose: wait times climb sharply as people approach full load.
- **Every new yes names what it displaces.** That turns capacity from a gate into a visible trade.
- **Dependencies as short records:** what is needed, from whom, by when, the committed date, confidence, the fallback, the decision date, and the clock for escalation. Measure what the record costs teams and drop fields no decision depends on. When the same dependency keeps failing, look for the interface or ownership split behind it.
- **Decisions with one owner and a date,** a decision log, and a rule that reopening a decision needs new information. Updates lead with the decision: what we see, what it means, the options, the recommendation, who decides and by when.

## Mechanisms

Hold every recurring ritual to one test: a tool, that people actually use, that someone inspects, with the results changing the next round. Give each one an owner and an expiry date.

| Mechanism | Purpose | Keep it light by |
|:---|:---|:---|
| Weekly delivery review | Decisions on blocked work | Only items that need a decision; written first |
| Monthly portfolio review | Trades, the gate on the riskiest tier, cross-program risks and budget against plan | Every new yes names what it displaces; only risks that cross programs or need a decision |
| Quarterly planning | Commit against real capacity | A fast path for small, reversible work, so it does not have to ride on a big initiative |
| Readiness review | Launch safety on the top two tiers | It is a gate; say so |
| Correction of errors | Learn from misses | Actions with an owner and a due date, never blame |
| Mechanism audit | Retire mechanisms that no longer pay for themselves | Quarterly; something gets retired every time |

The model has to pass its own test: for each mechanism it adds, it removes a meeting or a report.

## People and roles

- Define the TPM role by the outcome it keeps true across teams and the decisions it brings, rather than by tracking work on behalf of engineering managers.
- Competencies: technical fluency, written decision framing, dependency and risk reasoning, influence, financial literacy, coaching and vendor management.
- Build a career ladder for the role from the start.

## AI in the PMO

My view: any major function in a company that is not looking for ways to scale and work more efficiently with AI is a dead function, and a PMO is no exception. So the PMO uses AI deliberately, and calls out where it does: in the knowledge base, in the self-serve portfolio view, in drafting charters and status, and in each entry of the AI use register below.

Automate summaries of validated data only, and show the source of every number. A local productivity gain is not a system gain, so measure delivery for the whole system. Fix or retire a process that is not working before automating it.

Start with what the PMO already holds. In the first 30 days, load its status reports, charters, decks and post-mortems into an AI notebook or private LLM that cites its sources, and use it as the PMO's memory from then on. See [The PMO Knowledge Base](knowledge-base.md).

The PMO is also the natural owner of AI governance in delivery. It already holds the register, the gates and the portfolio view, so AI use fits the setup it runs rather than needing a new committee:

- **An AI use register.** Every activity where AI does part of the work, with four fields: its tier, from human-only to AI-only ([AI Execution Tiers](https://github.com/ChefPlex/ai-automations/blob/main/frameworks/ai-execution-tiers.md)), a named owner, the tool, and the gate, meaning who can stop it.
- **A review at each tier change.** Moving an activity toward more AI is a decision with an approver, not something that drifts there.
- **A regular read of the gates.** A gate that has never stopped anything has not been tested. Ask when each one last fired.

## Maturity

1. **Reporting:** collects status. Partners see it mainly as a reporting step.
2. **Coordinating:** runs dependencies and meetings. Partners work with it when they need to.
3. **Predictable:** forecasts hold and capacity is visible. Trusted for dates.
4. **Decision-making:** brings trade-offs early and owns the portfolio view. Sought out for hard programs.
5. **Learning:** finds the systemic causes of delay and removes them, including its own mechanisms.

Stopping at level 3 or 4 can be the right call when the business moves faster than optimizing pays back. These levels are a working frame, not a researched scale.
