# HOSPITAL-DATASET
Hospital Appointment Management Dataset containing patient details, doctor IDs, appointment dates, times, visit reasons, and appointment statuses. Useful for analyzing hospital scheduling and patient appointment trends.
Hospital Appointment Dataset
Overview
This repository contains a CSV dataset of hospital appointments. It
includes appointment identifiers, patient and doctor identifiers,
appointment dates and times, reasons for visits, and appointment
statuses.
Dataset Details
- File: appointments.csv
- Records: 200 appointments
- Columns: 7
- Date range: January 1, 2023 -- December 30, 2023
- Missing values: None found in the provided dataset
Columns
  Column               Description
  appointment_id     Unique identifier for each appointment
patient_id         Identifier of the patient
doctor_id          Identifier of the doctor
appointment_date   Date of the appointment
appointment_time   Scheduled time of the appointment
reason_for_visit   Reason for the visit
status             Current status recorded for the appointment
Visit Reasons
The dataset contains these visit categories: - Checkup - Consultation -
Therapy - Follow-up - Emergency
Appointment Status Values
- Scheduled
- Completed
- Cancelled
- No-show
How to Use
You can open appointments.csv using spreadsheet software such as
Microsoft Excel or Google Sheets.

To load it with Python and pandas:
import pandas as pd

appointments = pd.read_csv("appointments.csv")
print(appointments.head())
Possible Uses
- Explore appointment schedules and visit reasons.
- Summarize appointment statuses.
- Practice data cleaning, analysis, and visualization.
- Build beginner-level data analysis projects.
Notes
The file contains appointment and identifier fields only. It does not
include patient names, doctor names, or additional personal details.
License
No license has been specified for this dataset. Add a license before
allowing others to reuse it.
