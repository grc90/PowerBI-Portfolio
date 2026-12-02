# Data Dictionary

Field-by-field reference for the raw dataset (`data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv`, 7,043 rows × 21 columns, one row per customer). Cleaning decisions are in [`03_data_quality.md`](03_data_quality.md). The model tables (`Dim_Customer`, `Fact_Services`, `Dim_Service`) and their derived columns are in [`05_data_model.md`](05_data_model.md).

## Raw columns

| Column | Type | Values / range | Description |
|---|---|---|---|
| customerID | Text | 7,043 unique | Customer key |
| gender | Text | Female (3,488), Male (3,555) | Customer gender |
| SeniorCitizen | Integer (0/1) | 1 = 1,142 (16.2%) | 1 if the customer is a senior citizen. The only flag coded as 0/1 instead of Yes/No |
| Partner | Text | Yes (3,402), No (3,641) | Has a partner |
| Dependents | Text | Yes (2,110), No (4,933) | Has dependents |
| tenure | Integer | 0–72, mean 32.4 | Months as a customer |
| PhoneService | Text | Yes (6,361), No (682) | Has phone service |
| MultipleLines | Text | Yes, No, No phone service (682) | Has more than one line |
| InternetService | Text | DSL (2,421), Fiber optic (3,096), No (1,526) | Internet service type |
| OnlineSecurity | Text | Yes, No, No internet service (1,526) | Add-on |
| OnlineBackup | Text | Yes, No, No internet service (1,526) | Add-on |
| DeviceProtection | Text | Yes, No, No internet service (1,526) | Add-on |
| TechSupport | Text | Yes, No, No internet service (1,526) | Add-on |
| StreamingTV | Text | Yes, No, No internet service (1,526) | Add-on |
| StreamingMovies | Text | Yes, No, No internet service (1,526) | Add-on |
| Contract | Text | Month-to-month (3,875), One year (1,473), Two year (1,695) | Contract term |
| PaperlessBilling | Text | Yes (4,171), No (2,872) | Receives electronic bills |
| PaymentMethod | Text | Electronic check (2,365), Mailed check (1,612), Bank transfer (automatic) (1,544), Credit card (automatic) (1,522) | Payment method |
| MonthlyCharges | Decimal | $18.25–$118.75, mean $64.76 | Current monthly bill |
| TotalCharges | Text in source → Decimal | $18.80–$8,684.80; 11 blanks | Cumulative amount billed |
| Churn | Text | Yes (1,869), No (5,174) | Left within the last month |

## Notes

- `No internet service` in the six add-on columns just repeats `InternetService = No`, and `No phone service` in `MultipleLines` repeats `PhoneService = No`. The counts match exactly (1,526 and 682), so it's the same information stored twice, not missing data.
- `TotalCharges` lines up with `MonthlyCharges × tenure`: no row is more than 50% off. Apart from the 11 blanks, I'd trust this field.
- The currency isn't stated anywhere. I assume USD.
