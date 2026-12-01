# AllocationEventDefaulterRequest

One line that defaulted on the call a Default names, as a request names it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commitment_line_id** | **str** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | 
**amount** | **float** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] 
## Example

```python
from lusid.models.allocation_event_defaulter_request import AllocationEventDefaulterRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

commitment_line_id: StrictStr = "example_commitment_line_id"
amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
allocation_event_defaulter_request_instance = AllocationEventDefaulterRequest(commitment_line_id=commitment_line_id, amount=amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

