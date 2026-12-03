# SetExternalDealingEstimatesCompletenessRequest

A declaration that the external dealing estimates of the fund named in the route are complete, or not, at a dealing point, made without resending any of them.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dealing_point** | **datetime** |  | 
**complete** | **bool** |  | 
**source_system** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 
## Example

```python
from lusid.models.set_external_dealing_estimates_completeness_request import SetExternalDealingEstimatesCompletenessRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

dealing_point: datetime = # Replace with your value
complete: StrictBool
complete:StrictBool = True
source_system: Optional[StrictStr] = "example_source_system"
reason: Optional[StrictStr] = "example_reason"
set_external_dealing_estimates_completeness_request_instance = SetExternalDealingEstimatesCompletenessRequest(dealing_point=dealing_point, complete=complete, source_system=source_system, reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

