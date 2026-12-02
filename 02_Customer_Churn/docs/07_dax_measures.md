# DAX Measures

Every measure lives in the `_Measures` table. As in Maven Market, they're built in layers, and each layer has expected values (calculated independently from the raw CSV) to check against before building the next one on top.

## Layer 1 — Base measures

```dax
Customer Count = COUNTROWS ( Dim_Customer )

Churned Customers =
CALCULATE ( [Customer Count], Dim_Customer[Churn] = "Yes" )

Retained Customers =
CALCULATE ( [Customer Count], Dim_Customer[Churn] = "No" )

Total MRR = SUM ( Dim_Customer[MonthlyCharges] )

MRR Lost =
CALCULATE ( [Total MRR], Dim_Customer[Churn] = "Yes" )
```

**Expected values (no filter):** Customer Count = 7,043 · Churned Customers = 1,869 · Retained Customers = 5,174 · Total MRR = $456,116.60 · MRR Lost = $139,130.85

MRR here means the sum of current `MonthlyCharges`. For churned customers it's the monthly revenue that stops when they leave.

## Layer 2 — Rates and averages

All divisions use `DIVIDE()`, so an empty filter shows a blank instead of an error.

```dax
Churn Rate = DIVIDE ( [Churned Customers], [Customer Count] )

% MRR Lost = DIVIDE ( [MRR Lost], [Total MRR] )

Avg Tenure = AVERAGE ( Dim_Customer[Tenure] )

Avg Monthly Charge = AVERAGE ( Dim_Customer[MonthlyCharges] )
```

**Expected values (no filter):** Churn Rate = 26.54% · % MRR Lost = 30.50% · Avg Tenure = 32.37 months · Avg Monthly Charge = $64.76

**Expected with `Churn` on rows:** Avg Tenure 17.98 (Yes) vs 37.57 (No) · Avg Monthly Charge $74.44 (Yes) vs $61.27 (No)

`% MRR Lost` is higher than `Churn Rate` because churned customers pay more per month on average. The customers leaving are worth more than the average customer.

**Context checks:**
- `Contract` on rows → Churn Rate 42.71% / 11.27% / 2.83%
- `Payment_Type` on rows → 15.98% Automatic / 34.67% Manual
- `SeniorCitizen` on rows → 23.61% No / 41.68% Yes

## Layer 3 — Service measures

These count through `Fact_Services`, which holds one row per customer × service. Filtering `Dim_Customer[Churn]` inside `CALCULATE` flows down the relationship to the fact, so no bidirectional relationship is needed.

```dax
Service Customers = COUNTROWS ( Fact_Services )

Service Churned =
CALCULATE ( COUNTROWS ( Fact_Services ), Dim_Customer[Churn] = "Yes" )

Service Churn Rate = DIVIDE ( [Service Churned], [Service Customers] )

Subscribers =
CALCULATE ( [Service Customers], Fact_Services[Status] = "Yes" )
```

With `Dim_Service[Service_Name]` on the axis and `Fact_Services[Status]` in the legend, `Service Churn Rate` gives the churn of customers who have each service vs those who don't, in one chart. Filter out `Not eligible` on that visual.

**Expected values:** Service Customers = 56,344 (no filter) · Subscribers = 23,685

Churn rate among subscribers (`Status = "Yes"`), by service:

| Service | Subscribers | Churn rate |
|---|---|---|
| Phone service | 6,361 | 26.71% |
| Multiple lines | 2,971 | 28.61% |
| Online security | 2,019 | 14.61% |
| Online backup | 2,429 | 21.53% |
| Device protection | 2,422 | 22.50% |
| Tech support | 2,044 | 15.17% |
| Streaming TV | 2,707 | 30.07% |
| Streaming movies | 2,732 | 29.94% |

Even before deeper analysis, there's a clear split: security and tech support subscribers churn at about half the base rate, while streaming subscribers churn above it.

## Layer 4 — Share and comparison against the total

```dax
% of Customers =
DIVIDE (
    [Customer Count],
    CALCULATE ( [Customer Count], ALLSELECTED ( Dim_Customer ) )
)

% of MRR Lost =
DIVIDE (
    [MRR Lost],
    CALCULATE ( [MRR Lost], ALLSELECTED ( Dim_Customer ) )
)

Churn Rate vs Overall =
[Churn Rate] - CALCULATE ( [Churn Rate], ALLSELECTED ( Dim_Customer ) )
```

`ALLSELECTED`, not `ALL`, for the reason learned in Maven Market: the slicers on the page live on `Dim_Customer`, and `ALL(Dim_Customer)` would remove them too, so the "total" would always be the whole base instead of the filtered group. `ALLSELECTED` clears only the breakdown the visual adds and keeps the slicers.

**Expected with `Contract` on rows:** % of MRR Lost = 86.86% / 10.15% / 2.99% (month-to-month concentrates almost 87% of the lost revenue) · Churn Rate vs Overall = +16.2 / −15.3 / −23.7 pp

**Check with a slicer:** with `InternetService = Fiber optic`, `% of Customers` by `Contract` must add up to 100%, not to Fiber's share of the whole base.

## Format strings

Set on the measure, not on each visual:

| Measures | Format |
|---|---|
| Counts | `#,0` |
| Total MRR, MRR Lost | `$#,0` |
| Avg Monthly Charge | `$#,0.00` |
| Churn Rate, % MRR Lost, Service Churn Rate, % of Customers, % of MRR Lost | `0.0%` |
| Churn Rate vs Overall | `+0.0%;-0.0%;0.0%` (shown as percentage points) |
| Avg Tenure | `0.0` |

## Naming convention

Same as the first project: measures without a table name (`[Churn Rate]`), columns always with their table (`Dim_Customer[Churn]`).
