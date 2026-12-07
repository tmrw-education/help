---
draft: true
id: configure-auto-customer-settlement
summary:
  - "Enable automatic settlement and set the FeeHead dimension in Fee schedule parameters."
  - "Confirm the General, Prepayment and advance tax posting profiles in Accounts receivable parameters."
  - "Assign the Academic management admin role and create a batch job for each legal entity."
keywords: [configure auto customer settlement, FeeHead, prepayment posting profile, advance tax posting profile, academic management admin]
video:
  youtube:
  bunny:
---

# Configure automatic customer settlement

Complete this setup once in each school before you run Auto customer settlement by FeeHead. The task only processes transactions in the legal entity where the batch job runs.

{/* TO VERIFY BEFORE PUBLISHING: Confirm that the build package v2 is compiled and available in the DEV environment. */}

1. Enable automatic settlement

   Open **Modules ▸ Academic management ▸ Setup ▸ Fee schedule parameters**.

   On the General settings, set **Auto settle prepayments** to **Yes**.

   Enter the name of the financial dimension used for FeeHead in **FeeHead dimension name**.

   {/* SCREENSHOT: Fee schedule parameters as an Academic management admin. Crop to the Auto settle prepayments and FeeHead dimension name fields. Mark both fields. */}
   ![Fee schedule parameters showing the automatic settlement and FeeHead dimension settings](./images/finops-configure-auto-customer-settlement-1.png)

2. Check the Accounts receivable posting profiles

   Open **Accounts receivable ▸ Setup ▸ Accounts receivable parameters**.

   Confirm the following settings:

   - **Posting profile (General)**: identifies the normal fee posting profile.
   - **Prepayment posting profile**: identifies eligible customer prepayment journal vouchers. If it is blank, the task uses the General posting profile.
   - **Advance tax invoice posting profile**: identifies advance tax vouchers. These settle only with other advance tax vouchers.

   {/* SCREENSHOT: Accounts receivable parameters as an Academic management admin. Crop to the General, Prepayment and advance tax posting profile fields. Mark all three fields. */}
   ![Accounts receivable parameters showing the posting profile settings](./images/finops-configure-auto-customer-settlement-2.png)

3. Confirm security access

   Ask a system administrator to assign the Academic management admin role to users who need to run or schedule the task. The role includes the **GT_AutoSettleFeeHeadMaintain** privilege.

4. Schedule receipt cleanup before settlement

   If your school runs **Delete open receipt journals** at night, schedule it before Auto customer settlement by FeeHead.

   Transactions marked on an unposted cashier receipt are skipped until the receipt is posted or deleted.

For a first run, test the task with a small customer filter in UAT before running it for all customers.
