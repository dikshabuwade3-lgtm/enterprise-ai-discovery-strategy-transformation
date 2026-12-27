# Enterprise AI Readiness, Discovery, Strategy and Transformation

*I built this case study to show how I take an AI project from a first assessment to a plan that leaders can decide on. Halvern Pharma is a fictional (composite) company. All company figures, interviews, survey answers and quotes are simulated. Company figures are based on public data where it exists.*

**Start here:** [Steering committee deck (15 slides, PDF)](presentation/steering_committee_deck.pdf) · [Full report (102 pages, PDF)](report/enterprise_ai_transformation_report.pdf) · [Business case model (Excel)](model/ai_transformation_business_case.xlsx)

**Short summaries:** [Part 1, Discovery](01_discovery.md) · [Part 2, Strategy](02_strategy.md) · [Part 3, Transformation](03_transformation.md)

## The question

Halvern is a global company with 60,000 staff and $40 billion of revenue. It has 28 main AI uses, but only 8 are live. Where should it invest first, what has to change to make AI work, and is it worth funding? The [issue tree](images/exhibit_02_issue_tree.png) shows how the question was broken down.

## The answer

The recommendation is to invest first in **next best action (NBA)**, an AI tool for the US sales team. Each week, NBA analyses the latest data on healthcare professionals (HCPs), such as doctors, and recommends which HCP each sales rep should contact next, and how. The potential is high, but the effect on sales has not been proven yet. The investment should therefore be released in stages, starting with a six-month first step.

| Part | What the case shows |
| --- | --- |
| **Discovery** | • Halvern scores 2.4 out of 5 on AI readiness<br>• A small pilot of next best action (NBA) already runs on one brand, but in 2025 sales reps acted on only 38% of its suggestions<br>• Reps say the suggestions give no reason and are hard to reach, so NBA has to be redesigned before it is rolled out |
| **Strategy** | • Of six options, next best action (NBA) scores highest on value, but it is not ready yet<br>• In the new weekly process, every suggestion comes with a reason, and people keep control at four points<br>• The target architecture adds seven new parts to Halvern's shared systems<br>• The full investment is $58.6 million over five years, divided into four stages<br>• If every stage succeeds, the net present value (NPV) is $13.7 million |
| **Transformation** | • The US commercial team owns next best action (NBA), with support from a central AI hub<br>• Each stage must prove its results before the next budget is released<br>• Only the first stage, $1.7 million for six months, is up for approval now<br>• 13 AI controls and training for every rep support the roll-out |

## Part 1. Discovery: where does Halvern stand?

- **Evidence:** the findings come from 24 leadership interviews, four workshops and two surveys, one with 312 staff and one with 236 sales reps. All of this data is simulated.
- **AI readiness:** eight business functions were scored on six capabilities, such as data, talent and technology. IT is the most ready, with 3.0 out of 5. Legal and compliance is the least ready, with 1.8.
- **Pain points:** in the pilot, reps often skipped the next best action (NBA) suggestions. They said that the reason was not clear, the visit was already planned, the tool was hard to reach, or the suggestion did not fit their goals.

<img src="images/exhibit_03_readiness_heatmap.png" alt="Readiness heatmap: eight functions by six capabilities" width="720">

**Read more:** [Part 1 summary](01_discovery.md) · report pages 6 to 17

## Part 2. Strategy: where should it start, and is it worth it?

### Where to start

- **Use case prioritisation:** six options in US commercial were compared on value and feasibility. Next best action (NBA) scored highest on value, with 4.50 out of 5.
- **What holds it back:** the main systems are not connected, and nobody on the team is responsible for NBA yet. That is why the first step prepares the ground before anything is built.

<img src="images/exhibit_10_commercial_prioritisation.png" alt="Prioritisation matrix: six US commercial options by value and feasibility" width="720">

### How it will work

- **Process design:** today, reps follow a plan that is fixed every quarter. In the new process, next best action (NBA) suggests the next step every week, and every response from a doctor improves the next suggestion.
- **People stay in control:** brand teams set the goals and limits (H1), reps accept or dismiss each suggested visit or call (H2), only approved content is used (H3), and results are reviewed every week (H4).
- **Architecture and data:** [seven new parts](images/exhibit_17_target_architecture.png) sit on Halvern's shared systems. A [data model with 12 tables](images/exhibit_19_data_model.png) links visits, emails, prescriptions and consent to one record per doctor.
- **Buy or build:** the preferred route is to build NBA with a partner on a licensed engine. Buying a ready-made tool is also possible, and supplier quotes will help to decide between the two.

<img src="images/exhibit_13_future_process.png" alt="Future process: a weekly loop with four points where people keep control" width="720">

### What it costs and what it is worth

The full plan costs $58.6 million from 2027 to 2031. If every stage works, it is worth $13.7 million more than it costs, in today's money (after-tax NPV). See the [headline results](images/exhibit_20_headline_results.png) and the [business case](02_strategy.md#does-it-pay-back).

**Read more:** [Part 2 summary](02_strategy.md) · report pages 17 to 55

## Part 3. Transformation: how does Halvern get there?

- **Roadmap:** the plan runs in four stages, from the first step in January 2027 to the full roll-out in 2030. The [roadmap picture](images/exhibit_26_roadmap.png) shows every step.
- **Operating model:** the US commercial team owns NBA and runs it. A central AI hub supports this team, and the other AI teams, with a shared platform, common standards and risk reviews.
- **AI governance:** 13 controls keep NBA safe, and each one has an owner. Legal, privacy, medical and safety teams sign their rules before anything is built.
- **Change management:** every rep gets 16 hours of training. Field champions in each region and coaching by managers help reps use the tool in their daily work.

<img src="images/exhibit_29_operating_model.png" alt="Target operating model: one hub and four domain teams" width="720">

**Stage-wise budget:** each stage must prove its results before the next budget is released.

| Stage | What happens | Main proof needed | Budget |
| --- | --- | --- | --- |
| **1. First step**<br>Jan to Jun 2027 | Ten people gather the facts. Nothing is built | Rules are signed, and the pilot result and supplier quotes are in | $1.7M |
| **2. Build and pilot**<br>Jul 2027 to Jun 2028 | Next best action (NBA) is tested in 150 sales territories | Reps act on at least 45% of suggestions | $9.2M |
| **3. Randomised test**<br>Jul 2028 to Jun 2029 | 750 territories with NBA are compared with 750 without | Sales rise enough to pay for the roll-out | $15.0M |
| **4. Roll-out**<br>Nov 2029 to 2030 | The other 750 territories join | Benefits are on track for 2031 | $32.7M |

The effect on sales has not been proven yet. That is why only the first step is up for approval now.

**Read more:** [Part 3 summary](03_transformation.md) · report pages 55 to 87

## How this project was made

*A simulated consulting case study.*

1. Picked the business question
2. Created a fictional pharma company
3. Collected industry data from published reports
4. Simulated the client data: company files, surveys, interviews and workshops
5. Built the Excel model, report and deck

| | Where it comes from |
| --- | --- |
| **Data** | • **Company data** is simulated. This covers Halvern's revenue, costs and sales team, as well as the interviews, workshops and surveys. See the [data files](client_data).<br>• **Industry data** comes from [published reports](references.md): drug market size from IQVIA, profit margins and cost of capital from NYU Stern, sales rep access to doctors from ZS and Veeva, and AI adoption and value from McKinsey, BCG and Gartner. |
| **Methods** | • **The methods** are standard in consulting: AI maturity models (Gartner, Cisco), the 10-20-70 rule (BCG) and scoring ideas by value and feasibility.<br>• **Frameworks and tools used:** issue tree, AI maturity assessment, 2x2 prioritisation matrix, as-is and to-be process maps, fishbone diagram, value driver tree, entity relationship diagram, build-buy-partner analysis, NPV with scenario and sensitivity analysis, power analysis, target operating model, RACI, stage gates, ADKAR and risk register.<br>• **The sources** are named beside the industry figures in the report. |

## Files

| File | Contents |
| --- | --- |
| [Steering committee deck (PDF)](presentation/steering_committee_deck.pdf) | 15 slides: what the committee is asked to approve, the evidence, the new process, the plan and the seven decisions |
| [Report (PDF)](report/enterprise_ai_transformation_report.pdf) | 102 pages: executive summary, three parts, 32 exhibits, supporting analysis and references |
| [Part 1, Discovery](01_discovery.md)<br>[Part 2, Strategy](02_strategy.md)<br>[Part 3, Transformation](03_transformation.md) | A short summary of each part of the report, with the main pictures |
| [Business case model (Excel)](model/ai_transformation_business_case.xlsx) | The numbers behind the stage-wise budget: 37 inputs, each marked as published, company figure or assumption, with three scenarios and 15 checks |
| [Client data](client_data) | Simulated Excel and Word files with the Halvern data used in the report |
| [references.md](references.md) | Published sources behind the methods and the industry figures |

## Using the model

Open the Inputs sheet and set cell E4 to 1 (downside), 2 (base) or 3 (upside). The BusinessCase, Funding and Options sheets follow that choice. Read the test sizing and the chances of success with the base case (2). Blue cells are inputs. Every line on the Checks sheet should read OK.
