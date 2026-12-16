---
draft: true
id: create-write-off-proposals
summary:
  - "Open **Create Write-off proposals** and enter the cut-off date, aging period and date criteria."
  - "The task creates one proposal per student and one line per eligible open voucher."
  - "Use **Include credit balances** only when credit balance vouchers should be included."
keywords: [create write-off proposals, cut-off date, aging write-off, date criteria, include credit balances]
video:
  youtube:
  bunny:
---

# Create write-off proposals

Use this task to identify eligible student debit balances or debit and credit balances and capture them in write-off proposals.

1. Open the proposal task

   Go to **Academic management ▸ Write-off ▸ Create Write-off proposals**.

   You can also open it from **Review and process write-off proposals** by selecting **Create Write-off proposals** on the **Write-off** tab.

   {/* SCREENSHOT: Create Write-off proposals dialog. Mark Parameters and Records to include. */}
   ![The Create Write-off proposals dialog](./images/finops-create-write-off-proposals-1.png)

2. Set the proposal parameters

   In **Parameters**, enter:

   - **Cut-off date**: the base date used to calculate voucher aging. Vouchers dated after this date are excluded.
   - **Aging write-off**: the minimum number of days between the selected voucher date and the cut-off date.
   - **Include credit balances**: select **No** to include outstanding debit balances only. Select **Yes** to include outstanding credit balances as well.
   - **Date criteria**: select **Transaction date**, **Due date** or **Document date**.

   When **Due date** or **Document date** is blank, the transaction date is used.

3. Limit the students processed

   Under **Records to include**, select **Filter**.

   Add filters for values such as customer account, student status, customer type or enrolment application status.

   A narrow filter is useful for an initial reconciliation.

4. Create the proposals

   Select **OK**. The task creates a unique **Write-off ID** for each student with eligible vouchers and one transaction line per eligible voucher.

   Students with no eligible voucher get no proposal. The task can run immediately or be scheduled in batch.

5. Check the result

   When the task finishes, read the information message. It shows how many proposals and transaction lines were created.

   Open **Academic management ▸ Write-off ▸ Review and process write-off proposals** and set **Status** to **Created**.

   A voucher is included only if it is open, its balance is eligible, its posting profile is eligible and its aging meets **Aging write-off**. It is also excluded if it is already on another open write-off proposal.
