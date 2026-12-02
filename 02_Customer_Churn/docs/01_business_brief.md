# Business Brief

## Client

A telecom operator (fictional, from IBM's Telco Customer Churn sample data) that sells phone and internet service to residential customers, with optional add-ons such as online security, tech support and streaming.

## Problem

About one in four customers in the current snapshot has left in the last month. Every customer who leaves takes their monthly bill with them, and replacing them costs more than keeping them. The company knows churn is high but not:

- Which customers are most likely to leave
- How much recurring revenue that churn represents
- Which levers (contract terms, billing, services) are worth pulling first

## Strategic objectives

I organized the project around three pillars:

1. **Measure churn and its cost.** Churn rate, churned customers and the monthly recurring revenue (MRR) that walked out the door.
2. **Find the drivers.** Compare churn across contract, billing, services, demographics and tenure, and check which differences hold up once you control for the obvious confounders (mainly contract type).
3. **Prioritize retention.** Point to the segments where a retention action would protect the most revenue.

## Stakeholders

- **Retention / customer success** needs to know who to call first.
- **Product and pricing** need to know whether specific services or contract terms push customers away or keep them.
- **Executives** need a quick read on churn rate and revenue at risk.

## Deliverable

An interactive Power BI dashboard that:

- Shows churn rate, lost revenue and the main drivers on one screen
- A non-technical stakeholder can understand in under a minute
- Leads to concrete retention priorities (segments, contract offers, billing changes)

## A note on scope

This is a single snapshot, not a time series. `Churn` marks customers who left within the last month; there are no dates, no cancellation reasons and no history of price changes. The analysis can show which customer profiles churn more, but not why they left or how churn has trended over time. More on this in the limitations doc once the model is built.

This is a descriptive analysis in Power BI, not a predictive model. Where a pattern looks strong, I report it as an association, not as a cause.
