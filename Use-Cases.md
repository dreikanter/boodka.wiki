## Collect and manage data

- Manage accounts (list, create, update, delete)
- Manage transactions (list, create, update, delete)
- Manage transaction categories (list, create, update, delete)
- Reconciliations (list, create, update, delete)
- Pull currency rates

Other:

- (Budget)
- (Budget template)
- (Target)

## Report

- Total amount for each account
- Total amount for each 
- Total amount, converted to each account currency (`Account.pluck(:currency).unique`)
- Monthly reports (with pagination):
  - Full list of transactions
  - Total spendings and earnings
  - Spendings distribution by category
