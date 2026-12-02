# Data Quality Remediation

Before building anything, I audited the raw dataset (7,043 rows × 21 columns) for duplicates, blanks, type problems, inconsistent codes and internal contradictions. Same rule as in the first project: change as little as possible and don't drop rows.

Honestly, there wasn't much to fix. This dataset is far cleaner than the Maven Marketing one, and most of the work was type fixes and consistent coding rather than repairing bad values. The one decision that took real thought was the 11 blanks in `TotalCharges`.

| Issue | Rows affected | Decision | Why |
|---|---|---|---|
| `TotalCharges` is a single space `" "` | 11 | Recoded to `0`; rows kept | My first instinct was to null them, as I did with income in the first project. But all 11 have `tenure = 0`: they signed up this month and haven't been billed yet. Zero is their real value, not a missing one, so a null would have been wrong. None of them churned. |
| `TotalCharges` stored as text | All | Converted to decimal (after the fix above) | The blanks force the whole column to import as text. |
| `SeniorCitizen` coded 0/1 | All | Normalized to Yes/No | Every other flag uses Yes/No. Mixing the two makes slicers and legends inconsistent. |
| `No internet service` / `No phone service` in add-on columns | 1,526 / 682 | Kept as a third category | It's not missing data. Folding it into `No` would mix "doesn't pay for security" with "can't buy security", and the second group churns far less (7.4%). For add-on churn comparisons, the base is internet customers only. |
| Duplicate `customerID` | 0 | — | Checked; none found. |
| Leading/trailing spaces in values | 11 cells | Only the `TotalCharges` blanks above | No other text cell has stray whitespace. |
| `TotalCharges` vs `MonthlyCharges × tenure` | 0 contradictions | Kept as is | Small gaps are expected (prices change over time), but no row is wildly off. |
| Class balance (26.5% churn) | — | Kept; noted | Not a quality issue, but it changes how rates should be read: a segment churning at 26% is just average, not a problem. |

**Result:** all 7,043 rows kept (0 dropped). The only values that changed are the 11 `TotalCharges` blanks, now 0, and the `SeniorCitizen` recoding.
