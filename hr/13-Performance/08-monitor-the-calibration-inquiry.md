---
id: monitor-the-calibration-inquiry
summary:
  - "In D365, open the calibration inquiry to see every review submitted for calibration in one list."
  - "A blank **calibrated rating** means the employee has not been calibrated yet."
  - "The release flags show whether ratings have been released to the manager and on to the employee."
keywords: [calibration inquiry, submitted for calibration, calibrated rating, final employee rating, released to manager, released to direct reports, performance year filter, calibration status, D365, employeexp]
video:
  youtube:
  bunny:
---

# Monitor the calibration inquiry

When managers submit end-of-year reviews for calibration, each record lands in the calibration inquiry. It is the central list Human Resources (HR) uses to see how many records are waiting, what ratings they came in with, and how far along each one is in the release process.

This form reports on calibration — the calibration itself is done from the HR view in EmployeeXP.

1. Open the calibration inquiry

   In Dynamics 365 (D365), go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports ▸ Calibration inquiry**.

   ![The calibration inquiry in D365 listing records submitted for calibration](./images/monitor-the-calibration-inquiry-1.png)

2. Filter to the performance year

   Filter by **performance year**. Years accumulate as you use the system, so filtering keeps the list to the cycle you are working on. Earlier years stay in the list, so you can also review historical calibration records.

3. Read the columns

   Each line is one review submitted for calibration:

   | Column | What it tells you |
   |---|---|
   | **Review ID** | The review the record came from |
   | **Employee ID** | The employee being calibrated |
   | **Final employee rating** | The rating the manager gave at the point of submission |
   | **Calibrated rating** | The rating after calibration — blank until the employee has been calibrated |
   | **Manager** | The manager who submitted the review |
   | **Released to manager** | Whether HR has released the calibrated ratings back to the manager |
   | **Released to direct reports** | Whether the manager has published the ratings to their employees |

4. Identify who still needs calibrating

   A blank **calibrated rating** means that employee has not been calibrated yet. Filtering on blanks gives you the outstanding list.

   ![Calibration inquiry records showing blank calibrated ratings against uncalibrated employees](./images/monitor-the-calibration-inquiry-2.png)

5. Check how far the release has gone

   Releasing calibrated ratings to the line manager doesn't release them to the employee. The manager has to complete the employee release separately, so a record can show **Released to manager** ticked and **Released to direct reports** not ticked for some time.

   {/* SCREENSHOT: Calibration inquiry with the release columns visible. Crop to Released to manager and Released to direct reports. Mark both columns. Source: GEMS HR Custom Reports guide, section 7.1. Add as ./images/monitor-the-calibration-inquiry-3.png. */}

HR carries out calibration in EmployeeXP, HR view, where ratings are shown against the expected curve and can be adjusted — see [Calibrate performance ratings](https://github.com/tmrw-education/help/blob/main/ess/11-Performance/07-calibrate-performance-ratings.md) in the EmployeeXP guide.
