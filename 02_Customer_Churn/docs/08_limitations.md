# Known Limitations

What this dataset can and can't tell us, written down so nobody reads more into the dashboard than the data supports.

## It's one snapshot, with no dates

`Churn` marks customers who left "within the last month", but there's no date anywhere in the file: no signup date, no cancellation date, no billing history. That rules out:

- Churn trends over time (is it getting better or worse?)
- Cohort analysis by signup month
- Any check on whether a price change or a campaign moved churn

`Tenure` is the only time dimension, and it describes how long each customer had been around at the moment of the snapshot, not when things happened.

## Associations, not causes

Every pattern in the report is a difference in churn rates between groups. None of it proves that changing a variable would change churn. A few examples of why that matters here:

- **Add-ons look much stronger than they are.** Churn drops from 52.2% (no add-ons) to 5.3% (all six) among internet customers. But long-tenure customers accumulate add-ons, and long-tenure customers churn less anyway. Within the same tenure band the gap shrinks a lot: in the first year it's 59.0% (0–1 add-ons) vs 44.6% (4–6). The gradient is part add-ons, part tenure.
- **Electronic check and paperless billing** both go with higher churn even after controlling for contract type, but they could be markers of a type of customer (more digital, less attached) rather than causes. Switching someone's payment method won't necessarily keep them.
- **Fiber optic** churns more within every contract and tenure band, but the data can't separate price (fiber customers pay $91.50 on average vs $58.10 for DSL) from service quality.

To turn any of these into a decision, I'd want an experiment or at least data on the reasons customers give when they cancel.

## No cancellation reasons, complaints or usage

There's nothing on why customers left, support tickets, outages, data usage or competitor offers. The report can say *who* churns and *how much revenue* walks out with them, not *why*.

## MRR is approximated from the current bill

"MRR lost" is the sum of `MonthlyCharges` for churned customers: the monthly revenue that stops when they leave. It doesn't account for discounts, taxes, one-off charges or what each customer would have paid in future months. It's a good measure of relative impact between segments, less so as an exact revenue figure.

## Fictional data

This is IBM sample data for a fictional telecom, not a real company. The patterns are realistic and internally consistent, but the specific numbers shouldn't be quoted as industry benchmarks.

## Descriptive, not predictive

I didn't build a churn prediction model. The goal was to show where churn concentrates and what it costs, in a way a non-technical stakeholder can read. A scoring model (logistic regression or similar) would be a natural next step, but it's a different project.
