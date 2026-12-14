# Power BI build guide
- Load `../data/compliance_records.csv`.
- Create KPI cards for Total Controls, Completed Controls, Overdue Open Controls and Compliance Visibility %.
- Use a stacked bar chart: Department by Status.
- Use a column chart: Control_Type by count of Control_ID.
- Add a table of incomplete records showing Control_ID, Owner_ID, Evidence_Status and Reviewer_ID.
- Add slicers for Assigned_Date, Department and Control_Type.
- Format Compliance Visibility % as Percentage.
- Note: Overdue Open Controls uses TODAY(), so the value changes with the date the report is refreshed.
