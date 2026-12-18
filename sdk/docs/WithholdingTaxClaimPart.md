# WithholdingTaxClaimPart

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dividend_transaction_id** | **str** | The id of the dividend transaction that booked the part. | 
**sub_holding_keys** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) | The sub-holding keys of the part. | [optional] 
**claim_amount** | **float** | The amount of tax to reclaim on the part, in the claim currency. | 
**base_amount_at_creation** | **float** | The amount of the part in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**base_outstanding_at_creation** | **float** | The amount that the part still owes in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**status** | **str** | The status of the part. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | 
**received** | **float** | The amount received in cash on the part, in the claim currency. | 
**written_off** | **float** | The amount written off on the part, in the claim currency. | 
**outstanding** | **float** | The amount that the part still owes, in the claim currency. | 
**instruction_ids** | **List[str]** | The ids of the settlement instructions that settled or wrote off the part, in settlement date order. | 
**corrected_up_by** | **float** | The amount by which a correction raised the part after a write-off or a receipt that states the claim amount at booking, in the claim currency. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. A later booking on the whole claim clears it too. Null when no such booking shows a rise that the part still owes. A booking that covers several parts of the claim shows on the claim, not on a part. | [optional] 
**held** | **float** | The cash that the part holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. | [optional] 
**overreceived_by** | **float** | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the part is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. A booking that covers several parts of the claim shows on the claim, not on a part. | [optional] 
**windfall** | **float** | The held cash of the part that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. | [optional] 
## Example

```python
from lusid.models.withholding_tax_claim_part import WithholdingTaxClaimPart
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

dividend_transaction_id: StrictStr = "example_dividend_transaction_id"
sub_holding_keys: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
claim_amount: Union[StrictFloat, StrictInt] = # Replace with your value
base_amount_at_creation: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
base_outstanding_at_creation: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
status: StrictStr = "example_status"
received: Union[StrictFloat, StrictInt] = # Replace with your value
written_off: Union[StrictFloat, StrictInt] = # Replace with your value
outstanding: Union[StrictFloat, StrictInt] = # Replace with your value
instruction_ids: List[StrictStr] = # Replace with your value
corrected_up_by: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
held: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
overreceived_by: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
windfall: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
withholding_tax_claim_part_instance = WithholdingTaxClaimPart(dividend_transaction_id=dividend_transaction_id, sub_holding_keys=sub_holding_keys, claim_amount=claim_amount, base_amount_at_creation=base_amount_at_creation, base_outstanding_at_creation=base_outstanding_at_creation, status=status, received=received, written_off=written_off, outstanding=outstanding, instruction_ids=instruction_ids, corrected_up_by=corrected_up_by, held=held, overreceived_by=overreceived_by, windfall=windfall)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

