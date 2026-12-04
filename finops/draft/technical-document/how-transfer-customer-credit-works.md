---
draft: true
id: how-transfer-customer-credit-works
summary:
  - "The transfer reverses marked advance tax invoices, posts the transfer journals and settles the original credits."
  - "**Student transfer** sends credit to the same student, **Sibling transfer** sends it to a sibling and **Reclassify FeeHead** changes the FeeHead."
  - "Automatic settlement and email notification depend on the relevant fee schedule and intercompany setup."
keywords: [how credit transfer works, student transfer, sibling transfer, reclassify feehead, advance tax, settlement, intercompany credit]
video:
  youtube:
  bunny:
---

# How transfer customer credit works

The Transfer Customer Credit function moves open credit without a manual journal. The posting date from the transfer dialog is used for all journals and advance tax invoices created by the process.

1. Know the transfer options

   - **Student transfer**: moves credit to the same person's account in another school.
   - **Sibling transfer**: moves credit to an active sibling account in the same or another school.
   - **Reclassify FeeHead**: moves credit to another FeeHead on the same student's account.

   In a **Student transfer**, the destination school and account are determined by the destination school and party match. In a **Sibling transfer**, the receiving account and school come from the sibling you select. In a **Reclassify FeeHead** transfer, the sending and receiving account is the same account.

2. Understand the posting sequence

   For each marked advance tax invoice, the system creates a negative free text invoice with a description beginning with **Cancel** and settles it against the original advance tax invoice. It then reverses the original credit as a sending-school debit and settles the original credit for the amount entered.

   The receiving posting depends on the option:

   - **Student transfer**: posts a credit in the destination school and attempts to settle open invoices in the receiving account.
   - **Sibling transfer**: posts the sibling credit in the current or receiving school and attempts to settle its open invoices.
   - **Reclassify FeeHead**: debits the old FeeHead and credits the new FeeHead on the same account.

   A new advance tax invoice is created only after automatic settlement leaves a remaining credit. It is created for sibling transfers in the same school and reclassification transfers, but not for student transfers or sibling transfers to another school.

   {/* SCREENSHOT: Transfer credit balance for confirmation screen. Crop to the marked credit lines and advance tax invoice lines. */}
   ![The confirmation screen showing how the selected credits and advance tax invoices participate in the transfer](./images/finops-how-transfer-customer-credit-works-1.png)

3. Understand automatic settlement

   Automatic settlement runs only when **Auto settle prepayments** is set to **Yes** in Fee schedule parameters. It matches opposite-sign transactions by FeeHead, from oldest to newest.

   Advance tax transactions settle only with advance tax transactions. Other transactions settle only with non-advance-tax transactions, and prepayments are excluded. A partial settlement closes the smaller amount and leaves the remaining amount open.

   For a remaining sibling or reclassified credit, the system creates an advance tax invoice after the final settlement attempt. If the credit is fully settled, no advance tax invoice is created.
