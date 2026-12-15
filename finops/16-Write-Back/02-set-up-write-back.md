---
draft: true
id: set-up-write-back
summary:
  - "Configure the advance tax posting profile, write-back template and number sequence for each legal entity."
  - "Enable automatic settlement of prepayments and configure the FeeHead dimension."
  - "Set the write-back item sales tax group on matching fee types."
keywords: [set up write-back, write-back invoice template, advance tax posting profile, FeeHead, item sales tax group, write-back setup]
video:
  youtube:
  bunny:
---

# Set up write-back

Complete the write-back setup in each school legal entity before creating proposals. Missing setup is the most common reason a write-back line fails to post.

1. Set the advance tax posting profile

   Open **Accounts receivable ▸ Setup ▸ Accounts receivable parameters** and select the **Ledger and sales tax** tab.

   Enter the advance tax posting profile in **Advance tax posting profile**. This identifies advance tax transactions, for example, FAI in WSO.

   If you select **Item sales tax group mandatory on free text invoices**, every write-back invoice line requires an item sales tax group.

   ![Set up tax options for posting, completed form example](./images/set-up-write-back-1.png)

2. Create and select the write-back invoice template

   Open **Accounts receivable ▸ Invoices ▸ Recurring invoices ▸ Free text invoice templates**, or open it from **Fee schedule parameters**.

   Create a template for write-back, for example, WBINV named **Write-back invoice**, and configure it as follows:

   - **Invoice line - Description**: enter a description such as Write-back. The system adds the posted transaction description after this text.
   - **Invoice line - Main account**: enter the other income account.
   - **Invoice line - Sales tax group**: enter the required sales tax group, for example, OUT-DXB.
   - **Invoice line - Item sales tax group**: enter a fallback such as ZERO.
   - **Header - Posting profile**: enter the recommended STR profile. Do not use the advance tax posting profile.
   - **Header - Item sales tax group**: select **STANDARD** to apply the standard VAT rate.

   Open **Academic management ▸ Setup ▸ Fee schedule parameters** and select the template in **Write-back invoice template**. Posting stops if the template is blank or the template line has no main account.

   ![Write-back invoice template, General and Invoice lines tabs open](./images/set-up-write-back-2.png)

3. Configure the fee schedule parameters

   In **Fee schedule parameters**, under the **General** tab, complete the subtabs and select:

   - **Advance tax template**: the template used for advance tax reversals.
   - **Automatic settlement of prepayments**: **Yes**. The write-back invoices must settle automatically.
   - **FeeHead dimension name**: the financial dimension that contains the FeeHead value.

   Under the **Number sequences** tab, assign a number sequence for **Write-back ID**, for example WSO-WB-#########.

4. Set the write-back item sales tax group

   Open **Academic management ▸ Setup ▸ Fee type**.

   For each fee type whose FeeHead can be written back, set **Write-back item sales tax group** to the required item sales tax group, for example ZERO or STANDARD.

   For each credit, the system reads the FeeHead from the posted transaction and finds the first matching fee type with a write-back item sales tax group. If no match exists, it uses the item sales tax group on the write-back template line.

5. Assign security access

   Open **System administration ▸ Security** and assign the required role:

   - **GT Write-back maintain**: full access to the three write-back menu items.
   - **GT Write-back view**: read-only access to the review form.

   Correct the missing setup before creating proposals again. The proposal and posting tasks will not continue with an incomplete write-back configuration.
