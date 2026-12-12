# WithholdingTaxClaimInstruction

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instruction_id** | **str** | The id of the settlement instruction. | 
**kind** | **str** | What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | 
**amount** | **float** | The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it. | [optional] 
**var_date** | **datetime** | The actual settlement datetime of the instruction. | 
**status** | **str** | What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive. | 
**problem_code** | **str** | Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive. | [optional] 
**reason_code** | **str** | The reason code of a write-off or of a confirmation of held cash. Null for a receipt. | [optional] 
**paid_currency** | **str** | The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise. | [optional] 
**paid_amount** | **float** | The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise. | [optional] 
## Example

```python
from lusid.models.withholding_tax_claim_instruction import WithholdingTaxClaimInstruction
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instruction_id: StrictStr = "example_instruction_id"
kind: StrictStr = "example_kind"
amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
var_date: datetime = # Replace with your value
status: StrictStr = "example_status"
problem_code: Optional[StrictStr] = "example_problem_code"
reason_code: Optional[StrictStr] = "example_reason_code"
paid_currency: Optional[StrictStr] = "example_paid_currency"
paid_amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
withholding_tax_claim_instruction_instance = WithholdingTaxClaimInstruction(instruction_id=instruction_id, kind=kind, amount=amount, var_date=var_date, status=status, problem_code=problem_code, reason_code=reason_code, paid_currency=paid_currency, paid_amount=paid_amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

