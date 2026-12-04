# First Principles

**Status:** 🚧 In progress

To improve a PMO, you need two things first: why it was created, and where its setup has drifted from that purpose. You cannot close the gap until you can name it.

## Why a PMO exists

**Who.** A CTO or CIO with more programs, projects and portfolios than one person can follow, and more program, project and portfolio managers than one leader can manage directly.

**What.** The executive hands that work to an office. PMI's lexicon describes a PMO as an entity tasked with "centralizing activities related to the management of portfolios, programs, and/or projects." It is the bridge between the company's strategy and the work that delivers it, and it does that job in six parts:

- **Strategic alignment.** Every portfolio, program and project supports the company's goals, rather than running in its own silo.
- **Standardization.** Repeatable methods, shared templates and common tools, so work is delivered the same way and can be read the same way.
- **Resource optimization.** People, money and technology tracked across all of the work, so no team becomes a bottleneck and none is over-allocated.
- **Transparency and reporting.** Leadership sees the health, measures, budget and timeline of every program in one format.
- **Risk and cost management.** Roadblocks found early, budgets kept on track, and a record of how past problems were solved, so the next team does not start from zero. The [knowledge base](knowledge-base.md) is that record.
- **Coaching and mentoring.** Project and program managers grow through training, guidance and shared practice, which also keeps them. See [Project, Program and Portfolio](three-levels.md) and [Heard, and Followed Through](heard-and-followed-through.md).

**Why.** It is a delegation of oversight. The executive cannot watch alignment, capacity, health, risk and cost across every program alone, or grow every manager running it, so an office does that work for them. For risk in particular, it is easy to call this a risk transfer, but PMI uses "transference" for "shifting the impact of a threat to a third party," such as an insurer or a contractor. When ownership moves inside an organization, PMI's term is escalation, and escalation moves risk up, not down. Handing oversight down to a PMO is delegation. The executive is still accountable. What the PMO takes on is the work: keeping the work aligned, seeing where capacity is short, reporting the same way every time, getting risk and cost managed early, and developing its own people.

**When and where.** Usually when the portfolio outgrows one leader's attention, and usually inside the technology organization the executive runs.

**How.** Through common methods and reporting, a view of capacity across all of the work, common risk and cost management, a practice that develops its managers, and a seat at the table where work is started, stopped and funded.

Improvement starts by recovering that original mandate. An inherited PMO usually still does some of the six well and has drifted from others. For each one, ask what the PMO was set up to own, then ask what it is able to own today. The gap between the two is the work to do. The people who confirm whether it closed are the PMO's [stakeholders](stakeholders.md).

## The PMO needs its own charter

A PMO is a piece of work like any other, so it needs a charter like any other. PMI's lexicon gives each level its own: a project charter "formally authorizes the existence of a project," a program charter "links the program to the organization's strategic objectives," and a portfolio charter "authorizes and specifies the portfolio structure." The PMO's charter does the same for the office.

Write it the way you would write any charter, using the [Program Charter Template](https://github.com/ChefPlex/tpm-templates/blob/main/program-charter-template.md), and add what is specific to a PMO: its mission, what it does and does not do, the governance tiers, its one hard lever, the money ledger, the criteria for changing course on the improvement work, and the date the charter is reviewed. The sponsor signs it. The [playbook](playbook.md) puts the signed charter at day 90. [The PMO Charter](pmo-charter.md) is a fill-in version, section by section.

A PMO that is not getting the support it needs often has no charter, or one written for a mandate that has since changed. Rewriting it is the most direct way to recover where the PMO was meant to go.

## The three constraints

Every request to a PMO comes with three constraints, which PMI calls **scope, time and cost.** A team brings you people and money, which is the cost, and asks for something organized, which is the scope, within a certain time. The classic project triangle varies by source (quality and performance sometimes take the place of scope), but the request a PMO actually receives is usually framed in these three.

When the teams a PMO serves want more from it, start with time. If work is not finishing on the agreed dates, that is the likely cause. There may be others, but it is the best place to begin.

## Reading red, yellow and green

Red, yellow and green describe the health of a portfolio, a program or a project. This is my own heuristic for reading them over time, not a published standard:

| Pattern | What it probably means |
|:---|:---|
| Green all the time | It was given more time, money or people than it needed |
| Yellow all the time | It was not given enough |
| Red | It is blocked, and needs a decision or intervention now |
| Mostly green, sometimes yellow | Healthy. The constraints are being fully used |

The aim is not a wall of green. A program that is always green probably has more time, money or people than it needs, and the portfolio could use that room elsewhere. A program that leans yellow now and then, because someone chose to optimize for time, money or people, is working as intended.

The closest established method is Critical Chain buffer management. Its "fever chart" plots how much of a project's buffer has been used against how much of the work is complete. Using buffer is expected: green needs no action, the middle zone needs a look, and red requires corrective action ([Marris](https://www.critical-chain-projects.com/videos/theory/the-fever-chart-explained-by-philip-marris)).

**Before you read anything into the colours, check two things.**

- **Do the colours match the data?** Constant green can also mean the colour and the data have drifted apart: green on the outside, red on the inside. This usually comes from unclear thresholds or pressure to show green, not from the person reporting. Sample the data behind the green before you conclude a program is over-resourced. The [operating model](operating-model.md) already says to check the data before it goes upward.
- **Are the thresholds objective?** If one manager calls red at a 10% slip and another at 25%, the pattern means nothing. Agree what drives each colour first. The [Program Status Reporting Framework](https://github.com/ChefPlex/program-reporting-frameworks/blob/main/program-status-reporting-framework.md) sets the definitions, requires a path to green for every yellow or red, and holds that a program should never go from green to red without a yellow in between.

## Net present value for everything in flight

While improving the PMO, put a net present value on every current portfolio, program and project. The point is to give each one a fair, comparable case for continuing, in Finance's own terms. Where Finance does not trust the PMO, the project managers or the engineers to spend money well, every funding decision stalls. A value Finance can check, built on assumptions Finance agreed, is how that trust is rebuilt.

PMI's portfolio standard frames this step as a review of the "inventory of work": work that is not aligned with strategy, or is unlikely to deliver its intended value, is closed. Its tool is a weighted scoring model, with return on investment as a measure, and it never names NPV. So use NPV as one input to a scoring model, beside strategic fit and risk, not as the only test. The [step-by-step method](npv-method.md) shows the people who own the work how to produce it.

Two limits to state up front:

- **Early numbers are unreliable.** In a study of new-product portfolios, Cooper, Edgett and Kleinschmidt found that "financial data are simply too unreliable during the course of a project, especially in the earlier phases when prioritization decisions are most needed" ([source](https://macsphere.mcmaster.ca/bitstream/11375/5432/1/fulltext.pdf)). Show ranges, not a single figure, and do not let a spreadsheet look more certain than its inputs.
- **Mandatory work has no revenue case.** Security, regulatory and run-the-business work is done because it must be. Put it in its own category, and make its case with the cost of doing nothing, as in the [Executive Investment Framework](https://github.com/ChefPlex/program-reporting-frameworks/blob/main/executive-investment-framework.md). For the rest, pair NPV with the cost of delay in the [money ledger](operating-model.md#the-money-ledger).

## Re-baseline once, with a learning margin

If most work is missing its dates, re-baseline everything. Start by making sure every piece of work has a charter at the right weight for its tier in the [operating model](operating-model.md#governance-tiers): a full charter for tier 1, a short one for tier 2, a plan with a named owner for tier 3. Where one is missing or stale, [one recorded conversation](charter-in-a-conversation.md) produces a draft to work from, and doubles as the check that the work is still worth doing with the people, money and time it has. This sits in tension with the NPV section: you are proving value while also giving yourself room. That is deliberate. The re-baseline is the start of a learning period, while the PMO finds out what the work actually takes.

**Give yourself 10 to 20 percent latitude on time** while you learn. Hold it outside the baseline, as what PMI calls a management reserve: time set aside beyond the schedule baseline and released "for unforeseen work." Inside the baseline it would quietly become the plan. Then hold it to these rules:

- **Do it once, and document it.** The GAO's schedule guide treats re-baselining as rare, limited to new or reduced scope or a formal replan, and warns that it wipes out historical variance ([GAO-16-89G](https://www.gao.gov/assets/gao-16-89g.pdf)). Keep the old baseline, so the history survives.
- **Put change control on the new one.** A baseline revised after every change stops being a useful reference.
- **Measure the latitude itself.** Track how much of the 10 to 20 percent each program uses. IT projects carry a fat tail: in Flyvbjerg and Budzier's study of 1,471 IT projects, one in six was a "Black Swan," with "a cost overrun of 200%, on average, and a schedule overrun of almost 70%" ([source](https://arxiv.org/abs/1304.0265)). A flat margin will cover the typical program and miss those.
- **End the learning period on a date.** Replace the flat percentage with ranges drawn from each team's own history. GAO sets schedule contingency the same way, from risk analysis at a chosen level of confidence rather than a fixed percentage.

## Sources

- PMI, *Lexicon of Project Management Terms*, version 5.0 (members' login), entries for project management office, risk transference, risk escalation and management reserve. Read 2026-10-13.
- PMI, *The Standard for Portfolio Management*, fourth edition (2017), sections on validating the portfolio and on evaluation.
- Flyvbjerg and Budzier, "Why Your IT Project May Be Riskier Than You Think," [abstract](https://arxiv.org/abs/1304.0265).
- Cooper, Edgett and Kleinschmidt, portfolio management in new product development, [working paper](https://macsphere.mcmaster.ca/bitstream/11375/5432/1/fulltext.pdf).
- GAO, *Schedule Assessment Guide*, [GAO-16-89G](https://www.gao.gov/assets/gao-16-89g.pdf).

## Related

- [The 90-Day Playbook](playbook.md)
- [Operating Model](operating-model.md)
- [What the Evidence Says](evidence.md)
