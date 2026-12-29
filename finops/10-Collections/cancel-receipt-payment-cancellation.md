---
draft: true
id: cancel-receipt-payment-cancellation
summary:
  - "Open **Cancel receipt** from the student, select today's receipt, enter a reason, then create a cancellation request."
  - "Submit the request to the approval workflow, or use the automatically approved request when no workflow is active."
  - "After approval, select **Process**, then check that the request is **Completed**."
keywords: [cancel receipt, payment cancellation, cancellation request, cancel student receipt, reverse receipt, approve cancellation, process cancellation]
video:
  youtube:
  bunny:
---

# Cancel a Receipt with Payment Cancellation

Use the Payment cancellation function to cancel a student receipt posted today. The request reverses the payment and any linked advance tax invoice, prepayment invoice or advance discount, then settles the reversals with their originals.

1. Open Cancel receipt

   From the **F&O dashboard**, go to **Modules ▸ Academic management ▸ Students ▸ All students** and open the student. Select **Cancel receipt**.

   The **Cancel receipt** page opens for the student and shows the business date. On the **Receipt** tab, the receipts posted today are listed.

   {/* SCREENSHOT: Cancel receipt page as a fee clerk. Crop to the Receipt tab and the receipt list. */}
   ![The Cancel receipt page with today's receipts listed on the Receipt tab](./images/cancel-receipt-payment-cancellation-1.png)

2. Select the receipt

   Tick the receipt line to cancel. Ticking one line selects every line with the same journal batch number, because a receipt is always cancelled as a whole.

   Use **View voucher** to check the posting. Use **Open existing request** if the receipt is already in a request.

   A receipt already cancelled, in another open request or not allowed is shown with a status and cannot be selected.

3. Create the request

   Select **Create cancellation request**. The request opens in **Draft** when an approval workflow is active. When no workflow is active, the request is approved automatically.

   The request covers one student and one journal batch number. It cannot cover only one voucher from a receipt.

4. Complete the request

   On the **General** tab, enter the mandatory **Reason code** and **Reason comment**. The comment defaults from the reason code description and you can change it.

   On the **Related transactions** tab, check the transactions the system found. It lists the payment vouchers, advance tax free text invoices, prepayment invoices and sales order lines that belong to the receipt. The system ticks the rows it can match with certainty.

   A row that the system cannot match with certainty is listed for information and recorded on the **History** tab. While the request is in **Draft**, **Change requested** or automatically approved and not yet processed, you can select **Retrieve transactions** and change the ticks.

   {/* SCREENSHOT: Request page as a fee clerk. Crop to General and Related transactions tabs. */}
   ![The payment cancellation request with Reason code, Reason comment and Related transactions](./images/cancel-receipt-payment-cancellation-2.png)

5. Submit or approve the request

   When an approval workflow is active, select **Workflow** and **Submit**. The approver uses **Approve**, **Reject**, **Request change** or **Delegate**.

   If the approver requests a change, edit the request and resubmit it. When no workflow is active, a new request is already **Approved** and **Approved by** is the user who created it.

   A request with an active workflow is controlled by the workflow. Use the **Workflow** button to change its status.

6. Process the request

   Open the approved request and select **Process**. The system checks the setup, reason code, open period, duplicate requests and same-day rule before posting anything.

   Processing runs the stages in order:

   - Payment reversed.
   - Advance payments reversed.
   - Reversals settled.
   - Advance discounts removed.

   The request status becomes **Processing**, then **Completed**, **Partially completed** or **Error**.

7. Check the result

   On the **Status** tab, check that the cancellation status is **Completed** and the processing message is clear.

   Check the **Receipts**, **Related transactions** and **History** tabs for the reversal journal, vouchers, settlement and stages.

   On the student's transactions, the original receipt and cancellation should be settled together. The invoices the receipt paid should be open again. On **Cash and bank management ▸ Bridged transactions**, neither the original receipt nor its cancellation should appear.

   If the status is **Error** or **Partially completed**, fix the cause shown on the **Status** or **History** tab, then select **Reprocess**. A completed stage or posted journal is not repeated.

The receipt must be posted today. A receipt can be in only one open request. The method of payment must be allowed in the Payment cancellation parameters. If the receipt is not listed, check the journal name and method of payment setup or use [Return a cheque](./return-cheque.md) when the transaction is a cheque return.
