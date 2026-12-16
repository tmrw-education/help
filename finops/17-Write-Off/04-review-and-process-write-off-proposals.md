---
draft: true
id: review-and-process-write-off-proposals
summary:
  - "Filter proposals by status, Write-off ID, customer account or name."
  - "Reconcile the proposal and transaction grids before posting."
  - "Remove voucher lines, cancel proposals or delete eligible proposals."
keywords: [review write-off proposals, process write-off proposals, remove voucher line, cancel write-off proposal, write-off status]
video:
  youtube:
  bunny:
---

# Review and process write-off proposals

Use the review form to reconcile proposals, remove vouchers that should not be written off and start posting.

1. Open the review form

   Go to **Academic management ▸ Write-off ▸ Review and process write-off proposals**.

   The proposal grid appears at the top and the Transactions grid appears below it.

   {/* SCREENSHOT: Review and process write-off proposals form. Mark Status, proposal grid and Transactions grid. */}
   ![The write-off proposal and transactions grids](./images/finops-review-and-process-write-off-proposals-1.png)

2. Filter the proposals

   Use **Status** to show **All**, **Created**, **Journal created**, **Posted** or **Cancelled**. The form opens with **Created** selected.

   Use the standard Filter box to search for a **Write-off ID**, customer account or name.

   The Transactions grid shows only the lines for the proposal currently selected in the proposal grid.

3. Reconcile proposal details

   Select a proposal and check:

   - **Customer account** and **Name**
   - **Start date**, **Last date attended** and **Expiration date**
   - **Total balance**
   - The original cut-off date, aging, date criteria and credit balance option
   - **Write-off journal**, if one has been created

   **Posting date** and **Posted by** are filled when the proposal is posted.

4. Reconcile the transaction lines

   For each line, review:

   - Transaction type, dates and aging
   - Voucher, invoice, description and posting profile
   - Currency, financial dimension, amount and open balance
   - VAT amount and VAT code
   - Status, write-off invoice, write-off voucher and write-off amount
   - Error message, when a posting check fails

   The write-off amount is negative for a debit balance.

5. Remove an unneeded voucher

   Select a line that is **Created** on an open proposal and choose **Remove voucher line**.

   The line is removed and will not be written off. This does not settle or change the original voucher.

6. Cancel or delete a proposal

   Select **Cancel** when the proposal is **Created** or **Journal created** and has no posted lines.

   Cancellation changes the proposal and its open lines to **Cancelled**. If the lines are in an open write-off journal, only that proposal's lines are removed. The journal is deleted only if no lines remain.

   Select **Delete** only for a **Created** proposal with no journal or posted lines.

7. Start posting

   Select one or more **Created** or **Journal created** proposals and choose **Post Write-off proposals** on the **Write-off** tab.

   The posting task processes the selected proposals. Review the journal or use automatic posting in the next stage.
