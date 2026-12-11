---
draft: true
id: review-auto-customer-settlement
summary:
  - "For a manual run, read the messages in the Action centre."
  - "For a batch run, open Batch job history and review the Log."
  - "Confirm settled vouchers on the customer's Transactions page."
keywords: [review automatic settlement, batch job log, Action centre, settled voucher, customer transactions]
video:
  youtube:
  bunny:
---

# Review automatic customer settlement

The task writes a start line, one line for each settled credit voucher and a summary line to the run log. Use these lines to confirm settled amounts and investigate failures or skipped vouchers.

{/* TO VERIFY BEFORE PUBLISHING: Confirm the exact log text and Action centre behaviour against a completed DEV run. */}

1. Review a manual run

   Open the Action centre and read the messages produced by the task.

2. Review a batch run

   Open **System administration ▸ Inquiries ▸ Batch jobs**.

   Select the **Auto customer settlement by FeeHead** job and open **Batch job history**.

   Open **Log**.

   {/* SCREENSHOT: Batch job history as an administrator. Crop to the job, Batch job history and Log. Mark Log. */}
   ![The batch job history log for automatic customer settlement](./images/finops-review-auto-customer-settlement-1.png)

3. Read the log

   The log contains:

   - A start line that shows the company, all-outstanding-transactions mode and settlement date.
   - A settled voucher line for each credit that was settled, including customer, voucher, FeeHead, posting profile and amount.
   - A summary line that shows customers processed, vouchers settled, unmatched credits, skipped vouchers and failed vouchers.

   If the summary contains failed vouchers, read the error line and the message immediately before it for the reason.

4. Check a customer's transactions

   Open **Accounts receivable ▸ Customers ▸ All customers** and select the customer.

   Open **Transactions**.

   Settled vouchers show a closed date equal to the run date.

   Use **Settle transactions** on the customer to review amounts that remain open.

   {/* SCREENSHOT: Customer Transactions page. Crop to the voucher list, closed date and the Settle transactions action. Mark the settled voucher and closed date. */}
   ![Customer transactions showing the closed date and remaining open transactions](./images/finops-review-auto-customer-settlement-2.png)

To reverse a settlement, use the standard **Undo settlement** function on the customer.
