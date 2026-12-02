# Conclusions

Every number here comes from the Power BI model with no filters applied: 7,043 customers in a single snapshot. For what this data can't tell us, see [`08_limitations.md`](08_limitations.md).

## The headline

| KPI | Value |
|---|---|
| Customers | 7,043 |
| Churned customers | 1,869 |
| Churn rate | 26.54% |
| MRR lost | $139,131 |
| % of MRR lost | 30.50% |
| Avg tenure: churned vs retained | 18.0 vs 37.6 months |
| Avg monthly charge: churned vs retained | $74.44 vs $61.27 |

- **Revenue loss is worse than the churn rate suggests.** 26.5% of customers left, but they took 30.5% of monthly revenue with them. The customers leaving pay more than the ones staying.
- **Most churn happens early.** Churned customers had been around for 18 months on average, against 38 for those who stayed.

## Contract

| Contract | Churn rate | Share of lost MRR |
|---|---|---|
| Month-to-month | 42.71% | 86.86% |
| One year | 11.27% | 10.15% |
| Two year | 2.83% | 2.99% |

- **Contract type is the biggest single split in the data.** Month-to-month customers churn 15× more than two-year customers, and they account for almost 87% of the lost revenue.
- That also means every other comparison has to be checked *within* contract type, because month-to-month customers are overrepresented in most high-churn groups.

## Payment and billing

- **Electronic check stands out, and it isn't just a contract effect.** Within month-to-month contracts it churns at 53.7%, against 31.6–34.1% for the other three methods. The same gap shows up in one-year (18.4% vs 6.8–10.3%) and two-year contracts (7.7% vs 0.8–3.4%).
- **"Manual vs automatic" is the wrong grouping.** Mailed check is also manual, and it churns like the automatic methods (31.6% in month-to-month). The problem is electronic check specifically.
- **It isn't only a fiber thing either.** Half of fiber customers pay by electronic check, but among month-to-month customers *without* fiber it still churns at 37.8% vs 23.9% for the rest.
- **Paperless billing** goes with higher churn in every contract type (48.3% vs 31.5% in month-to-month).

## Services

- **Fiber optic is where the revenue goes.** 41.9% churn overall, and 82.2% of all lost MRR. Within month-to-month contracts it's 54.6% vs 32.2% for DSL, and it stays well above DSL in every tenure band (70.2% vs 42.5% in the first year). Fiber customers pay $91.50 a month on average vs $58.10 for DSL. Whether the problem is price or service quality, this data can't say.
- **Online security and tech support go with much lower churn.** Among internet customers, 14.6% churn with online security vs 41.8% without, and 15.2% vs 41.6% for tech support. The gap holds within month-to-month contracts (about 30% vs 51%).
- **Streaming doesn't help.** Streaming subscribers churn at about 30%, close to non-subscribers (33.5%). Within month-to-month contracts they actually churn more (50.6% vs 43.8%).
- **More add-ons, less churn, but tenure explains a good part of it.** The headline gradient (52.2% with no add-ons → 5.3% with all six) mixes two things: add-ons and how long the customer has been around. Within the same tenure band the difference is much smaller (see limitations).

## Customer profile and tenure

| Segment | Churn rate |
|---|---|
| Senior citizens | 41.68% (vs 23.61%) |
| No partner | 32.96% (vs 19.66%) |
| No dependents | 31.28% (vs 15.45%) |
| Female / Male | 26.92% / 26.16% |

- **The first year is the danger zone.** 47.4% churn in months 0–12, falling to 9.5% after four years.
- **Senior citizens churn at almost twice the rate** of everyone else. Customers without a partner or dependents also churn more. Gender makes no difference.
- **One group concentrates half the problem.** Month-to-month customers in their first year are 1,994 customers (28% of the base) with a 51.4% churn rate, and they account for **49.1% of all lost MRR** ($68,301 a month).

## What I'd do with this

1. **Focus retention on month-to-month customers in their first year.** That's half the lost revenue in one well-defined group. An onboarding program and an incentive to move to a one-year contract before month 12 are the obvious things to test.
2. **Find out what's going on with fiber.** It's 82% of the lost revenue. The next step isn't a dashboard, it's cancellation reasons, support tickets and a price comparison with competitors.
3. **Test bundling online security and tech support for new fiber customers**, with a control group. The association is strong and holds within contract type, but only an experiment would show whether offering them actually keeps people.
4. **Nudge electronic check users toward automatic payment.** It's cheap to try. I'd measure it as a test, though: electronic check might just be a marker of customers who were already less committed.
