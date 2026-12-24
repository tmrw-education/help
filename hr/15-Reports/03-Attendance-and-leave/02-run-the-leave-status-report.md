---
draft: true
id: run-the-leave-status-report
summary:
  - "Open **Leave status report** under **GEMS reports** and click **Calculate** to run it in batch."
  - "Leave the as-of date blank to use each employee's work calendar end date, as EmployeeXP does."
  - "For each leave type you get **Available**, **Requested** and **Remaining**, matching the balances employees see in EmployeeXP."
keywords: [leave status report, leave balances, leave balance report, all staff leave balance, available leave, remaining leave, requested leave, calculate leave balance, view balances, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# Run the leave status report

The **Leave status report** shows every employee's leave balances by leave type. The figures match what employees see on the **View balances** screen in EmployeeXP.

1. Open the report

   Go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports ▸ Leave status report**.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Leave status report. Source: GEMS HR Custom Reports guide, section 3.2. */}
   ![The GEMS reports menu with Leave status report highlighted](./images/hr-run-the-leave-status-report-1.png)

2. Start the calculation

   Click **Calculate**. The calculation runs in batch, working through employees in small groups in parallel so large schools don't time out.

   Leave the as-of date blank to use each employee's work calendar end date, which is what EmployeeXP uses. Or enter a date to use it for everyone.

   {/* SCREENSHOT: The Calculate dialog on the Leave status report. Crop to the dialog. Mark the as-of date and the batch settings. Source: GEMS HR Custom Reports guide, section 3.2. */}
   ![The Leave status report Calculate dialog with the as-of date](./images/hr-run-the-leave-status-report-2.png)

3. Read the results

   The screen shows the latest completed run, with its as-of date at the top. There's one line per employee, with three figures for each leave type:

   | Figure | How it's worked out |
   |---|---|
   | **Available** | The leave balance on the calculation date |
   | **Requested** | Approved, completed, submitted and in-review leave from the start of the active enrolment period up to the as-of date. For each leave type and day only the latest request counts, so a cancellation removes the day |
   | **Remaining** | The forecast balance at the as-of date, as EmployeeXP calculates it. It's the **Available** figure when no forecast exists |

   {/* SCREENSHOT: Leave status report results after a completed run. Crop to the as-of date and the first rows. Mark the Available, Requested and Remaining columns for one leave type. Source: GEMS HR Custom Reports guide, section 3.2. */}
   ![Leave status report results with Available, Requested and Remaining for each leave type](./images/hr-run-the-leave-status-report-3.png)

4. Know which leave types appear

   The leave types are the time-off types of the employee's current leave plan enrolments, in plans and tiers flagged **Display in WebESS** (see [Set up leave plans and types](../../11-Leave/01-set-up-leave-plans-and-types.md)).

The screen shows the last run that finished, so if you've just clicked **Calculate**, wait for the batch job to complete before reading the figures.
