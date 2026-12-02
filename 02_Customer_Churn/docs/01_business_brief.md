# Business Brief

## Client

A telecom operator that sells phone and internet service to residential customers, with optional add-ons like online security, tech support and streaming. The company is fictional: the data is IBM's Telco Customer Churn sample.

## Problem

About one in four customers in this snapshot left in the last month. Each one takes their monthly bill with them, and winning a new customer costs more than keeping an existing one. The company knows churn is high. What it doesn't know is:

- Which customers are most likely to leave
- How much recurring revenue that churn represents
- Which levers (contract terms, billing, services) to pull first

## Strategic objectives

I organized the project around three pillars:

1. **Measure churn and what it costs.** Churn rate, churned customers, and the monthly recurring revenue (MRR) that went out the door with them.
2. **Find the drivers.** Compare churn across contract, billing, services, demographics and tenure, and keep only the differences that survive once the obvious confounder (mainly contract type) is controlled for.
3. **Prioritize retention.** Point to the segments where a retention effort would protect the most revenue.

## Stakeholders

- **Retention / customer success** needs to know who to call first.
- **Product and pricing** need to know whether specific services or contract terms drive customers away or keep them.
- **Executives** need a quick read on churn rate and revenue at risk.

## Deliverable

An interactive Power BI dashboard that:

- Shows churn rate, lost revenue and the main drivers on one screen
- A non-technical stakeholder can understand in under a minute
- Leads to concrete retention priorities (segments, contract offers, billing changes)

## A note on scope

This is a single snapshot, not a time series. `Churn` marks customers who left within the last month. There are no dates, no cancellation reasons and no price history. So the analysis can show which customer profiles churn more, but not why they left or whether churn is getting better or worse. The details are in [`08_limitations.md`](08_limitations.md).

It's also a descriptive analysis in Power BI, not a predictive model. Even where a pattern looks strong, I report it as an association, not a cause. That distinction matters more in this project than in most, and it comes up again in the conclusions.
