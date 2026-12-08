# WithholdingTaxClaim

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claim_id** | **str** | The id of the claim: the id of the dividend transaction that created it. A dividend with more than one reclaim leg has one claim for each sub-holding key. | 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**lusid_instrument_id** | **str** | The LUSID instrument id of the instrument that paid the dividend. | 
**sub_holding_keys** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) | The sub-holding keys of the claim. | [optional] 
**currency** | **str** | The currency of the claim. | 
**claim_amount** | **float** | The amount of tax to reclaim, in the claim currency. | 
**base_currency** | **str** | The base currency of the portfolio. | 
**base_amount_at_creation** | **float** | The claim amount in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**base_outstanding_at_creation** | **float** | The amount still owed in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**trade_date** | **datetime** | The trade date of the dividend that created the claim. | 
**pay_date** | **datetime** | The datetime at which the claim falls due: the contractual settlement date of its reclaim leg. | 
**status** | **str** | The status of the claim. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | 
**received** | **float** | The amount received in cash, in the claim currency. | 
**written_off** | **float** | The amount written off, in the claim currency. | 
**outstanding** | **float** | The amount still owed, in the claim currency. | 
**age_in_days** | **int** | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. | 
**instruction_ids** | **List[str]** | The ids of the settlement instructions that settled or wrote off the claim, in settlement date order. | 
**corrected_up_by** | **float** | The amount by which a correction raised the claim after a write-off that states the claim amount at booking, in the claim currency. Null when no such write-off shows a rise that the claim still owes. | [optional] 
**held** | **float** | The cash that the claim holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. | [optional] 
**overreceived_by** | **float** | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. | [optional] 
**windfall** | **float** | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. | [optional] 
**tax_market** | **str** | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none. | [optional] 
**deadline** | **datetime** | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. | [optional] 
**no_deadline_reason** | **str** | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, or NoTaxMarket when the claim has no tax market. The rows of one claim id owe money together, so a row can show a reason when another row of its claim owes. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket. | [optional] 
**flags** | **List[str]** | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off. A flag is for the whole claim, so every part of one dividend&#39;s claim shows the same flags. Empty when the claim has none. Available values: Expired, NoDeadline, CashHeld, Overreceived, CorrectedUp. | [optional] 
## Example

```python
from lusid.models.withholding_tax_claim import WithholdingTaxClaim
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

claim_id: StrictStr = "example_claim_id"
portfolio_id: ResourceId = # Replace with your value
fund_id: Optional[ResourceId] = # Replace with your value
lusid_instrument_id: StrictStr = "example_lusid_instrument_id"
sub_holding_keys: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
currency: StrictStr = "example_currency"
claim_amount: Union[StrictFloat, StrictInt] = # Replace with your value
base_currency: StrictStr = "example_base_currency"
base_amount_at_creation: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
base_outstanding_at_creation: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
trade_date: datetime = # Replace with your value
pay_date: datetime = # Replace with your value
status: StrictStr = "example_status"
received: Union[StrictFloat, StrictInt] = # Replace with your value
written_off: Union[StrictFloat, StrictInt] = # Replace with your value
outstanding: Union[StrictFloat, StrictInt] = # Replace with your value
age_in_days: StrictInt = # Replace with your value
age_in_days: StrictInt = 42
instruction_ids: List[StrictStr] = # Replace with your value
corrected_up_by: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
held: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
overreceived_by: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
windfall: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
tax_market: Optional[StrictStr] = "example_tax_market"
deadline: Optional[datetime] = # Replace with your value
no_deadline_reason: Optional[StrictStr] = "example_no_deadline_reason"
flags: Optional[List[StrictStr]] = # Replace with your value
withholding_tax_claim_instance = WithholdingTaxClaim(claim_id=claim_id, portfolio_id=portfolio_id, fund_id=fund_id, lusid_instrument_id=lusid_instrument_id, sub_holding_keys=sub_holding_keys, currency=currency, claim_amount=claim_amount, base_currency=base_currency, base_amount_at_creation=base_amount_at_creation, base_outstanding_at_creation=base_outstanding_at_creation, trade_date=trade_date, pay_date=pay_date, status=status, received=received, written_off=written_off, outstanding=outstanding, age_in_days=age_in_days, instruction_ids=instruction_ids, corrected_up_by=corrected_up_by, held=held, overreceived_by=overreceived_by, windfall=windfall, tax_market=tax_market, deadline=deadline, no_deadline_reason=no_deadline_reason, flags=flags)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

