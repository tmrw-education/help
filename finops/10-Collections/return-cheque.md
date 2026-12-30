---
draft: true
id: return-cheque
summary:
  - "Open **Cancel receipt**, select **Return cheque**, select a returnable cheque and create a cheque return request."
  - "A normal cheque must be cleared to the bank; a postdated cheque must have status **Paid**."
  - "After approval, select **Process**, then check that the original cheque status is **Cancelled**."
keywords: [return cheque, cheque return, dishonoured cheque, bounced cheque, postdated cheque return, normal cheque return, cancelled cheque]
video:
  youtube:
  bunny:
---

# Return a Cheque

Use the Payment cancellation function to return a normal or postdated cheque that the bank has dishonoured. A cheque return uses the date the cheque was returned, and a returned cheque always credits the bank.

1. Open Return cheque

   From the **F&O dashboard**, go to **Modules ▸ Academic management ▸ Students ▸ All students** and open the student. Select **Cancel receipt**, then open the **Return cheque** tab.

   The list shows the student's cheques with the cheque number, postdated check flag, status, maturity date, bank, amount, method of payment, bridging status and a **Status** column.

   {/* SCREENSHOT: Return cheque tab as a fee clerk. Crop to the cheque list and Status column. */}
   ![The Return cheque tab with the student's cheques and their return status](./images/return-cheque-1.png)

2. Check that the cheque can be returned

   A cheque can be selected only when:

   - The maturity date is on or before today.
   - A normal cheque has **Postdated check = No**, status **Posted**, and the receipt is cleared to the bank.
   - A postdated cheque has **Postdated check = Yes** and status **Paid**.
   - The cheque is not already in a request.

   The **Status** column explains why a cheque cannot be selected, for example **Not matured yet**, **In request** or **Normal cheque not cleared**.

   A normal cheque that is still in bridging cannot be returned from this tab. Use [Cancel a Receipt with Payment Cancellation](./cancel-receipt-payment-cancellation.md), or return it after the bridging clearing is posted.

3. Create the cheque return request

   Tick the cheque and select **Create cheque return request**. The request is created with cancellation type **Cheque return** and today's return date.

   The request covers the cheque and its receipt. The cheque details are copied to the cancellation line during processing.

4. Complete and submit the request

   On the **General** tab, enter the mandatory **Reason code** and **Reason comment**. The comment defaults from the reason code description and you can change it.

   Check the **Related transactions** tab before submitting. It shows the payment vouchers and any linked advance tax invoice, prepayment invoice or sales order line that the cheque return will reverse.

   When an approval workflow is active, select **Workflow** and **Submit**. The approver uses **Approve**, **Reject**, **Request change** or **Delegate**. When no workflow is active, the request is approved automatically.

5. Process and check the return

   Open the approved request and select **Process**. The system checks the cheque rules, setup, reason code and open period before posting anything.

   A returned cheque always credits the bank. The system reverses the payment, reverses any linked advance transactions, settles the reversals, removes any linked advance discount, and completes the request.

   On the **Status** tab, check that the cancellation status is **Completed**. On the original cheque record, check that the cheque status is **Cancelled**. On the cancellation line, check that the cheque details were copied.

   If processing fails, fix the cause shown on the **Status** or **History** tab, then select **Reprocess**. A completed stage or posted journal is not repeated.

This page covers the Payment cancellation cheque return flow. It is separate from the [Cancel a Cheque — Insufficient Funds (NSF)](./cancel-cheque-nsf.md) process, which applies an NSF fee after an insufficient-funds reversal.

For a cheque return recorded manually through the **AMPDC** customer payment journal, use [Process a Cheque Return with Customer Payment Journal](./process-cheque-return-customer-payment-journal.md).
