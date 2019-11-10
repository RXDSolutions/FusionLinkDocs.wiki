# Description

Returns the transactions of a portfolio as a table for the given date range. (Similar to BBG BDH function)

# Syntax

GETPORTFOLIOTRANSACTIONS(position_id, start_date, end_date)

The GETPORTFOLIOTRANSACTIONS function has the following arguments

* **portfolio_id** Required. The Portfolio Id.
* **start_date** Optional. Start date of the price range.
* **end_date** Optional. End date of the price range.
* **extra_fields** Optional. Additional fields to display for each transaction.

# Returns

A table array with the transaction details

# Example

| Formula  | Result |
| ------------- | ------------- |
| =GETTRANSACTIONS(12345)  | An array of transactions |
| =GETTRANSACTIONS(12345, "01-JAN-2019", "31-MAY-2019")  | An array of transactions with the given start and end dates |
