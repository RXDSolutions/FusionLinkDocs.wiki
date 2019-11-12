# Description

Returns a table array of position ids (MVTIDENT) under the given portfolio (includes positions in all sub portfolios). By default only includes open positions.

# Syntax

ADDBUSINESSDAYS(date, number_of_days, calendar, calendar_type)

The ADDBUSINESSDAYSfunction has the following arguments

* **date** Required. The Id of the portfolio.
* **number_of_days** Required. The number of business days to add to the date. Can be positive or negative.
* **calendar** Required. The name of the calendar to use. For currencies this will be the ISO code. For places and markets this is the short code in FusionInvest.
* **calendar_type** Optional. The type of the calendar. Can be "Currency", "Place" or "Market"

# Example

| Formula  | Result |
| ------------- | ------------- |
| =ADDBUSINESSDAYS("23-FEB-2019", 30, "GBP")  | The calculated date |
| =ADDBUSINESSDAYS("23-FEB-2019", 30, "GBP", "Currency")  | The calculated date |
