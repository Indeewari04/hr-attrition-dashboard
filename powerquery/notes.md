# Power Query steps

1. Get data > Text/CSV > `WA_Fn-UseC_-HR-Employee-Attrition.csv` (downloaded from Kaggle).
2. Transform Data. Name the table `HR`.
3. Home > **Choose Columns** and keep these 16:
   `Age`, `Attrition`, `BusinessTravel`, `Department`, `Education`, `EducationField`,
   `EmployeeNumber`, `Gender`, `JobRole`, `JobSatisfaction`, `MaritalStatus`,
   `MonthlyIncome`, `OverTime`, `WorkLifeBalance`, `YearsAtCompany`, `YearsSinceLastPromotion`.
4. Check the types: text columns as Text, the rest as Whole Number.
5. Close & Apply.

For `WorkLifeBalance` (a number column used on an axis), set the field to **Don't summarize** in the visual.
The survey scale is 1 = Bad, 2 = Good, 3 = Better, 4 = Best.
