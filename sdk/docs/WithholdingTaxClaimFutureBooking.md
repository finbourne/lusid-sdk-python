# WithholdingTaxClaimFutureBooking

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instruction_id** | **str** | The id of the settlement instruction that is the booking. | 
**kind** | **str** | What the booking is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | 
**amount** | **float** | The booked amount in the claim currency, with the sign of the instruction. Null when a receipt in another currency states no amount in the claim currency. | [optional] 
**var_date** | **datetime** | The actual settlement datetime of the booking. | 
## Example

```python
from lusid.models.withholding_tax_claim_future_booking import WithholdingTaxClaimFutureBooking
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instruction_id: StrictStr = "example_instruction_id"
kind: StrictStr = "example_kind"
amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
var_date: datetime = # Replace with your value
withholding_tax_claim_future_booking_instance = WithholdingTaxClaimFutureBooking(instruction_id=instruction_id, kind=kind, amount=amount, var_date=var_date)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

