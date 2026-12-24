---
draft: true
id: view-leave-taken-in-a-period
summary:
  - "Open **Leave taken summary** under **GEMS reports**. It defaults to the current month."
  - "Only **Completed** leave counts, net of cancellations, and only the days inside the period."
  - "One row per current employee, one column per leave type taken, and **Total days**."
keywords: [leave taken summary, leave taken, how much leave, leave used, days taken, monthly leave report, completed leave, leave by type, half day, gems reports, dynamics 365, hr]
video:
  youtube:
  bunny:
---

# View leave taken in a period

The **Leave taken summary** shows how much leave each employee actually took in a period, by leave type.

1. Open the report

   Go to **Human resources ▸ Workers ▸ Inquiries and reports ▸ GEMS reports ▸ Leave taken summary**. It's just after **Leave status report** in the menu.

   {/* SCREENSHOT: The GEMS reports menu. Crop to the menu. Mark Leave taken summary. Source: GEMS HR Custom Reports guide, section 3.3. */}
   ![The GEMS reports menu with Leave taken summary highlighted](./images/hr-view-leave-taken-in-a-period-1.png)

2. Set the period

   Set **From date** and **To date**. They default to the current month, and the list refreshes when you change either one. **From date** can't be after **To date**.

   {/* SCREENSHOT: Leave taken summary with the date filters and the count of employees with leave at the top. Crop to the top of the form. Mark From date, To date and the count. Source: GEMS HR Custom Reports guide, section 3.3. */}
   ![The Leave taken summary date filters and the count of employees with leave](./images/hr-view-leave-taken-in-a-period-2.png)

3. Read the results

   There's one row for each current **Employee** employment in the legal entity, including employees who took no leave (their days are blank). The columns are **Legal entity**, **Employee Id**, **Name**, **Category**, **Position description**, the line manager's ID and name (as of today), one column for each leave type taken in the period (up to 30), and **Total days**. The count of employees with leave is shown at the top.

4. Know which days count

   - Only leave requests with the status **Completed** and more than 0 days count. Draft, submitted, in-review, approved, denied and cancelled requests don't.
   - When completed leave is cancelled, the system creates a newer request with zero days. For each employee, leave type and day, the latest completed request wins, and the day counts only when it's more than zero. This gives you net leave taken.
   - Only days inside the period count. A request from 28 November to 4 December counts only its December days when you run December.
   - Days are the amounts recorded on the request, so a half day is 0.5.

If someone's leave is missing, check the request is **Completed** and that there's no later cancellation for that day.
