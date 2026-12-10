---
draft: true
id: create-write-back-proposals
summary:
  - "Open **Create write-back proposals**, enter the cut-off date and aging period, and add optional filters."
  - "The task creates one proposal per eligible inactive student and captures open transactions."
  - "Review the transaction grid for lines that fail FeeHead validation before posting."
keywords: [create write-back proposals, aging write-back, cut-off date, eligible transactions, FeeHead validation]
video:
  youtube:
  bunny:
---

# Create write-back proposals

Use this task to find eligible students and capture their outstanding credit balances and advance tax transactions.

1. Open the proposal task

   Go to **Academic management ▸ Write-back ▸ Create write-back proposals**. You can also open it from **Review and process write-back proposals** by selecting **Create write-back proposals**.

   {/* SCREENSHOT: Create write-back proposals dialog as a finance administrator. Crop to Parameters and Records to include. */}
   ![The Create write-back proposals dialog](./images/finops-create-write-back-proposals-1.png)

2. Set the eligibility parameters

   In **Parameters**, enter:

   - **Cut-off date**: the base date for the aging calculation. It defaults to today.
   - **Aging write-back**: the minimum number of days since the student's reference date. Enter a positive whole number.

3. Add transaction or student filters

   In **Records to include (Filter)**, optionally add ranges for:

   - The student, for example **Customer account** or **Enrolment application status**.
   - The customer transactions, for example **Transaction date**, **Voucher** or **Posting profile**.

   A narrow filter is useful for an initial test.

4. Create the proposals

   Select **OK**. The task creates one write-back ID for each eligible student and captures the eligible open transactions.

   When the task finishes, read the result message. It shows the number of proposals created, the number of eligible transactions captured and the number of transactions that failed FeeHead validation.

5. Check the proposal results

   Open **Academic management ▸ Write-back ▸ Review and process write-back proposals**.

   With **Status** set to **Created**, open each proposal and review the Transactions grid. Check **FeeHead validated** and **Error message** before posting.

   {/* SCREENSHOT: Review and process write-back proposals as a finance administrator. Crop to the proposal grid and transactions grid. Mark FeeHead validated and Error message. */}
   ![The write-back proposal and transaction grids](./images/finops-create-write-back-proposals-2.png)

A transaction that has already been added to another write-back proposal with status Created is skipped. Remove or fix validation failures before posting. Cancel a proposal you do not intend to post.
