# HR Attrition Dashboard

A one-page Power BI report that shows which employees leave a company and what they have in common. It covers 1,470 employees, 237 of whom left.

![HR attrition dashboard. Headline numbers and a department filter are on the left. Charts show attrition rate by job role, overtime, years at company, age group, monthly income, education field, job satisfaction and gender.](HR%20Attrition%20Dashboard%20preview.png)

*This preview was drawn from the report file. Fonts may look slightly different in Power BI.*

## What the data shows

Overall attrition is 16.1%. Some groups are well above that:

| Group | Left | Attrition rate | Compared with |
|---|---|---|---|
| Sales Representatives | 33 of 83 | 39.8% | 2.5% for Research Directors |
| Aged 18 to 25 | 44 of 123 | 35.8% | 9.2% aged 36 to 45 |
| Under 2 years at the company | 75 of 215 | 34.9% | 12.9% at 2 years or more |
| Working overtime | 127 of 416 | 30.5% | 10.4% without overtime |
| Job satisfaction of 1 out of 4 | 66 of 289 | 22.8% | 11.3% at 4 out of 4 |
| Monthly income up to 5k | 163 of 749 | 21.8% | 3.8% above 15k |

Many of these are the same people. Of the 123 employees aged 18 to 25, 118 earn up to 5k a month, and so do 81 of the 83 Sales Representatives. That makes age, role and pay hard to separate.

Overtime stands out because the gap holds at every pay level. Among employees earning up to 5k, 42.9% of those working overtime left, against 13.8% of the rest. Gender makes little difference: 17.0% of men left and 14.8% of women.

The report shows where attrition is highest. It can't prove what caused it.

## Using the report

1. Download `HR Attrition Dashboard.pbix` and open it in Power BI Desktop, which is free and runs on Windows.
2. Choose a department on the left, or click any bar to filter the whole page. Click it again to clear the filter.

Coral bars are at 20% or higher and teal bars are below. Every bar chart runs from 0 to 70%, so a small difference never looks like a big one. The dashed line is the company average.

The data is saved inside the report, so it works without the CSV. To refresh it, first point the report to your copy of the file: go to **Transform data > Data source settings > Change Source** and pick `HR_Analytics.csv`. The 16.1% average line and its label are typed in, so update them if you load different data.

## How it's built

Power Query cleans the data before it reaches the report:

- Removes the `YearsWithCurrManager` column, then 10 duplicate rows, taking 1,480 rows down to 1,470. Three of those duplicates differed only in that column.
- Corrects 7 rows that say `TravelRarely` instead of `Travel_Rarely`.
- Adds `AttritionCount`, which is 1 for someone who left and 0 for everyone else.

The report has two DAX measures:

```dax
AttritionSum = SUM(HR_Analytics[AttritionCount])

AttritionRate =
SUM(HR_Analytics[AttritionCount])
    / SUM(HR_Analytics[EmployeeCount])
```

`EmployeeCount` is 1 on every row, so the rate is always leavers divided by employees in the current selection.

The charts show rates because counts mostly reflect how big a group is. Laboratory Technicians had the most leavers (62 of 259), but Sales Representatives had the highest rate.

## Files

| File | What it is |
|---|---|
| `HR Attrition Dashboard.pbix` | The Power BI report, with the data inside |
| `HR_Analytics.csv` | The source data |
| `HR Attrition Dashboard preview.png` | The image at the top of this page |

## Data

These are not real employees. The CSV is a version of IBM's [fictional HR attrition dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) with three added columns: `EmpID`, `AgeGroup` and `SalarySlab`.
