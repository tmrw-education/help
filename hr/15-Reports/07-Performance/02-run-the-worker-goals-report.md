---
draft: true
id: run-the-worker-goals-report
summary:
  - "Go to **Human resources ▸ Performance ▸ Worker goals report**."
  - "Set **From date**, **To date** and the goal statuses, and set **Include activities** to **Yes** to include goal activities."
  - "One row per goal. The status is the goal's own status, not the employee's overall review."
keywords: [worker goals report, goals report, employee goals, goal status, goal progress, goals not started, on track, needs improvement, completed goals, goal activities, performance goals, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Run the worker goals report

The **Worker goals report** shows employees' goals and their status over a date range, so you can monitor goal progress and completion.

1. Open the report

   Go to **Human resources ▸ Performance ▸ Worker goals report**.

   {/* SCREENSHOT: Human resources ▸ Performance menu. Crop to the menu. Mark Worker goals report. Source: GEMS HR Custom Reports guide, section 7.3. */}
   ![The Performance menu with Worker goals report highlighted](./images/hr-run-the-worker-goals-report-1.png)

2. Set the filters

   - **Include activities**: set to **Yes** to include the activities linked to each goal.
   - **From date** and **To date**: the reporting period. Goals that started before **From date** are included if they run into the period.
   - **Status**: choose which goal statuses to include. You can choose several: **Not started**, **On track**, **Needs improvement**, **Completed** and **Canceled**.
   - **Records to include**: add any other filters you need.

   {/* SCREENSHOT: The Worker goals report dialog. Crop to the dialog. Mark Include activities, the date fields, Status and Records to include. Source: GEMS HR Custom Reports guide, section 7.3. */}
   ![The Worker goals report dialog with Include activities, the dates, Status and Records to include](./images/hr-run-the-worker-goals-report-2.png)

3. Run the report

   Choose where to send it: on screen, exported, printed, or in the background as a batch job. Then click **OK**.

4. Read the report

   There's one row per goal, with the employee name and personnel number, the goal heading, goal ID, type and description, the start and end dates, and the goal status. An employee with several goals appears on several rows.

   {/* SCREENSHOT: The Worker goals report output, using demo data. Crop to the first rows. Mark the goal status column. Source: GEMS HR Custom Reports guide, section 7.3. */}
   ![The Worker goals report with one row per goal and its status](./images/hr-run-the-worker-goals-report-3.png)

The status is the status of the individual goal, not of the employee's overall performance review. To follow reviews, see [Track performance reviews in D365](../../13-Performance/07-track-performance-reviews.md).
