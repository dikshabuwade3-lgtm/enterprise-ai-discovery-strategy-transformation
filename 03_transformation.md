# Part 3: Transformation

[Back to README](README.md) · Full detail: report PDF, pages 55 to 87

## The answer

The plan builds next best action (NBA) and rolls it out in four stages. Each stage must prove its results before the next budget is released. Only the first step, $1.7 million for January to June 2027, is up for approval now. The largest risks are about people and proof, not technology.

NBA is an AI tool for the US sales team. Each week, it recommends which healthcare professional (HCP), such as a doctor, each sales rep should contact next, and how.

## Roadmap and stage gates

There are four decision points, or stage gates: G0 to G3. At each one, the steering committee decides to continue, fix or stop.

| Stage | What happens | Money, before tax |
| --- | --- | --- |
| First step, January to June 2027 | Ten people gather the facts. A small check shows if today's next best action (NBA) suggestions lead to extra visits. Nothing is built | $1.7 million, asked for now |
| Build and pilot, July 2027 to June 2028 | The NBA engine is built and tested in 150 territories from November 2027. If the CRM has to change, it changes in this stage | $9.2 million, released at G0 |
| Randomised test, July 2028 to June 2029 | 750 territories with NBA are compared with 750 without | $15.0 million, released at G1 |
| Roll-out, November 2029 to 2030 | The other 750 territories join in three waves by May 2030 | $32.7 million to the end of 2031, released at G2 |

![Roadmap](images/exhibit_26_roadmap.png)

These are the main criteria at each gate. The full list is in section 6.2 of the report.

| Gate | When | Main criteria |
| --- | --- | --- |
| G0 | End of June 2027 | The result of the 2025 pilot is reported. Sales noise is measured and low enough for the test. One quote for the CRM supplier's module and at least two for a partner build are in. The CRM decision is made. Legal, privacy, medical and safety rules are signed. The content option is estimated |
| G1 | End of April 2028 | At least 45% of suggestions done within 14 days. At least 95% of HCP records matched. No message without consent. Every safety report passed on within one business day |
| G2 | September 2029 | Sales rise, with 90% confidence. The measured rise is large enough to cover the money still to be spent. At least 45% of suggestions done, with clean controls |
| G3 | End of 2030 | Benefits on track for 2031. The HCP data is reused by a second use case |

If G0, G1 or G2 is missed, there is at most one extension. After that the plan stops. If G3 is missed, the plan is corrected before any new money. The gen AI co-pilot gets its own decision at G2.

## How the sales effect is measured

- **The pilot is too small to measure sales.** With 150 territories in each group, it can show only a rise in sales of about 1.6% or more. So G1 checks use, data and controls, not sales.
- **The randomised test is the proof.** With 750 territories in each group, it can show a rise of about 0.72%, if sales noise is 5%. Noise means how much sales growth differs between territories by chance. Nobody has measured it yet, so the first step does.
- **The test is not perfect.** If the base case is true, it has a 74% chance of a clear go. One extension of six months raises this to 86%, but moves the roll-out and lowers NPV to $11.0 million.
- **The design avoids common traps.** Territories are drawn at random, balanced by region, brand mix and past sales growth. Every territory counts in the group it was drawn into. The engine, the CRM and pay do not change during the test, and sales goals follow the same rules in both groups.
- **One measure throughout.** The test uses net sales growth of the brands in scope: units sold times the average net price. The business case uses the same measure.
- **Finance reports the result,** with an independent statistician. So nobody judges their own work.

![Power analysis: smallest rise in sales that the test can show](images/exhibit_28_power_curve.png)

## Operating model and governance

The US commercial head owns next best action (NBA) through a team that sits in commercial. A central AI hub supplies the platform, the standards and the risk review to every domain team. The steering committee sets the priorities and releases the budget at each gate.

![Target operating model: one hub and four domain teams](images/exhibit_29_operating_model.png)

- **Risk tiers:** the whole engine is medium risk, including its digital messages. The gen AI pre-call co-pilot is high risk, because it writes text that reps use in conversations with HCPs. Nothing written by AI goes straight to an HCP.
- **Controls:** 13 controls built on the NIST AI Risk Management Framework, each with an owner, a frequency and evidence.
- **Safety:** reps report side effects themselves within one business day. As a second net, notes, replies and co-pilot text are screened.
- **Regulation:** a US map covers FDA promotion and safety reporting rules, the PhRMA Code, the opt-out programme for prescribing data (AMA PDRP), Open Payments, the Anti-Kickback Statute, CAN-SPAM, state privacy laws and HIPAA. Halvern's legal and compliance teams confirm it before the pilot.
- **Change:** an adoption plan based on ADKAR, 16 hours of training per rep, field champions in every region and coaching by managers. People and process take $27.0 million, about 51% of the five-year cost before contingency.

## Risks

The report lists 17 risks, each with an owner and a response. The largest is that reps do not act on the next best action (NBA) suggestions. Next come a rise in sales that is too small to break even, sales data too noisy to measure, benefits that arrive late, territories that overlap and a legal team with too much work.

![Risk heat map](images/exhibit_30_risk_heat_map.png)

## The first step: January to June 2027

1. **January:** name the product owner and the core team. Finance confirms the money already set aside. The CIO and CFO bring two options for platform funding.
2. **February to May:** in the 118 pilot territories, a random half of the HCPs get no suggestions. This shows if suggestions lead to extra visits.
3. **By the end of March:** finance reports the result of the 2025 pilot.
4. **By the end of April:** sales noise and the overlap between territories are measured.
5. **By the end of May:** rules are signed, supplier quotes are in and the content option is estimated.
6. **By 11 June:** the CIO brings a CRM decision.
7. **30 June:** the steering committee decides to continue, fix or stop.

[Previous: Part 2, Strategy](02_strategy.md)
