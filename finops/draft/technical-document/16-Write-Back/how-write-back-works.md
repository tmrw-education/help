---
draft: true
id: how-write-back-works
summary:
  - "Write-back moves unclaimed student credits to other income and reverses related advance tax."
  - "The process creates proposals, lets you review the transactions and then posts free text invoices."
  - "One proposal is created for each student, and each eligible transaction is posted separately."
keywords: [write-back, unclaimed fee advances, outstanding credit balance, advance tax reversal, FeeHead, write-back proposal]
video:
  youtube:
  bunny:
---

# How write-back of unclaimed fee advances works

The write-back process clears outstanding amounts for students who have left or never joined the school. It follows three stages: create proposals, review and reconcile them, and post the transactions.

1. Know when a student is eligible

   The student must be inactive. The system uses the student's **Last date attended** as the reference date. If it is blank, it uses the **Expiration date** of the student's current academic enrolment.

   The reference date must be before the cut-off date. The calculated aging is the cut-off date minus the reference date. The student is eligible when aging is equal to or greater than the **Aging write-back**.

   The student must also have at least one open credit balance or open advance tax transaction. The open amount is used, not the original transaction amount.

2. Know the transaction types

   An outstanding credit balance is an open credit whose posting profile is not the advance tax posting profile. The system creates a positive free text invoice for the open amount and settles it against the credit. The invoice moves the amount to other income sources.

   An advance tax transaction is an open debit with the configured advance tax posting profile. The system creates a negative free text invoice that reverses the advance tax and settles it against the original transaction.

3. Know the three stages

   - **Create write-back proposals**: find eligible students and capture their eligible open transactions.
   - **Review and process write-back proposals**: review, filter, reconcile, remove, cancel or post proposals. The system creates one write-back ID per student.
   - **Post write-back proposals**: create and post free text invoices for each eligible transaction and settle them automatically.

   All three menu items are under **Academic management ▸ Write-back**.

4. Know how validation works

   Every transaction must have a FeeHead. For a credit balance, if the student has advance tax invoices, at least one advance tax invoice must have the same FeeHead as the credit. A student with no advance tax invoice is not blocked.

   A transaction that fails validation remains part of the proposal with **FeeHead validated** cleared and an explanation in the **Error message**. It cannot be posted until the problem is fixed.

5. Know how posting affects the proposal

   Each transaction is posted separately. A successful transaction changes to Posted and shows the write-back invoice, voucher, amount and posting date.

   When all transactions are posted, the write-back ID changes to Posted. If a transaction fails, the proposal remains Created, and the remaining Created lines can be posted again after the problem is fixed.

6. Know the accounting effect

   The write-back credit invoice posts the open student credit to the write-back other income account and reduces or settles the student subledger balance.

   The item sales tax group determines VAT on the credit write-back. For example, a 525 AED application fee originally taxed at 5% can be written back to other income at 0% VAT. A 5,000 AED deposit originally taxed at 0% can be written back at 5% VAT: 4,762 AED goes to other income and 238 AED goes to output VAT.

   The advance tax reversal is a negative free text invoice for the same amount in the advance tax posting profile. It is settled against the original advance tax transaction.
