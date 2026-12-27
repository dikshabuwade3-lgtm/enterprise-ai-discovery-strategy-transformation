# Part 2: Strategy

[Back to README](README.md) · Full detail: report PDF, pages 17 to 55

## The answer

Next best action (NBA) has the highest value score among six US commercial areas, but it is not ready yet.

NBA is an AI tool for the US sales team. Each week, it recommends which healthcare professional (HCP), such as a doctor, each sales rep should contact next, and how. It turns a fixed quarterly call plan into a weekly loop of ranked suggestions, with reps in control of their own visits.

If every stage succeeds, the plan has a net present value (NPV) of $13.7 million after tax. NPV is the value of all five years in today's money. The plan pays back only if sales of the brands in scope ($10.6 billion a year) rise by more than 0.36%. No test has shown that yet.

## Where to invest in US commercial

| Area | Yearly profit if fully used | Value | Feasibility | Result |
| --- | --- | --- | --- | --- |
| Next best action (NBA) | $76M to $152M | 4.50 | 2.80 | Build feasibility first |
| Content supply chain | $95M to $158M | 4.25 | 2.85 | Build feasibility first |
| Sales operations and targeting | Not estimated | 3.25 | 4.00 | Priority, ready now |
| Patient services | Not estimated | 2.75 | 2.10 | High risk, needs a risk review first |
| Insights and analytics | Not estimated | 2.50 | 4.15 | Quick win |
| Market access and pricing | Not estimated | 2.25 | 2.40 | Not a priority |

- **Why prepare NBA first:** it has the highest value score and a pilot is already running. The work it needs, one ID per HCP and tagged content, also helps content and targeting.
- **Why content is still open:** it could be worth about as much, and the scores are close. But nobody has checked the possible savings at Halvern yet. The first step estimates them, and the committee compares the two in June 2027.
- **What about a smaller field force?** A 10% cut looks better on paper, with an NPV of $64.4 million before severance. But a fall of only 0.35% in sales would wipe it out, so the report does not recommend it.

![Prioritisation matrix: US commercial areas by value and feasibility](images/exhibit_10_commercial_prioritisation.png)

## What changes

- **Today:** reps follow a plan fixed each quarter. Emails go out on a separate calendar. Results come back once a month. In the pilot, reps acted on only 38% of the next best action (NBA) suggestions. They say that the reason for a suggestion is not clear, the visit was already planned, the tool is hard to reach, or it conflicts with their goals.
- **Future state:** every week the NBA engine scores HCP signals and suggests one next action per HCP. Rep actions go to the CRM with a short reason. Digital actions go to marketing automation. Every response comes back as a new signal.

![To-be process map: a weekly loop with four human control points](images/exhibit_13_future_process.png)

- **People keep control at four points:** brand teams set the goals and contact limits (H1), reps accept or dismiss each suggested visit or call (H2), only approved content is used (H3), and results are reviewed every week (H4).
- **Digital messages work differently.** Reps do not approve each one. Automatic checks block any message without consent, approved use, approved content or room under the contact cap, or if the HCP has an open safety report or medical question.

## What has to be built

The next best action (NBA) engine sits on Halvern's shared systems. The programme adds seven new parts, shown in blue:

- **Four components:** the HCP 360 data product (one joined record per HCP), the NBA engine, content matching and the gen AI pre-call co-pilot.
- **Three supporting parts:** the send controls with a consent check, the safety screening and the results dashboard.

![Target architecture: seven new parts on shared systems](images/exhibit_17_target_architecture.png)

**One HCP record links all the data.** Visits, emails, prescriptions and consent all join through the same HCP ID. The data model has 12 tables. Two are new: one stores each suggestion, and the other stores what happened to it. The weekly review and the randomised test both need them.

![Entity relationship diagram: HCP data model with 12 entities](images/exhibit_19_data_model.png)

**Who builds it:** the preferred route is a partner-led build on a licensed engine, which keeps the logic and the data with Halvern. The CRM supplier's own module is a serious alternative. Quotes in the first step decide between them. No engine or build contract is signed before the decision at the end of June 2027.

**Why not just buy a tool?** Halvern may still do that. But a supplier already runs the 2025 pilot, and reps acted on only 38% of its suggestions. Data, rules, training and proof stay Halvern's job with any tool. The process and data design are the requirements that every supplier quotes on. If Halvern buys, the supplier's engine replaces that part of the design, and the costs are updated.

## From full use to the business case

If every suggestion were used, extra sales could reach $106 million to $212 million a year. The base case takes the low end and assumes that reps act on half of the suggestions. That gives $53 million of extra sales, $38 million of gross profit and $24 million of profit after yearly run costs in 2031.

![Value bridge](images/exhibit_09_value_bridge.png)

## Does it pay back

All NPV figures are after tax.

| Result | Amount |
| --- | --- |
| NPV in the base case, if every stage succeeds | $13.7 million |
| Five-year cost | $58.6 million before tax, with a 10% contingency |
| Rise in sales needed to break even | 0.36% of $10.6 billion of sales in scope |
| Payback | 2030 |
| NPV if the test shows no effect and Halvern stops | -$17.6 million |
| NPV in the worst case, if everything goes wrong and nobody stops | -$78.7 million |
| NPV in the best case, if every assumption turns out well | $152.4 million |

- **The sales effect matters most.** Between its low and high estimate, the rise in sales at full use changes NPV by $75 million. The 1% behind the base case is a McKinsey estimate for a different tool, not proof.
- **Use matters next.** If reps act on 60% of suggestions, NPV is $23.7 million. At 38%, the average of the 2025 pilot, it is $1.7 million. At 35.8%, the rate in the last quarter of 2025, the plan loses $0.5 million.
- **Costs matter too.** No supplier has quoted yet. All costs can rise by 38% before NPV falls to zero. If they double, it is -$22.6 million.
- **Waiting is cheap.** If the whole plan starts a year later, NPV falls by about $1.0 million. If costs start on time but benefits come a year late, it falls by $22.7 million. So it is better to start later and ready.
- **The whole plan is not safe to approve today.** The $13.7 million assumes that every stage succeeds. The plan pays back only if the chance that the tool works is about 77% or higher. At an even chance it is worth about -$6.9 million. So the report asks only for the first step.
- **The case is cautious.** It leaves out any value after 2031, any benefit in the year a territory goes live, and about $33 million a year of freed field time.

![Tornado chart](images/exhibit_23_tornado.png)

[Previous: Part 1, Discovery](01_discovery.md) · [Next: Part 3, Transformation](03_transformation.md)
