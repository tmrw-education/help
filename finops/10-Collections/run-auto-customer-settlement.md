---
draft: true
id: run-auto-customer-settlement
summary:
  - "Open **Academic management ▸ Periodic tasks ▸ Auto customer settlement by FeeHead**."
  - "Filter the customer range or leave it blank to process all customers."
  - "Run the task immediately or create a daily batch job for each legal entity."
keywords: [run automatic settlement, Auto customer settlement by FeeHead, periodic task, batch job, customer account filter]
video:
  youtube:
  bunny:
---

# Run automatic customer settlement

Run this periodic task manually in UAT for a limited customer range, or schedule it as a nightly batch job in production. Each legal entity needs its own batch job.

Before the first run, confirm that **Auto settle prepayments** is enabled and the FeeHead dimension is set. You need the Academic management admin role.

{/* TO VERIFY BEFORE PUBLISHING: Confirm the menu item is visible and the dialog fields match the screen in the DEV build. */}

1. Open the task

   Open **Modules ▸ Academic management ▸ Periodic tasks ▸ Auto customer settlement by FeeHead**.

   {/* SCREENSHOT: Auto customer settlement dialog as an Academic management admin. Crop to Records to include and Run in the background. */}
   ![The Auto customer settlement by FeeHead periodic task dialog](./images/finops-run-auto-customer-settlement-1.png)

2. Select the customers

   Under **Records to include**, select **Filter**.

   Leave the Customer account range blank to process all customers, or enter one or more customer accounts to limit the run.

   Select **OK** to close the filter.

   For the first run, use a small customer range in UAT. The first run may take longer because it processes the full open backlog.

3. Run the task once

   Set **Batch processing** to **No** under **Run in the background**.

   Select **OK**.

   Read the result messages in the Action centre.

4. Schedule a nightly batch job

   Set **Batch processing** to **Yes** under **Run in the background**.

   Enter a **Task description**, such as "Nightly auto settlement by FeeHead".

   Select a **Batch group** if your school uses one.

   Select **Recurrence** and set it to Daily, with a start time after business hours and no end date.

   Optionally select **Alerts** to be notified when the job ends or fails.

   Select **OK**. The batch job is created with status Waiting.

   {/* SCREENSHOT: Run in the background section. Crop to Batch processing, Task description, Recurrence and Alerts. Mark Batch processing and Recurrence. */}
   ![The batch job settings for the nightly automatic settlement task](./images/finops-run-auto-customer-settlement-2.png)

Do not run two instances for the same company at the same time. If the first run takes too long for a large school, split it into several jobs using customer account ranges.
