# Encounter Data Quality Audit

Which batches and data issues should an intake team review first? This Excel project uses 480 fictional records. Four simulated import batches.

![Dashboard with the All selection](dashboard.png)

## Results in the sample

| Metric | All records |
| --- | ---: |
| Records audited | 480 |
| Records flagged | 88 |
| Flagged record rate | 18.3% |
| Rule failures | 97 |

Batch 03 has the highest flagged rate at 25.8% (31 of 120 records). 97 rule failures were found across 88 flagged records.

## Explore the workbook

1. Download [Encounter_Data_Quality_Audit.xlsx](Encounter_Data_Quality_Audit.xlsx) and open it in desktop Microsoft Excel.
2. Use the dropdown in **Dashboard!D6** to change the selected import batch.
3. Select Batch 03. Open Audit, filter Import batch to Batch 03 and Review status to Review, then use Source row to trace an exception.

## Method

Check each record for a missing or duplicate ID, an unknown site code, a missing discharge date on discharged records, discharge before admission, and a populated discharge date on open records. The Audit worksheet keeps each rule visible.

Flagged record rate divides rows with at least one rule failure by all audited rows. Rule failures count each failed check. Every instance of a duplicated, nonblank ID is flagged across the full file.

The formulas summarize the bundled records and periods. To add records, extend the referenced ranges and update the reporting period as needed.

## Data

[source_data.csv](source_data.csv) contains the source records. Each row is one submitted encounter. Encounter ID may be blank or duplicated. Import batch identifies the simulated load. Site code is checked against the fictional site reference. Encounter status is Open or Discharged. Blank discharge dates are expected for open encounters.

The workbook also provides [site_codes.csv](site_codes.csv) as a reference.

The data is synthetic. This portfolio exercise applies Excel skills from coursework, with AI assistance in generating the data and building the workbook.
