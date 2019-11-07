# Description

Returns the transactions of a position as a table for the given date range. (Similar to BBG BDH function)

# Syntax

GETTRANSACTIONS(position_id, start_date, end_date)

The GETTRANSACTIONS function has the following arguments

* **position_id** Required. The Position Id reference of the instrument.
* **start_date** Optional. Start date of the price range.
* **end_date** Optional. End date of the price range.

# Returns

A table array with the transaction details

# Example

| Formula  | Result |
| ------------- | ------------- |
| =GETTRANSACTIONS(12345)  | An array of transactions |
| =GETTRANSACTIONS(12345, "01-JAN-2019", "31-MAY-2019")  | An array of transactions with the given start and end dates |
