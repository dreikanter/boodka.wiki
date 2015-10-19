## Collect and manage data

- Accounts (list, create, update, delete)
- Transactions (list, create, update, delete)
- Transaction categories (list, create, update, delete)
- Transfers (list, create, delete)
- Reconciliations (list, create, update, delete)

Other:

- Planned transactions
- Budget
- Budget templates
- (Target)

## Report

- Overview
  - Current amounts for each account
  - Total amounts in each used currency
  - Total amounts, converted to each used currency (`Account.pluck(:currency).unique`)
  - Currency exchange rates
- Monthly report
  - Full list of transactions for the period
  - Total spendings and earnings
  - Spendings distribution by category
