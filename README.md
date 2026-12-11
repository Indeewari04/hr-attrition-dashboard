# HR Attrition Dashboard (Power BI)

An interactive Power BI report that answers one people-analytics question:
**who leaves the company, and what do the leavers have in common?**

> **About the data.** The report uses the public *IBM HR Analytics Employee Attrition & Performance*
> dataset on Kaggle (1,470 employees, 35 columns; a **fictional** dataset created by IBM data scientists).
> Dataset: <https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset>.
> The dataset and the `.pbix` file are **not included** in this repository. Download the data
> from Kaggle yourself (check the license on the dataset page) and follow the steps below to rebuild the report.

## Pages

| Page | What it shows |
|---|---|
| **Overview** | KPI cards (employees, attrition count, attrition rate, average monthly income, average years at company); attrition rate by department, age group, tenure and job role |
| **Drivers** | Attrition rate by overtime, income band, time since last promotion and work-life balance, with four insight cards |

![Overview](images/overview.png)

![Drivers](images/drivers.png)

## What the report shows

Overall, **237 of 1,470 employees (16.1%) left**.

- **Overtime** is the biggest gap: about 30% of employees who work overtime left, against about 10% of those who do not (roughly 3x).
- **Pay:** employees earning under 3K a month left at about 29%, against about 9% for those earning 10K or more.
- **Work-life balance:** employees who rated it 1 (bad) left at about 31%; the other ratings are between 14% and 18%.
- **Early career and short tenure:** under-25s (about 39%) and employees in their first year (about 35%) leave most.
- **Roles:** Sales Representatives have the highest attrition (about 40%), followed by Laboratory Technicians and Human Resources.
- **Promotion timing** shows no clear pattern (about 9-17% across bands), so it is not a main driver here.

These are patterns in the data, not proof of cause. For example, overtime and low pay may both be more common in the same roles.

## How it is built

- **Power Query:** load the CSV, keep the 16 columns used, check types ([`powerquery/notes.md`](powerquery/notes.md)).
- **DAX:** KPI measures, an `Attrition Flag` column, band columns (age, income, tenure, promotion) each with a sort-order column, and text measures for the cards ([`dax/measures.dax`](dax/measures.dax)).
- **Report:** 1920x1080 pages, cards and charts on a simple grid (24 px margin, 16 px gutter), one custom theme colour, and insight cards on the second page.

## Rebuild it

1. Download the CSV from Kaggle (see the note above).
2. Open Power BI Desktop and follow [`powerquery/notes.md`](powerquery/notes.md).
3. Create the columns and measures in [`dax/measures.dax`](dax/measures.dax) (columns: right-click the table > New column; measures: New measure).
4. Set **Sort by column** for each band column, then add the visuals listed in the table above.

## Skills shown

Power Query data preparation, DAX (measures, calculated columns, `SWITCH(TRUE())`, `DIVIDE`, sort by column), dashboard layout on a fixed grid, and turning charts into plain-language insights.

## Data credit

Data: IBM HR Analytics Employee Attrition & Performance, via Kaggle (see the link above and its license).
The DAX, notes and screenshots in this repository are my own work; the dataset itself belongs to its original publishers and is not redistributed here.
