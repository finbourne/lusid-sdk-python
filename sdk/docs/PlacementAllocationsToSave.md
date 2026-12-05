# PlacementAllocationsToSave

The allocations to save for one placement.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placement_id** | [**ResourceId**](ResourceId.md) |  | 
**cancel_and_correct** | **bool** | Whether allocations that already have booked transactions may be changed. When true they are saved like any  other and the transactions booked against the placement&#39;s allocations are cancelled, so a subsequent call to  BookTransactions books corrected ones. When false they are left untouched and reported as skipped.  Defaults to true. | [optional] 
**allocations** | [**List[AllocationRequest]**](AllocationRequest.md) | The allocations to save, as RunAllocationService or RunAllocationServiceWithWeights returned them with any  changes made. Each has to name the placement. One whose identifier carries the \&quot;preview-\&quot; prefix of a dry  run is created under a new identifier; any other has to be an allocation the placement already has, and is  updated. An allocation given without a state has its state set from its quantity. The placement&#39;s  allocations that are not given are left as they are. | 
## Example

```python
from lusid.models.placement_allocations_to_save import PlacementAllocationsToSave
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

placement_id: ResourceId = # Replace with your value
cancel_and_correct: Optional[StrictBool] = # Replace with your value
cancel_and_correct:Optional[StrictBool] = None
allocations: List[AllocationRequest] = # Replace with your value
placement_allocations_to_save_instance = PlacementAllocationsToSave(placement_id=placement_id, cancel_and_correct=cancel_and_correct, allocations=allocations)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

