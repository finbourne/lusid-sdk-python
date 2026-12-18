# WithholdingTaxClaimInstructionPart

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dividend_transaction_id** | **str** | The id of the dividend transaction whose reclaim leg the part is. | 
**sub_holding_keys** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) | The sub-holding key values of the part. | [optional] 
**applied_amount** | **float** | The amount of the instruction that LUSID applied to the part, in the claim currency. | 
**held_amount** | **float** | The part of the applied amount that the part of the claim holds beyond its amount, in the claim currency. | 
## Example

```python
from lusid.models.withholding_tax_claim_instruction_part import WithholdingTaxClaimInstructionPart
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

dividend_transaction_id: StrictStr = "example_dividend_transaction_id"
sub_holding_keys: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
applied_amount: Union[StrictFloat, StrictInt] = # Replace with your value
held_amount: Union[StrictFloat, StrictInt] = # Replace with your value
withholding_tax_claim_instruction_part_instance = WithholdingTaxClaimInstructionPart(dividend_transaction_id=dividend_transaction_id, sub_holding_keys=sub_holding_keys, applied_amount=applied_amount, held_amount=held_amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

