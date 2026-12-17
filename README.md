# Tech Properties: August 2023 Sales Analysis

Analysis of lead-to-sale conversion for **Tech Properties**, a real estate company selling land and property across Nigeria. The work was commissioned after a reported drop in sales in August 2023, and it looks for the factors behind sales performance that month.

## Headline Results

| Metric | Value |
|---|---|
| Leads (Aug 1-31, 2023) | 225 |
| Paid sales | 100 |
| Overall conversion rate (CR) | **44.44%** |

The conversion rate is strong, but the sales volume is low. The main constraint looks like **lead volume**, not closing ability.

## Objectives

Assess how the conversion rate is affected by:

1. Date (week of the month)
2. Location (state)
3. Product type
4. Client gender
5. Attendance at the inspection program

## Data

- **Source:** `sales_dataset.xlsx` (August 1-31, 2023). It contains leads and paid sales only. The data has no June or July sales, so a month-over-month "decline" cannot be tested.
- **Tools:** Microsoft Excel, with Power Query for loading and cleaning.
- **Cleaning steps:**
  - Added the missing **sales status** and **week of month** columns.
  - Removed the client phone number column, which was incorrect and not relevant.
  - Corrected `PH` to `Port Harcourt` in the state column.

## Key Findings

### Primary analysis

| Dimension | Segment | Leads | Paid | CR |
|---|---|---|---|---|
| **Inspection** | Attended | 171 | 94 | **54.97%** |
| | Did not attend | 54 | 6 | 11.11% |
| **Gender** | Male | 101 | n/a | 72.28% |
| | Female | 124 | n/a | 21.77% |
| **State** | Lagos | 132 | 67 | 50.76% |
| | Port Harcourt | 93 | 33 | 35.48% |
| **Product** | Residential | 99 | 64 | 64.65% |
| | Commercial | 104 | 36 | 34.62% |
| | Industrial | 22 | 0 | 0% |
| **Week** | Week 1 | n/a | n/a | 51.72% (highest) |
| | Week 4 | n/a | n/a | **0% across all salespeople** |

**Salesperson performance**

| Salesperson | Paid | Leads | CR |
|---|---|---|---|
| Ngozi | 15 | 21 | 71.4% |
| Funmi | 28 | 49 | 57.1% |
| Chukwudi | 18 | 43 | 41.9% |
| Chioma | 20 | 48 | 41.7% |
| Olumide | 14 | 42 | 33.3% |
| Ahmed | 5 | 22 | 22.7% |

### Secondary analysis (correlation with CR)

| Factor | Correlation |
|---|---|
| Inspection attended | +0.88 |
| Male clients | +0.89 (table) |
| Female clients | -0.89 (table) |
| Residential | +0.77 |
| Commercial | -0.60 |
| Industrial | -0.67 |

## Recommendations

1. **Confirm the data.** Check the June and July data with the Senior Business Analyst and set sales benchmarks.
2. **Grow lead volume** through digital marketing, partnerships and referrals.
3. **Push inspections** with flexible scheduling, pre-inspection materials and virtual tours.
4. **Tailor the approach for female clients.** Research their needs and have strong performers share their methods.
5. **Replicate Lagos's practices** in Port Harcourt, and give targeted support to weaker salespeople.
6. **Focus on residential.** Fix commercial, and review whether industrial is viable at all.
7. **Coach and mentor.** Pair lower performers (Ahmed, Olumide) with top performers (Ngozi, Funmi).
8. **Investigate the Week 4 anomaly.** A 0% CR for every salesperson points to an operational or data-recording problem.

## Limitations

- Data covers August 2023 only, so there is no true month-over-month comparison.
- No data on marketing campaigns, economic conditions, competitors or customer inquiries.
- No price or value column, so revenue is assumed to be **one unit per paid sale** and price-range analysis was not possible.

## Notes on the Source Report

Some figures in the report disagree with each other and are worth checking before reuse:

- Lagos CR is written as both 50.76% and 50.79%.
- The text says the gender correlation is ±0.80, but the correlation table shows ±0.89.
- Paid-sale counts for male and female clients are not given in the report.

## Repository Contents

```
.
├── README.md                          # this file
├── report_for_tech_properties.docx    # full written report with charts
└── sales_dataset.xlsx                 # source data and Power Query workbook
```
