# Known Limitations

What this dataset can and can't tell us. I wrote it down so nobody reads more into the dashboard than the data supports, me included.

## It's one snapshot, with no dates

`Churn` marks customers who left "within the last month", but there isn't a single date in the file: no signup date, no cancellation date, no billing history. That rules out:

- Churn trends over time (is it getting better or worse?)
- Cohort analysis by signup month
- Any check on whether a price change or a campaign moved churn

`Tenure` is the only time dimension. It says how long each customer had been around when the snapshot was taken, not when anything happened.

## Associations, not causes

Every pattern in the report is a difference in churn rates between groups. None of it proves that changing one variable would change churn. Three examples of why that matters here:

- **Add-ons look much stronger than they are.** Among internet customers, churn drops from 52.2% (no add-ons) to 5.3% (all six). It's a striking number, and I almost led with it. But long-tenure customers pile up add-ons over time, and long-tenure customers churn less anyway. Within the same tenure band the gap shrinks a lot: in the first year it's 59.0% (0–1 add-ons) vs 44.6% (4–6). So the gradient is partly add-ons and partly tenure.
- **Electronic check and paperless billing** both go with higher churn even after controlling for contract type. They could still be markers of a certain kind of customer (more digital, less attached) rather than causes. Switching someone's payment method won't necessarily make them stay.
- **Fiber optic** churns more in every contract type and tenure band, but the data can't separate price (fiber customers pay $91.50 on average vs $58.10 for DSL) from service quality.

Before turning any of these into a decision, I'd want an experiment, or at least the reasons customers give when they cancel.

## No cancellation reasons, complaints or usage

There's nothing on why customers left: no support tickets, outages, data usage or competitor offers. The report can say *who* churns and *how much revenue* leaves with them, not *why*.

## MRR is approximated from the current bill

"MRR lost" is the sum of `MonthlyCharges` for churned customers, meaning the monthly revenue that stops when they go. It ignores discounts, taxes, one-off charges and whatever each customer would have paid in later months. It works well for comparing impact between segments, less well as an exact revenue figure.

## Fictional data

This is IBM sample data for a made-up telecom, not a real company. The patterns are realistic and consistent with each other, but the specific numbers shouldn't be quoted as industry benchmarks.

## Descriptive, not predictive

I didn't build a churn prediction model. The goal was to show where churn concentrates and what it costs, in a way a non-technical stakeholder can read. A scoring model (logistic regression or similar) would be a natural next step, but that's a different project.
