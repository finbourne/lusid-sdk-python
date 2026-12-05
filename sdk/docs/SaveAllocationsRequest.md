# SaveAllocationsRequest

The request body for the SaveAllocations endpoint.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placements** | [**List[PlacementAllocationsToSave]**](PlacementAllocationsToSave.md) | The placements to save allocations for, each with the full set of allocations it is to hold. | 
## Example

```python
from lusid.models.save_allocations_request import SaveAllocationsRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

placements: List[PlacementAllocationsToSave] = # Replace with your value
save_allocations_request_instance = SaveAllocationsRequest(placements=placements)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

