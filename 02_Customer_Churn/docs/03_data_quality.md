# Data Quality Remediation

Before building anything, I audited the raw dataset (7,043 rows × 21 columns) for duplicates, blanks, type problems, inconsistent codes and internal contradictions. As in the first project, my rule was to change as little as possible and not drop rows.

The dataset is much cleaner than the Maven Market one. Most of the work here is type fixes and consistent coding, not repairing bad values.

| Issue | Rows affected | Decision | Why |
|---|---|---|---|
| `TotalCharges` is a single space `" "` | 11 | Recoded to `0`; rows kept | All 11 have `tenure = 0`: they signed up this month and haven't been billed yet. Zero is the true value, not a missing one, so a null would be wrong here. None of them churned. |
| `TotalCharges` stored as text | All | Converted to decimal (after the fix above) | The blanks force the whole column to text on import. |
| `SeniorCitizen` coded 0/1 | All | Normalized to Yes/No | Every other flag uses Yes/No. Mixed coding makes slicers and legends inconsistent. |
| `No internet service` / `No phone service` in add-on columns | 1,526 / 682 | Kept as a third category | It's not missing data. Collapsing it into `No` would mix "doesn't pay for security" with "can't buy security", and the second group churns far less (7.4%). For add-on churn comparisons, the base will be internet customers only. |
| Duplicate `customerID` | 0 | — | Checked; none found. |
| Leading/trailing spaces in values | 11 cells | Only the `TotalCharges` blanks above | No other text cell has stray whitespace. |
| `TotalCharges` vs `MonthlyCharges × tenure` | 0 contradictions | Kept as is | Small differences are expected (price changes over time), but no row is wildly off. |
| Class balance (26.5% churn) | — | Kept; noted | Not a quality issue. Relevant for reading rates: a segment at 26% is just average. |

**Result:** all 7,043 rows kept (0 dropped). The only value changes are the 11 `TotalCharges` blanks set to 0 and the recoding of `SeniorCitizen`.
