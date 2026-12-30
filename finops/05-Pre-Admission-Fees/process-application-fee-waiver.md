---
draft: true
id: process-application-fee-waiver
summary:
  - "Use the current manual process to waive a Created or Paid application fee."
  - "The intended future process receives the waiver from CE, processes it in F&O, and records Waived or Error."
  - "Validation is required for the planned labels, status rules and exception behaviour."
keywords: [application fee waiver, waive application fee, pre-admission fee waiver, waiver processing status, process waiver, reverse advance tax]
video:
  youtube:
  bunny:
---

# Process an Application Fee Waiver

This draft combines the current manual process with the intended future automation for validation. The future process is not confirmed as available in the live product.

**Current manual process**

The school decides to waive an application fee in CE. A finance user then finds the fee in F&O and completes the reversal.

1. Find the application fee

   From the **F&O dashboard**, open **Modules ▸ Academic Management**, expand **Inquiries and reports**, then expand **Pre-admission fees**, and click **All pre-admission fees**. Find the application fee by student account, transaction number or application reference.

2. Set the waiver flag

   Select the fee row. Click **Edit**, tick the waiver checkbox, and click **Save**.

   Validation required: the current product may use **Waive** or **Waiver** as the checkbox label. The existing help page uses **Waive**, while the design document proposes **Waiver**.

3. Cancel a fee in status Created

   Click **Cancel**. In the dialog, set **Reverse posting date** to today's date and click **OK**. The target result is **Waived**.

4. Cancel and reverse advance tax for a fee in status Paid

   Complete the same Cancel steps as a Created fee. Then open the student's **Customer transactions**. Find the customer prepayment transaction for the application fee, choose **Reverse**, and select **Reverse advance tax**.

   Set **Amount to reverse** to the full open balance, which is expected to be 525.00 AED, and set the date to today. Confirm the prompt to post the negative free text invoice and settle it against the customer prepayment invoice.

   The 525.00 AED payment remains as an open customer credit. The refund or reallocation follows the existing refund process.

   Validation required: confirm the exact current labels and the current Paid-fee sequence. The design document says the current manual process is Cancel first, then Reverse advance tax. The technical order is an open question.

**Intended future process**

The intended future process separates the CE waiver request from the F&O posting. CE sends the waiver flag to F&O. F&O records the request, then a recurring batch processes the posting outside the integration call.

1. CE sends the waiver

   CE sets the waiver flag to Yes for an application fee. The request is identified by the CE application reference and/or the F&O transaction number.

   Validation required: confirm which match key CE will send. The design document lists transaction number, application ID or both as an open question.

2. F&O records the request

   The existing pre-admission fee entity receives the waiver flag, ticks the waiver box, and sets **Waiver processing status** to **Pending**. No posting happens in the integration call.

3. The batch processes the request

   A recurring batch picks up Pending records every 10 minutes. Each record is processed in its own transaction.

   Validation required: confirm whether processing should be immediate on receipt or recurring batch. The design document recommends recurring batch.

4. A Created fee is cancelled

   The processor reads the fee status at processing time. If the status is **Created**, it runs the standard Cancel process with the reverse posting date set to today's date in the DAA legal entity's time zone. It then sets the fee status to **Waived**.

5. A Paid fee is cancelled and advance tax is reversed

   If the status is **Paid**, the processor runs Cancel, finds the customer prepayment transaction for the fee, and runs **Reverse advance tax** for the full open balance dated today. It then sets the fee status to **Waived**.

   The payment remains as an open customer credit. The refund or reallocation process is not part of the waiver.

   Validation required: confirm whether Cancel is allowed for a Paid fee and whether Cancel should run before or after Reverse advance tax. The design document lists this as an open question.

6. Check the result

   A successful request has fee status **Waived** and **Waiver processing status** = **Processed**. An exception has **Waiver processing status** = **Error** and a readable **Waiver message**.

   A repeated waiver request for an already Waived fee changes nothing. A No sent after a processed waiver is rejected.

   Validation required: confirm the exact status labels, batch recurrence, CE read-back method and whether CE needs a pushed outcome.

**Validation questions**

- What is the exact current checkbox label: **Waive** or **Waiver**?
- For a Paid fee, is Cancel allowed and which order should Cancel and Reverse advance tax use?
- What should happen for a fee in status Posted?
- How is the applicant's 525.00 AED payment refunded or reallocated after a Paid fee is waived?
- Should processing be immediate or use the recurring batch?
- Does CE need a pushed outcome, or is read-back of status enough?
- Which match key will CE send: transaction number, application ID or both?
- Are the planned labels **Process waiver**, **Waiver processing status**, **Waiver message** and **Waiver exceptions** final?

The videos show Waiver Testing meetings and CE/Salesforce to F&O integration testing. They do not confirm every live user-guide label or the current manual Paid-fee sequence.
