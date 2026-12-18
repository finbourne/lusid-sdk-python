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
**custodian_account_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**applied_amount** | **float** | The amount of the instruction that LUSID applied to the claim, in the claim currency, with the sign of the claim amount. A receipt applies in full: what the claim cannot take of it is held, and is also in the held amount. A write-off applies no more than the claim owed, and a confirmation of held cash no more than the claim held. An instruction that names more than one claim shows on each claim the amount that LUSID applied to that claim. Zero when the instruction is not Applied. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. | [optional] 
**held_amount** | **float** | The part of the applied amount that the claim holds beyond its amount, in the claim currency: the part of a receipt for more than the claim owed. The applied amount less the held amount is what a receipt settled of the claim. A confirmation of held cash takes cash that is already in the held amount of a receipt, and does not lower it. Zero when the claim holds none of it. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. | [optional] 
**parts** | [**List[WithholdingTaxClaimInstructionPart]**](WithholdingTaxClaimInstructionPart.md) | The applied and the held amount of the instruction on each part of the claim. A part on which the instruction has neither amount has no entry. Empty when the applied amount and the held amount are zero or null. | 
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
custodian_account_id: Optional[ResourceId] = # Replace with your value
applied_amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
held_amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
parts: List[WithholdingTaxClaimInstructionPart] = # Replace with your value
withholding_tax_claim_instruction_instance = WithholdingTaxClaimInstruction(instruction_id=instruction_id, kind=kind, amount=amount, var_date=var_date, status=status, problem_code=problem_code, reason_code=reason_code, paid_currency=paid_currency, paid_amount=paid_amount, custodian_account_id=custodian_account_id, applied_amount=applied_amount, held_amount=held_amount, parts=parts)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

