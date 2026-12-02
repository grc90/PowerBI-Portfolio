# Power Query Pipeline

Same two-layer structure as in Maven Marketing: a staging layer that holds every data quality fix, and a model layer that reads from staging and shapes the tables. Every query below is complete M code. The PBIP in [`powerbi/`](../powerbi/) already contains exactly this code, plus the relationships, the sort-by columns and the measures from [`07_dax_measures.md`](07_dax_measures.md), so opening `customer_churn.pbip` and refreshing is enough. I keep the steps written out here anyway, so the model can be rebuilt by hand and every decision is visible.

## Architecture

```
PARAMETER
  RawDataPath              ← full path to the CSV

STAGING LAYER (load disabled)
  Src_TelcoChurn           ← raw import, every column as text
  Stg_TelcoChurn_Clean     ← all data quality fixes, final types

MODEL LAYER (load enabled)
  Dim_Customer             ← references Stg_TelcoChurn_Clean
  Fact_Services            ← references Stg_TelcoChurn_Clean, unpivots 8 service columns
  Dim_Service              ← inline table (8 rows)
  _Measures                ← empty table for measures
```

## What I did differently this time

Two things from the first project bothered me enough to change them.

- **The file path is a parameter.** In Maven Marketing the Excel path was hardcoded in the source query, so anyone cloning the repo had to dig it out and edit it. Here it lives in `RawDataPath`, which you change once in *Manage Parameters*.
- **Types are set with an explicit `en-US` culture.** My Power BI runs in `es-ES`, where the decimal separator is a comma. The CSV uses a dot. A plain type change reads `29.85` as `2985`, with no error to warn you. Passing `"en-US"` to `Table.TransformColumnTypes` makes the conversion work the same on any machine, whatever its regional settings.

## Query 0 — `RawDataPath` (parameter)

If you cloned the repo somewhere else, change this value in *Transform data → Manage Parameters* before refreshing. Its M:

```m
"C:\Users\grc90_ma6gnj\OneDrive\Documents\GitHub\PowerBI-Portfolio\02_Customer_Churn\data\raw\WA_Fn-UseC_-Telco-Customer-Churn.csv" meta [IsParameterQuery = true, Type = "Text", IsParameterQueryRequired = true]
```

## Query 1 — `Src_TelcoChurn`

**Load disabled.** Raw import with headers promoted. Every column stays as text. With automatic type detection off, nothing gets converted with the wrong culture before the staging layer sees it.

```m
let
    Source = Csv.Document(
        File.Contents(RawDataPath),
        [Delimiter = ",", Columns = 21, Encoding = 65001, QuoteStyle = QuoteStyle.Csv]
    ),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars = true])
in
    #"Promoted Headers"
```

## Query 2 — `Stg_TelcoChurn_Clean`

**Load disabled.** Applies every fix from [`03_data_quality.md`](03_data_quality.md) and sets the final types.

```m
let
    Source = Src_TelcoChurn,
    // los 11 vacios son clientes con tenure 0 que todavia no facturaron: va 0, no null
    #"Fill Blank TotalCharges" = Table.TransformColumns(
        Source,
        {{"TotalCharges", each if Text.Trim(_) = "" then "0" else _, type text}}
    ),
    #"Recode SeniorCitizen" = Table.TransformColumns(
        #"Fill Blank TotalCharges",
        {{"SeniorCitizen", each if _ = "1" then "Yes" else "No", type text}}
    ),
    #"Rename Columns" = Table.RenameColumns(
        #"Recode SeniorCitizen",
        {{"customerID", "CustomerID"}, {"gender", "Gender"}, {"tenure", "Tenure"}}
    ),
    #"Set Column Types" = Table.TransformColumnTypes(
        #"Rename Columns",
        {
            {"CustomerID", type text}, {"Gender", type text}, {"SeniorCitizen", type text},
            {"Partner", type text}, {"Dependents", type text}, {"Tenure", Int64.Type},
            {"PhoneService", type text}, {"MultipleLines", type text},
            {"InternetService", type text}, {"OnlineSecurity", type text},
            {"OnlineBackup", type text}, {"DeviceProtection", type text},
            {"TechSupport", type text}, {"StreamingTV", type text},
            {"StreamingMovies", type text}, {"Contract", type text},
            {"PaperlessBilling", type text}, {"PaymentMethod", type text},
            {"MonthlyCharges", type number}, {"TotalCharges", type number},
            {"Churn", type text}
        },
        "en-US"
    )
in
    #"Set Column Types"
```

| Step | Purpose |
|---|---|
| `Fill Blank TotalCharges` | The 11 `" "` values become `"0"` (new customers, not billed yet). Done while the column is still text, so the type change that follows never sees a blank |
| `Recode SeniorCitizen` | `"1"`/`"0"` → `"Yes"`/`"No"`, like every other flag |
| `Rename Columns` | Consistent PascalCase for the three lowercase headers |
| `Set Column Types` | Explicit type for every column, with `en-US` culture |

**Check after this step:** 7,043 rows; `TotalCharges` has no errors and no nulls; the column profile shows `MonthlyCharges` between 18.25 and 118.75. If you see 1,825 or 11,875, the culture argument is missing.

## Query 3 — `Dim_Customer`

```m
let
    Source = Stg_TelcoChurn_Clean,
    #"Add Num Addons" = Table.AddColumn(
        Source, "Num_Addons",
        each List.Count(List.Select(
            {[OnlineSecurity], [OnlineBackup], [DeviceProtection],
             [TechSupport], [StreamingTV], [StreamingMovies]},
            each _ = "Yes"
        )),
        Int64.Type
    ),
    #"Add Tenure Bucket" = Table.AddColumn(
        #"Add Num Addons", "Tenure_Bucket",
        each if [Tenure] <= 12 then "0-12 months"
        else if [Tenure] <= 24 then "13-24 months"
        else if [Tenure] <= 48 then "25-48 months"
        else "49-72 months",
        type text
    ),
    #"Add Tenure Bucket Sort" = Table.AddColumn(
        #"Add Tenure Bucket", "Tenure_Bucket_Sort",
        each if [Tenure] <= 12 then 1 else if [Tenure] <= 24 then 2 else if [Tenure] <= 48 then 3 else 4,
        Int64.Type
    ),
    // cortes = cuartiles de MonthlyCharges (35.5 / 70.35 / 89.85), redondeados
    #"Add Charge Bucket" = Table.AddColumn(
        #"Add Tenure Bucket Sort", "Charge_Bucket",
        each if [MonthlyCharges] <= 35 then "Up to $35"
        else if [MonthlyCharges] <= 70 then "$35-$70"
        else if [MonthlyCharges] <= 90 then "$70-$90"
        else "Over $90",
        type text
    ),
    #"Add Charge Bucket Sort" = Table.AddColumn(
        #"Add Charge Bucket", "Charge_Bucket_Sort",
        each if [MonthlyCharges] <= 35 then 1 else if [MonthlyCharges] <= 70 then 2 else if [MonthlyCharges] <= 90 then 3 else 4,
        Int64.Type
    ),
    #"Add Contract Sort" = Table.AddColumn(
        #"Add Charge Bucket Sort", "Contract_Sort",
        each if [Contract] = "Month-to-month" then 1 else if [Contract] = "One year" then 2 else 3,
        Int64.Type
    ),
    #"Add Payment Type" = Table.AddColumn(
        #"Add Contract Sort", "Payment_Type",
        each if Text.Contains([PaymentMethod], "(automatic)") then "Automatic" else "Manual",
        type text
    ),
    #"Select Customer Columns" = Table.SelectColumns(
        #"Add Payment Type",
        {
            "CustomerID", "Gender", "SeniorCitizen", "Partner", "Dependents",
            "Tenure", "Tenure_Bucket", "Tenure_Bucket_Sort",
            "PhoneService", "InternetService", "Num_Addons",
            "Contract", "Contract_Sort", "PaperlessBilling", "PaymentMethod", "Payment_Type",
            "MonthlyCharges", "Charge_Bucket", "Charge_Bucket_Sort", "TotalCharges",
            "Churn"
        }
    )
in
    #"Select Customer Columns"
```

`Num_Addons` is calculated before the column selection, because it needs the six add-on columns and those don't stay in this table. The buckets don't need null checks: `Tenure` and `MonthlyCharges` have no nulls after staging. (In the first project, forgetting the null check would have mislabeled customers, so I did check.)

**Check:** 7,043 rows. Bucket counts: tenure 2,186 / 1,024 / 1,594 / 2,239; charges 1,735 / 1,725 / 1,844 / 1,739; Payment_Type 3,066 Automatic / 3,977 Manual.

## Query 4 — `Fact_Services`

```m
let
    Source = Stg_TelcoChurn_Clean,
    ServiceMap = [
        PhoneService = 1, MultipleLines = 2, OnlineSecurity = 3, OnlineBackup = 4,
        DeviceProtection = 5, TechSupport = 6, StreamingTV = 7, StreamingMovies = 8
    ],
    #"Select Service Columns" = Table.SelectColumns(
        Source,
        {"CustomerID", "PhoneService", "MultipleLines", "OnlineSecurity", "OnlineBackup",
         "DeviceProtection", "TechSupport", "StreamingTV", "StreamingMovies"}
    ),
    #"Unpivot Services" = Table.UnpivotOtherColumns(
        #"Select Service Columns", {"CustomerID"}, "Service_Code", "Status_Raw"
    ),
    #"Map ServiceID" = Table.AddColumn(
        #"Unpivot Services", "ServiceID",
        each Record.Field(ServiceMap, [Service_Code]),
        Int64.Type
    ),
    #"Normalize Status" = Table.AddColumn(
        #"Map ServiceID", "Status",
        each if [Status_Raw] = "Yes" or [Status_Raw] = "No" then [Status_Raw] else "Not eligible",
        type text
    ),
    #"Select Final Columns" = Table.SelectColumns(
        #"Normalize Status", {"CustomerID", "ServiceID", "Status"}
    )
in
    #"Select Final Columns"
```

I mapped services to IDs with a record lookup instead of a chain of eight `if` branches. It's shorter, and an unknown column name throws an error right away instead of quietly falling through to a default. I'd much rather the query break than return a wrong number.

**Check:** 56,344 rows (= 7,043 × 8). Status counts: Yes 23,685 · No 22,821 · Not eligible 9,838 (= 1,526 × 6 + 682). Rows with `ServiceID = 3` and `Status = "Yes"`: 2,019, which matches raw `OnlineSecurity = Yes`.

## Query 5 — `Dim_Service`

```m
let
    Source = #table(
        type table [ServiceID = Int64.Type, Service_Name = text, Service_Group = text],
        {
            {1, "Phone service",     "Phone"},
            {2, "Multiple lines",    "Phone"},
            {3, "Online security",   "Protection & support"},
            {4, "Online backup",     "Protection & support"},
            {5, "Device protection", "Protection & support"},
            {6, "Tech support",      "Protection & support"},
            {7, "Streaming TV",      "Streaming"},
            {8, "Streaming movies",  "Streaming"}
        }
    )
in
    Source
```

Written as an inline `#table` instead of with *Enter Data*, so the contents can be read in the code and in git. *Enter Data* stores the table as compressed text that nobody can review.

## Query 6 — `_Measures`

```m
let
    Source = #table(type table [Placeholder = text], {})
in
    Source
```

Hide the `Placeholder` column once the first measure is added.

## After Close & Apply

1. **Relationships** (Model view), both 1:*, single direction, active:

   | From | Column | To | Column |
   |---|---|---|---|
   | `Dim_Customer` | `CustomerID` | `Fact_Services` | `CustomerID` |
   | `Dim_Service` | `ServiceID` | `Fact_Services` | `ServiceID` |

2. **Sort by column:** `Tenure_Bucket` by `Tenure_Bucket_Sort`, `Charge_Bucket` by `Charge_Bucket_Sort`, `Contract` by `Contract_Sort`, `Service_Name` by `ServiceID`. Hide the sort columns and the foreign keys in the fact.
3. **Turn off Auto date/time** (File → Options → Current file → Data load). There are no dates now, but this prevents hidden date tables if a date column is ever added.
4. **Save as PBIP** in `powerbi/` (File → Save as → Power BI project), named `customer_churn.pbip`.
