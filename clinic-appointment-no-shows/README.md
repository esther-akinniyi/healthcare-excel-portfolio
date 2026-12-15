# Clinic Appointment No-Show Analysis

Which booking lead times and visit types have the most missed appointments? This Excel project uses 1,080 fictional records. January–June 2026 by visit date.

![Dashboard with the All selection](dashboard.png)

## Results in the sample

| Metric | All records |
| --- | ---: |
| Scheduled visits | 1,080 |
| No-shows | 148 |
| No-show rate | 15.7% |
| Cancellation rate | 13.0% |

Appointments booked 15+ days ahead had a 24.4% no-show rate in the simulated data. The rate for bookings made 0–3 days ahead was 4.5%.

## Explore the workbook

1. Download [Clinic_Appointment_No_Shows.xlsx](Clinic_Appointment_No_Shows.xlsx) and open it in desktop Microsoft Excel.
2. Use the dropdown in **Dashboard!D6** to change the selected clinic.
3. Select a clinic and compare the 0–3 and 15+ day groups. Check eligible counts alongside the rates.

## Method

Calculate calendar days between booking and visit. Assign lead-time bands using approximate INDEX/MATCH. Use COUNTIFS to compare visits by lead time, visit type and month.

No-show rate divides no-shows by completed visits plus no-shows. Cancellation rate divides cancelled visits by all booked appointments.

The formulas summarize the bundled records and periods. To add records, extend the referenced ranges and update the reporting period as needed.

## Data

[source_data.csv](source_data.csv) contains the source records. Appointment ID identifies one booking. Booked date is when the visit was scheduled. Visit date is when the appointment was planned. Clinic and visit type identify fictional groups. Visit status is Completed, No-show or Cancelled. The workbook calculates booking lead time and its band.

The data is synthetic. This portfolio exercise applies Excel skills from coursework, with AI assistance in generating the data and building the workbook.
