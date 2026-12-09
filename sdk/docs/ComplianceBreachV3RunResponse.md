# ComplianceBreachV3RunResponse

One compliance run that saw a breach: the run, the instant it evaluated at, and the result it had for the breach's  rule, portfolio and group.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**evaluated_at** | **datetime** |  | [optional] 
**result** | **str** | Available values: Success, Warning, Failure. | [optional] 
## Example

```python
from lusid.models.compliance_breach_v3_run_response import ComplianceBreachV3RunResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

run_id: Optional[ResourceId] = # Replace with your value
evaluated_at: Optional[datetime] = # Replace with your value
result: Optional[StrictStr] = "example_result"
compliance_breach_v3_run_response_instance = ComplianceBreachV3RunResponse(run_id=run_id, evaluated_at=evaluated_at, result=result)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

