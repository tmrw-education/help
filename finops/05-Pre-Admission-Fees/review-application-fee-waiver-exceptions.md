---
draft: true
id: review-application-fee-waiver-exceptions
summary:
  - "Review application fees with Waiver processing status = Error."
  - "Read the Waiver message, resolve the cause, and run Process waiver again."
  - "The exception view and manual action are planned future functionality requiring validation."
keywords: [application fee waiver exception, waiver error, waiver processing status, process waiver, waiver exceptions, pre-admission fee error]
video:
  youtube:
  bunny:
---

# Review Application Fee Waiver Exceptions

This draft describes the intended future finance exception review. The **Waiver exceptions** view, **Waiver processing status**, **Waiver message** and **Process waiver** action are planned F&O changes and must be confirmed in the live product.

1. Open the exception view

   From the **F&O dashboard**, open **Modules ▸ Academic Management**, expand **Inquiries and reports**, then expand **Pre-admission fees**, and click **All pre-admission fees**.

   Open the saved view or filter named **Waiver exceptions**, or filter **Waiver processing status** to **Error**.

   Validation required: confirm whether the saved view is named **Waiver exceptions** and whether the planned status label is **Error**.

2. Review the error

   Open the fee row and read **Waiver message**. The message should identify the failed step and the reason.

   Common intended exceptions are:

   - The fee status is Posted, Cancelled or another status not handled by the processor.
   - The ledger period for today's date is closed.
   - The prepayment invoice is already settled or reversed.
   - The open balance is not 525.00 AED.
   - The transaction number or application ID does not match a fee.

   Validation required: confirm the exact error messages and which exceptions the live product will show.

3. Resolve the cause

   Follow the existing finance process for the exception. For example, open the ledger period, correct the fee or prepayment invoice, or refer the fee to the finance owner for manual review.

   Do not run a second posting until you have confirmed the original posting did not complete. A failed record should roll back its transaction, but the live product must be tested.

4. Process the waiver again

   Select the fee row. Click **Process waiver**. The action should run the same processor as the batch for the selected record.

   Validation required: confirm the exact button label and whether the action is enabled for Created and Paid fees only.

5. Check the result

   Refresh the row. A successful reprocessing has fee status **Waived** and **Waiver processing status** = **Processed**. An unresolved exception remains **Error** and the latest readable message appears in **Waiver message**.

   Validation required: confirm whether a successful reprocessing overwrites the previous message and whether the processor keeps a full attempt history.

**Validation questions**

- Is **Waiver exceptions** the final saved-view name?
- Are **Waiver processing status**, **Waiver message** and **Process waiver** the final labels?
- Should **Process waiver** be enabled for Created and Paid fees only?
- Does the processor keep a history of attempts or only the last attempt?
- Which status values are handled automatically, and what should happen for Posted?
- Is the open balance exception shown as a warning or an Error?
- Can a finance user reprocess an Error record without CE resending the waiver?
