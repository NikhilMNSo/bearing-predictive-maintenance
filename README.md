# Bearing Predictive Maintenance: Anomaly Detection and Automated Service Tickets

Detects abnormal bearing vibration early using machine learning, then automatically creates a PDF service ticket and an alert email for the maintenance technician.

## Problem
Bearings wear out gradually before they fail. If degradation is caught early, maintenance can be planned instead of a machine stopping unexpectedly. This project builds a small pipeline that does that: sensor data in, early warning and a service ticket out.

## Dataset
NASA IMS Bearing Dataset, 2nd test (run-to-failure experiment).
- 984 vibration recordings, one every 10 minutes (about 6.8 days)
- Each recording is 1 second at 20 kHz (20,480 readings per bearing)
- 4 bearings on one shaft; Bearing 1 fails at the end of the run

The raw data is not included in this repo (about 1.5 GB). Download it from Kaggle: `vinayak123tyagi/bearing-dataset`.

## Approach
1. **Feature extraction:** summarised each 1-second recording into one RMS (vibration strength) value per bearing, saved as `rms_2nd_test.csv`.
2. **Cleaning:** removed the last 2 recordings, where the signal dropped to about zero (bad data, not real behaviour).
3. **Anomaly detection:** trained an Isolation Forest on the healthy period only (Feb 12 to 15, 513 readings). The model learns what normal vibration looks like and flags anything that doesn't fit.
4. **Alert rule:** an alert is raised only when 6 consecutive readings (1 hour) are abnormal, to avoid false alarms from single spikes.
5. **Automation:** when an alert fires, the system builds a PDF service ticket (table, chart, recommended action) and an email with the ticket attached. One ticket is raised per incident.
6. **Simulated real-time monitoring:** the recorded data is replayed one reading at a time, as if it were arriving live.

## Results
| Metric | Value |
|---|---|
| Healthy-period readings flagged | 6 of 513 (about 1.2%) |
| Readings flagged after the healthy period | 380 of 469 |
| First alert | 2004-02-16 17:22 |
| Lead time before end of run | about 60.7 hours |


A sample ticket is in `samples/` and a sample alert email (`.eml`) is next to it.

## Limitations
- The healthy period was chosen by inspecting the plot, and the model is evaluated on the same run, so the results are a demonstration, not a claim that it would generalise to other machines.
- Only one run-to-failure example is used.
- "Real time" here is a replay of recorded data. It is not connected to live sensors.
- Email sending is a dry run by default (`send=False`); emails are saved as `.eml` files.

## Next steps
- Remaining Useful Life (RUL) prediction with a proper time-based train/test split
- Streamlit dashboard showing health status, alerts and estimated RUL
- Identify which bearing deviated most, instead of always reporting Bearing 1
- Validate on the other IMS test runs

## Tech
Python, pandas, NumPy, scikit-learn, matplotlib, ReportLab, SMTP (smtplib)

## How to run
1. Open `bearing_predictive_maintenance.ipynb` in Google Colab.
2. Run all cells in order.
3. Generated tickets appear in `tickets/` and emails in `outbox/`.
