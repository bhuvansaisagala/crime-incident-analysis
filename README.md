# crime-incident-analysis

An Excel dashboard that cleans a raw crime incident dataset and shows trends by
crime type, district, hour and severity.

## Files
- `crime_incidents_messy.xlsx` — the raw data before cleaning
- `crime_incidents_analysis.xlsx` — the cleaned data, pivot tables and dashboard
- `crime-dashboard.png` — dashboard screenshot

## Question
What patterns exist in crime incidents by type, district, hour and severity,
and where should resources be focused?

## Data
5,250+ raw records, cleaned to 5,050 valid records, across 10 districts and
19 crime categories. [CONFIRM: where this dataset came from]

## Method
- Cleaned crime-type labels, district names, invalid ages and missing fields
- Built pivot tables by type, district, hour of day, property loss and severity
- Added slicers (crime type, severity level, property loss, district) for
  interactive filtering
- Wrote up findings with resource-allocation recommendations

## Key findings
- Fraud is the most common crime type (437 incidents) and causes the highest
  property loss by type
- North is the highest-crime district (696 incidents)
- Midnight (12 AM) is the peak crime hour, with 351 incidents
- The case resolution rate is 22%
- Average crime severity is highest in Northeast district and lowest in
  Midtown

## Tools
Microsoft Excel — pivot tables, slicers, dashboard

<img width="1166" height="628" alt="Screenshot 2026-12-03 124914" src="https://github.com/user-attachments/assets/d9669d6b-05a7-452c-9e73-cf53af95c3df" />
