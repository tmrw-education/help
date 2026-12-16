---
draft: true
id: set-up-write-off
summary:
  - "Set up the Write-off ID number sequence, eligible posting profiles and write-off journal before the first run."
  - "Configure the default reason and offset account in Credit and collections parameters."
  - "Assign the GT_WriteOffMaintain or GT_WriteOffView security duty."
keywords: [set up write-off, Write-off ID, posting profiles, write-off journal, write-off reason, offset account]
video:
  youtube:
  bunny:
---

# Set up write-off

Complete this setup in each legal entity before running the write-off process. The proposal and posting tasks stop with a message if required setup is missing.

1. Set the Write-off ID number sequence

   Go to **Academic management ▸ Setup ▸ Fee schedule parameters** and open the **Number sequences** page.

   Assign a number sequence to **Write-off ID**. The sequence creates identifiers such as WSO-WO-000000006.

   If **Write-off ID** is not available, ask the system administrator to register the number sequence reference once in the environment.

   {/* SCREENSHOT: Fee schedule parameters Number sequences page. Mark Write-off ID and the assigned number sequence. */}
   ![The Fee schedule parameters Number sequences page](./images/finops-set-up-write-off-1.png)

2. Configure the eligible posting profiles

   Go to **Credit and collections ▸ Setup ▸ Accounts receivable parameters** and open **Ledger and sales tax ▸ Posting**.

   Set:

   - **Posting profile**: the normal customer posting profile, for example STR.
   - **Posting profile with prepayment journal voucher**: the prepayment posting profile.

   Vouchers on other posting profiles are ignored when proposals are created and are rejected again during posting.

   {/* SCREENSHOT: Accounts receivable parameters Posting setup. Mark both posting profile fields. */}
   ![The eligible posting profile fields](./images/finops-set-up-write-off-2.png)

3. Configure the write-off journal

   Go to **Credit and collections ▸ Setup ▸ Accounts receivable parameters** and open **Collections**.

   In **Write-off**, set:

   - **Write-off journal**: a journal name of type **Daily** with a voucher series.
   - **Default write-off reason**: an existing reason code that is stamped on every write-off journal line.
   - **Offset account**: the main account next to the default write-off reason.

   For example, use journal name AMWOJ, reason code WRITEOFF and offset account 620000256.

   Default financial dimensions on the write-off journal name fill dimensions that remain empty after the voucher and customer dimensions are applied.

   {/* SCREENSHOT: Accounts receivable parameters Collections section. Mark the three Write-off fields. */}
   ![The write-off journal, reason and offset account setup](./images/finops-set-up-write-off-3.png)

4. Confirm the journal name setup

   Go to **General ledger ▸ Journal setup ▸ Journal names** and open the write-off journal name.

   Confirm the journal name is of type **Daily** and has a voucher series. This prevents posting tasks from creating unusable journals.

5. Assign security access

   Go to **System administration ▸ Security** and assign the required duty:

   - **GT_WriteOffMaintain**: full access to create, review, cancel, remove lines and post proposals.
   - **GT_WriteOffView**: read-only access to the review form.

   System administrators see the menu items automatically. Other users need a security role containing one of these duties.
