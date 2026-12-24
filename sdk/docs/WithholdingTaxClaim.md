# WithholdingTaxClaim

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claim_id** | **str** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. | 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**lusid_instrument_id** | **str** | The LUSID instrument id of the instrument that paid the dividend. | 
**custodian_account_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**currency** | **str** | The currency of the claim. | 
**claim_amount** | **float** | The amount of tax to reclaim, in the claim currency: the total of the parts. | 
**base_currency** | **str** | The base currency of the portfolio. | 
**base_amount_at_creation** | **float** | The claim amount in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. | [optional] 
**base_outstanding_at_creation** | **float** | The amount still owed in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. | [optional] 
**trade_date** | **datetime** | The trade date of the dividends that created the claim. The earliest one, if they differ. | 
**pay_date** | **datetime** | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. | 
**status** | **str** | The status of the claim, from the totals of its parts. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | 
**received** | **float** | The amount received in cash, in the claim currency: the total of the parts. | 
**written_off** | **float** | The amount written off, in the claim currency: the total of the parts. | 
**outstanding** | **float** | The amount still owed, in the claim currency: the total of the parts. | 
**age_in_days** | **int** | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. | 
**instruction_ids** | **List[str]** | The ids of the settlement instructions that settled or wrote off a part of the claim, once each, in settlement date order. | 
**held** | **float** | The cash that the parts of the claim hold beyond their amounts, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when they hold none. | [optional] 
**windfall** | **float** | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when none is confirmed. | [optional] 
**tax_market** | **str** | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none, or when it read different ones for the dividends of the claim. | [optional] 
**deadline** | **datetime** | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. | [optional] 
**no_deadline_reason** | **str** | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, NoTaxMarket when the claim has no tax market, or TaxMarketsDiffer when its dividends read different tax markets. The parts of a claim owe money together. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket, TaxMarketsDiffer. | [optional] 
**flags** | **List[str]** | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, DeMinimis when the claim still owes money and its baseOutstandingAtCreation is at or below the de minimis cut-off that applies to it, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off or a receipt. A flag is for the whole claim, also when only one part raises it. Empty when the claim has none. Available values: Expired, DeMinimis, NoDeadline, CashHeld, Overreceived, CorrectedUp. | [optional] 
**parts** | [**List[WithholdingTaxClaimPart]**](WithholdingTaxClaimPart.md) | The parts of the claim: one for each dividend of the claim and each sub-holding key that the dividend booked a reclaim leg under. A claim has at least one part. | 
**future_bookings** | [**List[WithholdingTaxClaimFutureBooking]**](WithholdingTaxClaimFutureBooking.md) | The receipts, write-offs and confirmations of held cash that are booked on the claim for a datetime after the effective datetime of the list, in date order. The list shows what is booked: the amounts and the status of the claim do not count them, and a booking is not shared over the parts. A booking that names an event shows on each claim of the event that it can settle, with its whole amount, so one booking can show on more than one claim. Empty when the claim has none. | 
**instructions** | [**List[WithholdingTaxClaimInstruction]**](WithholdingTaxClaimInstruction.md) | The receipts, write-offs and confirmations of held cash that LUSID applied to the claim, and those that name the claim and that LUSID applied to no claim, dated up to the effective datetime of the list, in date order. Each one shows what LUSID did with it. Empty when the claim has none. | 
**corrected_up_by** | **float** | The amount by which a correction raised the claim after a write-off or a receipt that covers all its parts, in the claim currency: the claim amount now, less the claim amount that LUSID recorded on that booking. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. It shows while the claim owes money and owes no more than that rise. For a claim of one part it is the amount of the part. It has no value when no such booking shows a rise. | [optional] 
**overreceived_by** | **float** | The part of the held cash of the claim that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount that LUSID recorded on a receipt that covers all its parts, up to the held cash. For a claim of one part it is the amount of the part. It has no value when no correction caused held cash. | [optional] 
**year_end** | [**WithholdingTaxClaimYearEnd**](WithholdingTaxClaimYearEnd.md) |  | [optional] 
**de_minimis_not_checked_reason** | **str** | Why the list did not check whether a claim that still owes money is de minimis, although the withholding tax configuration of its portfolio names a de minimis cut-off dataset: NoAccess when the caller may not read that dataset or every row of it, TableNotUsable when the dataset cannot be used as a cut-off table, NoBaseAmount when the claim has no baseOutstandingAtCreation, or KeysDiffer when its dividends read different tax markets or instrument types. A claim that was not checked has no DeMinimis flag, and that does not mean it is not de minimis. Null for any other claim. Available values: NoAccess, TableNotUsable, NoBaseAmount, KeysDiffer. | [optional] 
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
custodian_account_id: Optional[ResourceId] = # Replace with your value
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
held: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
windfall: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
tax_market: Optional[StrictStr] = "example_tax_market"
deadline: Optional[datetime] = # Replace with your value
no_deadline_reason: Optional[StrictStr] = "example_no_deadline_reason"
flags: Optional[List[StrictStr]] = # Replace with your value
parts: List[WithholdingTaxClaimPart] = # Replace with your value
future_bookings: List[WithholdingTaxClaimFutureBooking] = # Replace with your value
instructions: List[WithholdingTaxClaimInstruction] = # Replace with your value
corrected_up_by: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
overreceived_by: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
year_end: Optional[WithholdingTaxClaimYearEnd] = # Replace with your value
de_minimis_not_checked_reason: Optional[StrictStr] = "example_de_minimis_not_checked_reason"
withholding_tax_claim_instance = WithholdingTaxClaim(claim_id=claim_id, portfolio_id=portfolio_id, fund_id=fund_id, lusid_instrument_id=lusid_instrument_id, custodian_account_id=custodian_account_id, currency=currency, claim_amount=claim_amount, base_currency=base_currency, base_amount_at_creation=base_amount_at_creation, base_outstanding_at_creation=base_outstanding_at_creation, trade_date=trade_date, pay_date=pay_date, status=status, received=received, written_off=written_off, outstanding=outstanding, age_in_days=age_in_days, instruction_ids=instruction_ids, held=held, windfall=windfall, tax_market=tax_market, deadline=deadline, no_deadline_reason=no_deadline_reason, flags=flags, parts=parts, future_bookings=future_bookings, instructions=instructions, corrected_up_by=corrected_up_by, overreceived_by=overreceived_by, year_end=year_end, de_minimis_not_checked_reason=de_minimis_not_checked_reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

