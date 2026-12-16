---
draft: true
id: how-write-off-works
summary:
  - "Write off aged student debit balances in a controlled, auditable process."
  - "Create proposals, review the transactions and post one write-off journal."
  - "Only eligible open vouchers are included, and the original voucher is settled automatically."
keywords: [write-off, aged outstanding student balances, write-off proposal, write-off journal, debit balance, credit balance]
video:
  youtube:
  bunny:
---

# How write-off works

The write-off process lets the finance team identify aged outstanding student balances, review the eligible vouchers and post the write-off as a journal. It replaces manual customer transaction searches and journal entries.

1. Know the three stages

   - **Create Write-off proposals**: find eligible students and open vouchers, then create one proposal per student.
   - **Review and process write-off proposals**: reconcile the proposals and transaction lines, remove vouchers or cancel proposals.
   - **Post Write-off proposals**: create and optionally post one write-off journal for the selected proposals.

   Open all three tasks under **Academic management ▸ Write-off**. The menu items appear directly after **Write-back**.

   {/* SCREENSHOT: Write-off menu under Academic management. Crop to the menu items and mark Write-off. */}
   ![The three Write-off menu items under Academic management](./images/finops-how-write-offs-work-1.png)

2. Know when a voucher is eligible

   A voucher is eligible only if it has an open balance, is posted with an eligible posting profile and meets the aging criteria. Debit balance vouchers are included by default.

   Credit balance vouchers are included only when **Include credit balances** is set to **Yes**.

   A voucher is also excluded if it is already included in another open write-off proposal.

3. Know the proposal status

   - **Created**: the proposal or transaction is eligible and waiting to be processed.
   - **Journal created**: the transaction is included in an open, unposted write-off journal.
   - **Posted**: the write-off journal is posted and the original voucher is settled.
   - **Cancelled**: the proposal was cancelled and will not be processed.

4. Know who can use the feature

   Full access requires the **GT_WriteOffMaintain** security duty. This duty lets you create, review, cancel, remove lines and post proposals.

   Read-only access requires the **GT_WriteOffView** security duty. This duty lets you open and review proposals in the review form.

   System administrators see the menu items automatically. Other users need a security role that contains one of these duties.
