# Healthcare Claims Denial Analysis

Which payers and denial reasons should a billing team review first? This Excel project uses 1,440 fictional records. January–June 2026 by service date.

![Dashboard with the All selection](dashboard.png)

## Results in the sample

| Metric | All records |
| --- | ---: |
| Claims received | 1,440 |
| Denied claims | 171 |
| Denial rate | 12.8% |
| Total paid (USD) | $606,600 |

Payer C has the highest overall denial rate at 20.8%. Authorization is the most frequent denial reason (69 claims).

## Explore the workbook

1. Download [Healthcare_Claims_Denials.xlsx](Healthcare_Claims_Denials.xlsx) and open it in desktop Microsoft Excel.
2. Use the dropdown in **Dashboard!D6** to change the selected clinic.
3. Select a clinic and compare payer denial rates. Use the finalized claim counts to put small denominators in context.

## Method

Use COUNTIFS and SUMIFS to summarize claim outcomes by clinic, payer, service month and denial reason.

Denial rate divides denied claims by finalized claims (paid plus denied). Denial reason share uses all denied claims in the selected clinic. Total paid is in USD.

The formulas summarize the bundled records and periods. To add records, extend the referenced ranges and update the reporting period as needed.

## Data

[source_data.csv](source_data.csv) contains the source records. Claim ID identifies one claim. Service date records the date of service. Clinic, payer and service category identify fictional groups. Claim status is Paid, Denied or Pending. Denial reason applies to denied claims. Billed amount and paid amount are USD.

The data is synthetic. This portfolio exercise applies Excel skills from coursework, with AI assistance in generating the data and building the workbook.
