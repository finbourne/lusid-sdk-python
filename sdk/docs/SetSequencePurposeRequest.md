# SetSequencePurposeRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**purpose** | **str** | What the values of the sequence are intended to be used for. Replaces any purpose the sequence already has. Leave out or set to null to clear the purpose. Available values: TransactionId, SettlementInstructionId, OrderId, BlockId, PlacementId, ExecutionId, AllocationId, PaymentInstructionId, PaymentRecordId. | [optional] 
## Example

```python
from lusid.models.set_sequence_purpose_request import SetSequencePurposeRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

purpose: Optional[StrictStr] = "example_purpose"
set_sequence_purpose_request_instance = SetSequencePurposeRequest(purpose=purpose)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

