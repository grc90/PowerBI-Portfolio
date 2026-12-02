# Data Model

The raw data is one flat table (7,043 rows × 21 columns). Most of it is already at the right grain (one row per customer), so it stays as a customer dimension. The one part that doesn't fit is the block of eight Yes/No service columns, which I unpivoted into a fact table.

## Why not keep it completely flat?

Page 3 asks the same question eight times: *do customers who have this service churn less than those who don't?* In wide format, that means eight separate visuals or eight pairs of measures. In long format, one measure sliced by service and status answers it in a single chart, and the same chart works with any other filter.

The rest of the columns (contract, payment, demographics, tenure, charges) are one value per customer, so splitting them into separate dimensions would add joins without answering anything new.

## Model diagram

```
Dim_Customer (7,043 rows)
├── CustomerID (PK)
├── Gender, SeniorCitizen, Partner, Dependents
├── Tenure, Tenure_Bucket
├── PhoneService, InternetService, Num_Addons
├── Contract, PaperlessBilling, PaymentMethod, Payment_Type
├── MonthlyCharges, Charge_Bucket, TotalCharges
├── Churn
      │
      └─── 1:* ─── Fact_Services  (56,344 rows: 7,043 × 8 services)
                        │
                        └─── *:1 ─── Dim_Service (8 rows)

_Measures (measure table, no relationships)
```

Both relationships are one-to-many and single-direction (Dim → Fact). No bidirectional filtering.

There's no date table: the dataset has no dates at all (see the note on scope in the brief).

## Tables

### `Dim_Customer`

One row per customer, with every attribute used for segmentation plus the churn flag.

| Column | Type | Notes |
|---|---|---|
| `CustomerID` | Text (PK) | From raw `customerID` |
| `Gender` | Text | Female, Male |
| `SeniorCitizen` | Text | Recoded from 0/1 to No/Yes |
| `Partner`, `Dependents` | Text | Yes/No |
| `Tenure` | Integer | Months as a customer (0–72) |
| `Tenure_Bucket` | Text | 0-12, 13-24, 25-48, 49-72 months |
| `PhoneService` | Text | Yes/No. Also in `Fact_Services`; kept here because it decides eligibility for `MultipleLines` |
| `InternetService` | Text | DSL, Fiber optic, No |
| `Num_Addons` | Integer | Count of the 6 internet add-ons the customer has (0–6) |
| `Contract` | Text | Month-to-month, One year, Two year |
| `PaperlessBilling` | Text | Yes/No |
| `PaymentMethod` | Text | 4 methods |
| `Payment_Type` | Text | Automatic (bank transfer, credit card) or Manual (electronic check, mailed check) |
| `MonthlyCharges` | Decimal | Current monthly bill |
| `Charge_Bucket` | Text | Up to $35, $35-$70, $70-$90, Over $90 |
| `TotalCharges` | Decimal | Cumulative billed; 0 for the 11 customers with `Tenure = 0` |
| `Churn` | Text | Yes/No |
| `Tenure_Bucket_Sort`, `Charge_Bucket_Sort`, `Contract_Sort` | Integer (hidden) | Sort-by columns so buckets appear in logical order |

### `Fact_Services`

Unpivoted from the 8 service columns. One row per customer × service.

| Column | Type | Notes |
|---|---|---|
| `CustomerID` | Text (FK → Dim_Customer) | |
| `ServiceID` | Integer (FK → Dim_Service) | 1–8 |
| `Status` | Text | Yes, No, Not eligible |

`Not eligible` replaces both `No internet service` and `No phone service`. For a given service only one of them can apply, so they mean the same thing: the customer couldn't buy it.

### `Dim_Service`

| ServiceID | Service_Name | Service_Group |
|---|---|---|
| 1 | Phone service | Phone |
| 2 | Multiple lines | Phone |
| 3 | Online security | Protection & support |
| 4 | Online backup | Protection & support |
| 5 | Device protection | Protection & support |
| 6 | Tech support | Protection & support |
| 7 | Streaming TV | Streaming |
| 8 | Streaming movies | Streaming |

`Service_Group` lets Page 3 compare protection/support services against streaming without listing services by hand in DAX.

### `_Measures`

An empty table that holds every measure, so the Fields pane stays tidy. Same approach as Maven Market.

## Design decisions

- **`InternetService` stays in `Dim_Customer`, not in `Fact_Services`.** It isn't a Yes/No service; it's a type with three values (DSL, Fiber optic, No) and it's also what decides whether the six add-ons are available. Putting it in the fact would mix two different kinds of status in one column.
- **`Not eligible` is a separate status, not folded into `No`.** Customers without internet can't buy online security. If they counted as "No", the add-on comparison would mix low-churn non-internet customers (7.4%) into the "doesn't have it" group and make the add-ons look less protective than they are.
- **Integer `ServiceID` as the key.** Same reasoning as the campaign key in Maven Market: faster relationships, and service names can be renamed in `Dim_Service` without touching the fact.
- **Buckets are built in Power Query, not in DAX.** The definition of a bucket is a modeling decision and should live in one place.
- **Bucket thresholds come from the data.** `Charge_Bucket` uses the quartiles of `MonthlyCharges` ($35.50, $70.35, $89.85), rounded to $35 / $70 / $90 so the labels read naturally. `Tenure_Bucket` uses yearly cut-offs for the first two years, where churn concentrates, and wider bands after that.
- **`Payment_Type` groups the four payment methods into Automatic vs Manual.** It's the question behind the electronic check pattern: does churn follow the specific method or the fact that the customer has to pay by hand every month?
- **The service filter doesn't flow back to customers.** Relationships are single-direction, so a `Fact_Services` filter (e.g. "has tech support") doesn't filter `Dim_Customer`. That's intentional: service-level questions are answered with the service measures in `07_dax_measures.md`, which already count churn through the dimension. It keeps the model free of bidirectional relationships and the ambiguity they bring.
