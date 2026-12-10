---
draft: true
id: post-write-back-proposals
summary:
  - "Enter a posting date in an open ledger period and post only selected Created proposals."
  - "Credit balances create positive write-back invoices and advance tax creates negative reversals."
  - "Each transaction posts separately and settlement must fully match the transaction before it is accepted."
keywords: [post write-back proposals, write-back free text invoice, advance tax reversal, automatic settlement, posting date]
video:
  youtube:
  bunny:
---

# Post write-back proposals

Use this task to post the remaining Created transactions and settle their write-back invoices automatically.

1. Open the posting task

   Go to **Academic management ▸ Write-back ▸ Post write-back proposals**. You can also open it by selecting proposals on the review form and choosing **Post write-back proposals**.

   The review form posts only the proposals you selected.

   {/* SCREENSHOT: Post write-back proposals dialog as a finance administrator. Crop to Posting date and Records to include. */}
   ![The Post write-back proposals dialog](./images/finops-post-write-back-proposals-1.png)

2. Set the posting date

   Enter **Posting date**. The system uses it as the invoice date for every positive write-back invoice and negative advance tax reversal.

   Use a date in an open ledger period.

3. Limit the records

   In **Records to include (Filter)**, use filters such as **Write-back ID**, **Customer account**, **Cut-off date** or **Status**.

   **Status** defaults to **Created**. The task posts only Created proposals and Created transaction lines.

4. Post the selected proposals

   Select **OK**. Each transaction is processed independently, so one failed transaction does not stop another transaction from posting.

   For an outstanding credit balance, the system creates a positive free text invoice using:

   - The student's customer account.
   - The write-back invoice template's posting profile and sales tax settings.
   - The other income main account from the template line.
   - The customer's sales tax group.
   - The matching fee type's write-back item sales tax group, or the template fallback.
   - The open credit amount.

   For advance tax, the system creates a negative free text invoice using the advance tax reversal process. It uses the original advance tax posting profile, tax groups and main account, and starts the description with Cancel.

5. Confirm automatic settlement

   The system settles each write-back invoice with the oldest open matching transaction first. Transactions settle only by:

   - The same FeeHead.
   - Advance tax transactions with advance tax transactions.
   - Non-advance-tax transactions with non-advance-tax transactions.

   If the invoice cannot be fully settled, the system rolls back the posting. The line remains in Created status and the reason appears in **Error message**.

6. Check the results

   A successful line changes to **Posted** and shows the write-back invoice, write-back voucher, write-back amount and posting date.

   When all lines for a write-back ID are posted, the proposal changes to **Posted** and shows the posting date and the user who posted it.

   If any line fails, the proposal remains **Created**. Fix the cause and run the task again. Only the remaining Created lines are posted.
