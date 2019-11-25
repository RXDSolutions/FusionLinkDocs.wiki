# Description

Returns the value of an instrument property.  

This is an real-time function so will update automatically.

# Syntax

GETINSTRUMENTPROPERTY(portfolio_id, property)

The GETINSTRUMENTPROPERTY function has the following arguments

* **instrument_id** Required. The Id (SICOVAM) of the instrument.
* **property** Required. The name of the property. (Case insensitive). The following are available:
  - Code
  - Reference
  - Name
  - Comment
  - Allotment

Plus instrument type specific fields listed below

# Example

| Formula  | Result |
| ------------- | ------------- |
| =GETINSTRUMENTPROPERTY (67123423, "Reference")  | UST1234456 |
| =GETINSTRUMENTPROPERTY (67123123, "Name")  | Bond #1 |
| =GETINSTRUMENTPROPERTY (67123123, "Expiry")  | 31/12/2019 |

# Instrument Type Specific Fields

* [[Equities]]
* Caps and Floors
* [[Commissions]]
* Options
* Forex Spot / Forwards / NDFs
* [[Futures]]
* CFDs
* Issuers / Reference Entities
* Indexes
* Bond Baskets
* Listed Options
* [[Bonds]]
* Loans and Repos
* Commodities
* Interest Rates
* Swaps
* Debt Instruments
* Commodity Baskets
* Swapped Options
* Funds


