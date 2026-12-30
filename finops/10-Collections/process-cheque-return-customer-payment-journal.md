---
draft: true
id: process-cheque-return-customer-payment-journal
summary:
  - "Create a customer payment journal using **AMPDC**, enter the student account and returned cheque amount on the Debit side, and set the offset account to the bank."
  - "On **Postdated checks**, enter the original cheque number and issuing bank, then use today's date for **Date**, **Received date** and **Maturity date**."
  - "Post the journal, review **Customer postdated checks**, and run the **Cheque Return** report."
keywords: [cheque return, returned cheque, customer payment journal, AMPDC, postdated checks, customer postdated checks, cheque return report, bounced cheque]
video:
  youtube:
  bunny:
---

# Process a Cheque Return with Customer Payment Journal

Use this process when a student's cheque is returned by the bank and you need to record the return in a customer payment journal. The journal debits the student account and credits the bank, then records the original cheque on the **Postdated checks** tab so it appears on the returned cheque report.

The system only allows posting with today's date. Future dates are not accepted, so use today's date for the journal line **Date**, **Received date** and **Maturity date**.

1. Create the journal

   From the **F&O dashboard**, go to **Modules ▸ Accounts receivable ▸ Payments ▸ Customer payment journal**. Click **New** and select the journal name **AMPDC**.

   Rename the **Description** so the journal can be identified, for example with the student name and cheque number. Click **Lines**.

   {/* SCREENSHOT: Customer payment journal header as a finance user. Crop to Name and Description. */}
   ![Customer payment journal header with AMPDC selected and a descriptive journal Description](./images/process-cheque-return-customer-payment-journal-1.png)

2. Enter the journal line

   On the journal line, complete the following:

   - **Account** — select the student account.
   - **Date** — enter today's date.
   - **Debit** — enter the returned cheque amount.
   - **Method of payment** — select **Cheque**.
   - **Offset account type** — select **Bank**.
   - **Offset account** — select the bank account for the offset.
   - **Payment reference** — enter the payment reference.

   Validate and review the financial dimensions for both the **Account** and **Offset account**.

   {/* SCREENSHOT: Customer payment journal lines as a finance user. Crop to Account, Date, Debit, Method of payment, Offset account type, Offset account and Payment reference. */}
   ![Customer payment journal line with the student account on the Debit side and the bank as the offset account](./images/process-cheque-return-customer-payment-journal-2.png)

3. Complete the Postdated checks tab

   Open the **Postdated checks** tab and complete the following:

   - **Check number** — enter the original cheque number.
   - **Issuing bank branch** — enter the issuing bank branch from the cheque.
   - **Issuing bank name** — enter the issuing bank name from the cheque.
   - **Received date** — enter today's date.
   - **Maturity date** — enter today's date.

   {/* SCREENSHOT: Postdated checks tab as a finance user. Crop to Check number, Issuing bank branch, Issuing bank name, Received date and Maturity date. */}
   ![Postdated checks tab with the original cheque number, issuing bank details and today's dates](./images/process-cheque-return-customer-payment-journal-3.png)

4. Post the journal

   Click **Post** and confirm that the journal posts without errors.

5. Review the postdated cheque table

   Search the menu for **Customer postdated checks** and open it. Confirm that the cheque is listed with the correct student, cheque number, bank and amount.

   {/* SCREENSHOT: Customer postdated checks as a finance user. Crop to the returned cheque row and its student, cheque number, bank and amount. */}
   ![Customer postdated checks table with the returned cheque listed](./images/process-cheque-return-customer-payment-journal-4.png)

6. Run the returned cheque report

   Run the **Cheque Return** report from **Cheque collection, clearance and return details** for today's date.

   Check that the cheque appears with the correct student ID, receipt number, cheque number, return date and amount.

   {/* SCREENSHOT: Cheque Return report as a finance user. Crop to the returned cheque row and its student ID, receipt number, cheque number, return date and amount. */}
   ![Cheque Return report showing the posted cheque return](./images/process-cheque-return-customer-payment-journal-5.png)

This process is for a cheque return recorded through the **AMPDC** customer payment journal. It is separate from the [Cancel a Cheque — Insufficient Funds (NSF)](./cancel-cheque-nsf.md) process, which reverses an insufficient-funds payment and applies an NSF fee.
