## Collect and manage data

Done:

- Add transaction (either earning or spending)
- Edit transaction
- List accounts
- Add account
- Edit account
- Reconcile account
- Update account reconciliation
- Pull currency rates
- Drop transaction
- Drop account
- Drop reconciliation
- Add category
- List categories
- Edit category
- Drop category

Other:

- (Budget)
- (Budget template)
- (Target)

## Report

- Overview
  - List accounts
  - Amount of money for each account
  - Total amount for each currency
  - Total amount, converted to each currency (`Account.pluck(:currency).unique`)
- Transactions calendar (page per month)
  - List of transactions for each month
  - Total spendings for month
  - Total earnings for month
  - Balance
  - Spendings distribution by category
