---
draft: true
id: transfer-customer-credit-balance
summary:
  - "Open the student's account and select **Transfer** on the **School billing** tab."
  - "Choose a **Student transfer**, **Sibling transfer** or **Reclassify FeeHead**, then confirm the marked credit lines."
  - "The system reverses marked advance tax invoices, posts the journals and settles the credit."
keywords: [transfer customer credit, transfer credit balance, intercompany transfer, student transfer, sibling transfer, reclassify feehead, advance tax reversal, finance and operations]
video:
  youtube:
  bunny:
---

# Transfer Customer Credit Balance

Use **Transfer** to move an open customer credit to another account or to a different FeeHead on the same account. You can transfer credit to the same student in another school, to a sibling, or reclassify it to another FeeHead.

The transfer validates the student account, destination, intercompany setup and FeeHead configuration before posting. You can include or exclude specific transaction lines on the confirmation screen.

1. Open the student's credit account

   Go to **Accounts receivable ▸ Customers ▸ All customers** and open the student account that holds the credit. The account must have at least one open credit transaction that is not posted with the advance tax posting profile.

   On the **School billing** tab of the Action Pane, open **Transfer journal** and select **Transfer**.

   {/* SCREENSHOT: All customers form as finance staff. Crop to the student account and the Transfer action under School billing. Mark Transfer. */}
   ![The All customers form with the Transfer action on the School billing tab](./images/finops-transfer-customer-credit-balance-1.png)

2. Choose the transfer type

   In the **Transfer Customer Credit** dialog, select one of the following options:

   - **Student transfer**: moves the credit to the same student's account in the destination school.
   - **Sibling transfer**: moves the credit to a sibling in the same school or another school.
   - **Reclassify FeeHead**: moves the credit to another FeeHead on the same student's account.

   Selecting one option clears the other two. The **Posting date** is today's date and is used for all journals and invoices created by the transfer.

   {/* SCREENSHOT: Transfer Customer Credit dialog. Crop to the transfer type options and Posting date. Mark the three options. */}
   ![The Transfer Customer Credit dialog with the three transfer type options](./images/finops-transfer-customer-credit-balance-2.png)

3. Confirm the receiving account

   Review the receiving details.

   - For a **Student transfer**, the **Destination school** comes from the student's account and **Student account** is filled automatically using the same person, or party.
   - For a **Sibling transfer**, select the sibling in **Student account**. The lookup lists active siblings in any school.
   - For a **Reclassify FeeHead** transfer, **Destination school** is the current school and **Student account** is the current account.

   You can use **Records to include** to filter the student's open transactions by an invoice or other available criteria.

   {/* SCREENSHOT: Transfer Customer Credit dialog. Crop to Destination school, Student account and Records to include. Mark the receiving fields. */}
   ![The Transfer Customer Credit dialog with receiving account fields](./images/finops-transfer-customer-credit-balance-3.png)

4. Review the transactions

   Select **OK**. The **Transfer credit balance for** screen lists open credits and transactions posted with the advance tax posting profile.

   On a credit line, use **Mark transfer** to include or exclude the credit. Selected credit lines default to their open balance. You can reduce the amount but it must remain negative and cannot exceed the open balance.

   On an advance tax invoice line, use **Reverse adv tax** to include or exclude the invoice. Enter a positive reversal amount that does not exceed the invoice's open balance.

   For **Sibling transfer** or **Reclassify FeeHead**, the **New FeeHead** defaults to the current FeeHead. For a sibling transfer, you can keep it unchanged or change it to any active FeeHead. For a reclassification, it must be different from the current FeeHead.

   If a FeeHead has an advance tax invoice, the total credit transferred for that FeeHead must equal the total advance tax reversal for that FeeHead.

   {/* SCREENSHOT: Transfer credit balance for screen. Crop to Mark transfer, Reverse adv tax, Amount to transfer and New FeeHead columns. Mark the editable fields. */}
   ![The transfer confirmation screen with credit and advance tax invoice lines](./images/finops-transfer-customer-credit-balance-4.png)

5. Post the transfer

   Select **OK** to post. Each marked advance tax invoice is reversed, the original credit is settled, and the new credit is posted and automatically settled where possible.

   If the transfer is fully posted, the message bar lists each journal and voucher number followed by **Transfer credit process completed**. Select **Cancel** to leave without posting.

   After posting, open **Customer transactions** for the sending account and the receiving account. Confirm that the transferred credits are closed or reduced and use **View settlements** to check which transactions were settled together.

   {/* SCREENSHOT: Customer transactions as finance staff. Crop to the new credit, reversed advance tax invoice and View settlements action. Mark the result to check. */}
   ![Customer transactions showing the posted credit transfer and settlement](./images/finops-transfer-customer-credit-balance-5.png)
