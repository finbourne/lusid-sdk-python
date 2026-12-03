# CloseComplianceBreachesV3Request

Closes several compliance breaches, reporting the ones that could not be closed.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | [**List[ResourceId]**](ResourceId.md) |  | 
**reason** | **str** |  | [optional] 
## Example

```python
from lusid.models.close_compliance_breaches_v3_request import CloseComplianceBreachesV3Request
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

ids: List[ResourceId]
reason: Optional[StrictStr] = "example_reason"
close_compliance_breaches_v3_request_instance = CloseComplianceBreachesV3Request(ids=ids, reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

