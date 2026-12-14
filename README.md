# Business Governance and Compliance Tracking Dashboard

**Scenario:** A fictional business operations team monitors control assignments, completion status, due dates and supporting evidence.

## Contents
- `data/compliance_records.csv` — 600 synthetic compliance/control records.
- `Governance_Compliance_Tracker.xlsx` — Excel copy of the records.
- `power_bi/DAX_Measures.dax` — starter measures.
- `power_bi/Build_Guide.md` — dashboard instructions.

## Metrics
Total controls, completed controls, in-progress controls, not-started controls, overdue open controls, evidence availability and record visibility.

## Visibility definition
A record is considered reportable/visible when Control_ID, Control_Type, Owner_ID, Status and Evidence_Status are populated. Visibility % = reportable records / total records. This measures data visibility/completeness, not legal or regulatory compliance.

## Build
1. Import `data/compliance_records.csv` into Power BI.
2. Set date columns to Date.
3. Add measures from `power_bi/DAX_Measures.dax`.
4. Build cards for total controls, completed controls, overdue open controls and visibility %.
5. Add charts by department, control type and status.
6. Add slicers for assigned date, department and control type.

## Measuring the 90% visibility target
Use the reportable-record definition above. Calculate the visibility percentage from the actual data and show the count of incomplete records. The synthetic data includes intentional missing fields so the dashboard can identify data-quality gaps. Only claim 90% visibility if the calculated result supports it.

## Data and claims
This is synthetic practice data, not real audit or compliance evidence. Do not describe it as an actual regulatory audit or claim business compliance.
