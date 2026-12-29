---
draft: true
id: how-payment-cancellation-works
summary:
  - "Payment cancellation uses one request to reverse a receipt or cheque return and every linked transaction."
  - "The system runs payment reversal, advance payment reversal, settlement and advance discount removal in order."
  - "A failed request can be reprocessed from the first incomplete stage without posting a completed stage again."
keywords: [payment cancellation, how payment cancellation works, cancellation stages, receipt reversal, cheque return, advance payment reversal]
video:
  youtube:
  bunny:
---

# How Payment Cancellation Works

Payment cancellation replaces manual reversals for a student receipt posted today or a cheque return. One request reverses the payment and every linked transaction the receipt created, records each stage, and leaves a full history.

1. Know the two cancellation types

   - **Receipt cancellation**: a receipt posted today is wrong or must be withdrawn. The reversal date is the receipt date.
   - **Cheque return**: a bank returned a cheque received on a receipt. The reversal date is the date the request is created.

   A receipt is cancelled as a whole. A request cannot cover only one voucher from a receipt.

2. Know what the system finds

   A receipt can contain several vouchers. The system treats each voucher by what it paid:

   - A voucher that paid an outstanding invoice reverses only the payment.
   - A voucher that paid a new fee head reverses the payment and the linked advance tax free text invoice.
   - A voucher that paid an open sales order line in advance reverses the payment, linked prepayment invoice and advance discount.

   The **Related transactions** tab lists the payment vouchers, advance tax invoices, prepayment invoices and sales order lines. The system ticks the rows it can match with certainty.

3. Know the processing stages

   Processing runs in this order:

   - **Payment reversed**: posts a cancellation journal. The reversal credits the bridging account if the receipt is still in bridging, or the bank if it was posted or cleared to the bank. A returned cheque always credits the bank.
   - **Advance payments reversed**: reverses the advance tax free text invoice with a negative invoice, and reverses the linked prepayment invoice with the standard reversal.
   - **Reversals settled**: settles the cancellation with the original receipt and each negative advance tax invoice with its original.
   - **Advance discounts removed**: removes the advance discount charge and clears the discount fields on each open sales order line that the receipt paid in advance.

   The request status shows **Processing** while the stages run, then **Completed**, **Partially completed** or **Error**.

4. Know how sales order lines are restored

   For a line paid by several receipts, cancelling the last receipt restores the earlier payment:

   - **Payment journal** goes back to the previous posted journal batch number.
   - **Total amount paid** keeps the earlier payments and removes only the cancelled receipt's amount.
   - **Amount to pay** comes back by the amount returned.
   - **Not eligible** stays reset only when no earlier payment remains.

   The charge code to remove comes from the advance discount policy on that sales order line. An open line is changed only when it is ticked for **Remove advance discount**.

5. Know the approval and status flow

   When an approval workflow is active, the request starts in **Draft** and moves through **Submitted**, **Approved**, **Change requested** or **Draft** by using the **Workflow** button.

   When no workflow is active, the request is approved automatically on creation. It can still be edited and deleted until it is processed.

   The status **Completed** means every stage finished and every reversal was settled. **Partially completed** means some lines finished and others did not. **Error** means a stage failed and nothing after it was posted.

6. Know how reprocessing works

   Before posting, the system checks approval, duplicates, setup, reason code, open period and the transaction rows. If a check fails, nothing is posted.

   After a failure, fix the cause and select **Reprocess**. A completed stage or posted journal is not repeated. An unposted reversal journal from an earlier run is posted, not recreated. A prepayment reversal already posted by hand can be found and completed.

   The **History** tab records decisions, field changes, stages and errors. The finance support user is notified when processing fails or is partially completed.

Use [Cancel a Receipt with Payment Cancellation](./cancel-receipt-payment-cancellation.md) to create a receipt cancellation request, or [Return a Cheque](./return-cheque.md) to create a cheque return request.
