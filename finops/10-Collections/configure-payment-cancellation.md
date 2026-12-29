---
draft: true
id: configure-payment-cancellation
summary:
  - "Deploy the Payment cancellation package and labels, then configure the reversal journal name and number sequences."
  - "Set the Payment cancellation parameters, reason codes, related master data, optional workflow and security."
  - "Verify the setup with a test receipt and a test cheque return."
keywords: [configure payment cancellation, payment cancellation setup, cancellation parameters, reversal journal name, cancellation workflow, cancellation security]
video:
  youtube:
  bunny:
---

# Configure Payment Cancellation

Configure the Payment cancellation function in each legal entity where it is used. The system administrator deploys the package and maintains workflow and security. The finance lead configures the journals, parameters, reason codes and master data.

1. Deploy the package and labels

   Deploy the model **GemsTmrw** with the Payment cancellation package, then build and synchronise the database. Add the Payment cancellation labels to the GT label file before the build. Otherwise, new messages show label IDs.

   After deployment, check that these menu items appear:

   - **Accounts receivable ▸ Payments ▸ Cancel payment**.
   - **Accounts receivable ▸ Setup ▸ Payment cancellation parameters**.
   - **Academic management ▸ Students ▸ All students ▸ Collect ▸ Customer balances ▸ Cancel receipt**.

2. Create the reversal journal name

   Go to **General ledger ▸ Journal setup ▸ Journal names** and create a dedicated customer payment journal name for cancellations.

   - **Name**: use the legal entity's naming rule, for example *PCANCEL*.
   - **Journal type**: **Customer payment**.
   - **Voucher series**: use its own number sequence, not a receipt voucher series.
   - **Approval**: do not require journal approval. The request approval replaces it.
   - **Description**: *Payment cancellation reversals*.

   Every cancellation journal is created with this name. Keep it separate from cashier journals.

3. Configure number sequences

   Check that the following number sequences exist:

   - Cancellation request ID, for example format *WSO-PCR000000000*.
   - Prepayment invoice reversal voucher under **Accounts receivable parameters ▸ Number sequences**.
   - Trace number under **General ledger parameters ▸ Number sequences**.
   - Reversal voucher under **General ledger parameters ▸ Number sequences**.

   Processing stops before posting if a required sequence is missing. The message names the missing sequence.

4. Set the Payment cancellation parameters

   Go to **Accounts receivable ▸ Setup ▸ Payment cancellation parameters**.

   - **Reversal journal name**: select the dedicated journal name from step 2.
   - **Recheck same-day rule at processing**: set to **Yes**. A receipt cancellation not processed on the receipt day is refused. This rule does not apply to cheque returns.
   - **Finance support user**: select the user who receives failure or partial-completion notifications.
   - **Settle reversals**: set to **Yes**. Each reversal is settled with the original receipt or advance tax invoice.

   The **Methods of payment** tab lists the methods whose receipts can be cancelled with **Cancel receipt**. If the list is empty, every method is allowed. This list does not apply to cheque returns.

   The **Journal names for Cancel receipt** tab lists the cashier journal names whose receipts can be cancelled from the student form. If the list is empty, receipts from every journal name are shown. A journal name missing from a non-empty list is not offered.

5. Create reason codes

   Go to **Accounts receivable ▸ Setup ▸ Reason codes** and create the codes used for cancellations, for example *Wrong student*, *Wrong amount*, *Duplicate receipt* and *Cheque returned*.

   The request comment defaults from the reason code description and can be changed. If Accounts receivable parameters require a reason code for reversals, every request must have one, including requests that reverse a prepayment invoice.

6. Check related master data

   - **Advance discount policy**: under **Academic management ▸ Setup ▸ Advance discount policy**, check that every policy has a **Charges code**. This charge is removed from the sales line when an advance discount is reversed.
   - **Advance tax posting profile**: under **Accounts receivable parameters**, check that the advance tax posting profile, for example **FAI**, is set. It identifies advance tax free text invoices to reverse.
   - **Ledger periods**: under **General ledger ▸ Ledger calendars**, check that the receipt date or cheque return date is in a period open for Accounts receivable.
   - **Bank accounts and bridging**: normal cheques must be cleared through bridging before they can be returned. Postdated cheques must have status **Paid** and a maturity date on or before today.

7. Configure the approval workflow

   The approval workflow is optional. Go to **Accounts receivable workflows**, select **New**, and choose **Payment cancellation approval**.

   Add an approval step and assign the finance approvers. Set the escalation and time limits used by the legal entity. Save and activate the version.

   When an active workflow exists, request statuses move through the **Workflow** button. When no workflow is active, a new request is approved automatically.

8. Configure security

   The duties are:

   - **Request payment cancellations**: create requests and submit them to workflow.
   - **Approve payment cancellations**: approve or reject requests.
   - **Process payment cancellations**: post approved cancellations and rerun failed requests.
   - **Inquire into payment cancellations**: view requests, lines, history and related transactions.
   - **Maintain payment cancellation setup**: maintain the parameters.

   Add the duties to the appropriate roles. The **Cancel receipt** button on the student form is shown only when a privilege on the user's role grants its menu item. Assigning the duties is not enough.

   To add the menu item:

   1. Sign in as an administrator, open **All students**, then **Options ▸ Page options ▸ Security diagnostics** and note the menu item behind **Cancel receipt**.
   1. In **System administration ▸ Security ▸ Security configuration**, create the privilege **Cancel receipts from student** with that menu item as an entry point and access level **Delete**.
   1. Add the privilege to the duty **Request payment cancellations**.
   1. Select **Publish all**. Unpublished changes have no effect.
   1. Ask the user to sign out and back in, or refresh the browser.

   To keep approval and posting separate, move the **Process** duty to a finance role if a strict split is required.

9. Verify the configuration

   In a test legal entity:

   1. Post a small cash receipt for a test student today.
   1. As a clerk, open the student, select **Collect ▸ Cancel receipt**, select the receipt, enter the reason and create the request.
   1. Submit the request, or set it to **Approved** when no workflow is active.
   1. As an approver, approve it. As a different finance user, select **Process**.
   1. Check that the request is **Completed**, the reversal journal uses the journal name from step 2, the receipt and reversal are settled, and the receipt no longer appears in **Bridged transactions**.
   1. Repeat with a postdated cheque on the **Return cheque** tab.

   If **Cancel receipt** is not visible, check the menu item privilege and published security changes. If no receipts are listed, check the journal name and method of payment lists. If processing stops before posting, check the reversal journal name, number sequences, reason code and open period.
