---
draft: true
id: review-write-back-proposals
summary:
  - "Open **Review and process write-back proposals** and filter proposals by the customer or another column."
  - "Remove invalid transaction lines, cancel proposals or delete proposals that are still in Created status."
  - "Check FeeHead validation and reconciliation totals before posting."
keywords: [review write-back proposals, write-back status, remove write-back transaction, cancel write-back proposal, reconcile write-back]
video:
  youtube:
  bunny:
---

# Review write-back proposals

Use the review form to check proposal totals and transaction lines, and to remove or cancel proposals that are not ready to post.

1. Find the proposal

   Go to **Academic management ▸ Write-back ▸ Review and process write-back proposals**.

   Use the filter box to search for a value. It searches **Customer account** by default. Choose another column from the filter list if required.

   Set **Status** to **Created**, **Posted**, **Cancelled** or **All**. The list refreshes as soon as you change the status.

   {/* SCREENSHOT: Review and process write-back proposals as a finance administrator. Crop to Status, filter box and proposal grid. */}
   ![The write-back proposal review form](./images/finops-review-write-back-proposals-1.png)

2. Reconcile the proposal

   Select a write-back ID in the upper grid. Review **Total credit balance** and **Total advance tax** against the student's open balance.

   The Transactions grid shows only the eligible transactions for the selected write-back ID. Review the transaction type, dates, vouchers, posting profile, FeeHead, open balance, tax details and line status.

3. Resolve FeeHead validation

   Check **FeeHead validated** and **Error message** for every transaction.

   Fix the source transaction or remove a line that cannot be corrected. A credit balance is blocked only if the student has advance tax invoices and no advance tax invoice has the same FeeHead.

4. Maintain the proposal

   To remove a transaction, select the line and delete it. This is allowed only when the proposal and transaction line are both in **Created** status.

   Select one or more proposals and choose **Cancel** to change them from **Created** to **Cancelled**. A proposal with posted transactions cannot be cancelled.

   The **Delete** button is available only for proposals in **Created** status. It is unavailable for Posted or Cancelled proposals.

5. Post the ready proposals

   Select one or more proposals and select **Post write-back proposals**. The posting form uses the selected proposals.

   Only Created proposals and Created transaction lines are posted. A proposal remains in Created status if any line fails.
