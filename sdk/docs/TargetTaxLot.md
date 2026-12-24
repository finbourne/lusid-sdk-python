# TargetTaxLot

Used to specify holdings target amounts at the tax-lot level
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**units** | **float** | The number of units of the instrument in this tax-lot. | 
**cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**portfolio_cost** | **float** | The total cost of the tax-lot in the transaction portfolio&#39;s base currency. | [optional] 
**price** | **float** | The purchase price of each unit of the instrument held in this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] 
**purchase_date** | **datetime** | The purchase date of this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] 
**settlement_date** | **datetime** | The settlement date of the tax-lot&#39;s opening transaction. | [optional] 
**notional_cost** | **float** | The notional cost of the tax-lot&#39;s opening transaction. | [optional] 
**variation_margin** | **float** | The variation margin of the tax-lot&#39;s opening transaction. | [optional] 
**variation_margin_portfolio_ccy** | **float** | The variation margin in portfolio currency of the tax-lot&#39;s opening transaction. | [optional] 
**amortised_cost** | **float** | The amortised cost of the tax-lot in the settlement currency, for example a supplied amortised cost at migration. If supplied, this value seeds the tax-lot&#39;s amortised cost at the adjustment date and amortisation continues forward from it; if not supplied, the amortised cost defaults to the cost of the tax-lot. | [optional] 
**current_face** | **float** | The current face of the tax-lot, i.e. its outstanding notional after any reduction by the instrument&#39;s pool factor. If supplied, this value seeds the tax-lot&#39;s current face, so that later paydowns on an asset-backed instrument reduce the cost against it; if not supplied, a tax-lot that already has a current face keeps its pool factor as its units change. | [optional] 
**chargeable_gains_take_on** | [**ChargeableGainsTakeOn**](ChargeableGainsTakeOn.md) |  | [optional] 
**variation_margin_accrued** | **float** | The accrued interest already settled through variation margin on the tax-lot, in the settlement currency. | [optional] 
**variation_margin_accrued_portfolio_ccy** | **float** | The accrued interest already settled through variation margin on the tax-lot, in the portfolio currency. | [optional] 
**balance** | **float** | The balance of the tax-lot in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the balance of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] 
**accrued_interest** | **float** | The accrued interest of the tax-lot at the start of the effective date, in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the accrued interest of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] 
**supplied_effective_yield** | **float** | The effective yield of the tax-lot, as an annual rate compounded on the bond&#39;s coupon frequency, for example 0.05 for 5%. If supplied, the tax-lot&#39;s cost is amortised at this yield from the adjustment date forward, in place of the yield LUSID solves, and any balance the yield leaves is recognised on the date the amortisation runs to; if not supplied, a tax-lot that already has a supplied effective yield keeps it. A yield supplied before a call or put date the tax-lot is amortised to ends with that date, after which the cost is amortised at the yield LUSID solves unless a yield is supplied on or after that date; a yield supplied on or after that date, whether or not its value has changed, is used from the day after it is supplied towards the next call, put or maturity. A valuation on the date of an adjustment that carries a yield reports no amortisation diagnostics for the tax-lot, because the tax-lot is stated on that date; this shows on a call or put date where the yield is restated, on the date a corrected yield arrives and on a take-on date. | [optional] 
**wash_sale_take_on** | [**WashSaleTakeOn**](WashSaleTakeOn.md) |  | [optional] 
## Example

```python
from lusid.models.target_tax_lot import TargetTaxLot
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

units: Union[StrictFloat, StrictInt] = # Replace with your value
cost: Optional[CurrencyAndAmount] = None
portfolio_cost: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
price: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
purchase_date: Optional[datetime] = # Replace with your value
settlement_date: Optional[datetime] = # Replace with your value
notional_cost: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
variation_margin: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
variation_margin_portfolio_ccy: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
amortised_cost: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
current_face: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
chargeable_gains_take_on: Optional[ChargeableGainsTakeOn] = # Replace with your value
variation_margin_accrued: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
variation_margin_accrued_portfolio_ccy: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
balance: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
accrued_interest: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
supplied_effective_yield: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
wash_sale_take_on: Optional[WashSaleTakeOn] = # Replace with your value
target_tax_lot_instance = TargetTaxLot(units=units, cost=cost, portfolio_cost=portfolio_cost, price=price, purchase_date=purchase_date, settlement_date=settlement_date, notional_cost=notional_cost, variation_margin=variation_margin, variation_margin_portfolio_ccy=variation_margin_portfolio_ccy, amortised_cost=amortised_cost, current_face=current_face, chargeable_gains_take_on=chargeable_gains_take_on, variation_margin_accrued=variation_margin_accrued, variation_margin_accrued_portfolio_ccy=variation_margin_accrued_portfolio_ccy, balance=balance, accrued_interest=accrued_interest, supplied_effective_yield=supplied_effective_yield, wash_sale_take_on=wash_sale_take_on)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

