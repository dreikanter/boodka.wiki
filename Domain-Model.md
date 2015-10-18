Account

- Currency
- Description

Transaction

- Account ID
- Amount
- Category
- Description
- Timestamp

Transfer

- From (withdraw Transaction ID)
- To (deposit Transaction ID)

PlannedTransaction

- Enabled?
- Account ID
- Amount
- Currency
- Category
- Description
- StartDate (begin for the regular transaction period)
- FinishDate (end for the regular transaction period)
- Schedule ([cron string](http://www.robertplank.com/cron/) for the transaction time definition)

Rate

- Timestamp
- Currency1
- Currency2
- Rate

Category

- Code
- Title
- Description
