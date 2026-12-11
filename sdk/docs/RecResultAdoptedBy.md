# RecResultAdoptedBy

The later instance that has taken over the review of an open exception, and its latest run that holds it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_id** | [**RecInstanceId**](RecInstanceId.md) |  | 
**as_at_instantiated** | **datetime** | The asAtInstantiated of the instance that adopted the result. | 
**run_number** | **int** | The latest run of the adopting instance that holds the result. | 
**run_as_at** | **datetime** | The asAt of that run. | 
**carried_forward_duration** | **str** | runAsAt minus this result&#39;s own runAsAt, as an ISO 8601 duration. Added to streak.openStreak.age, it gives how long the exception has been outstanding. | 
## Example

```python
from lusid.models.rec_result_adopted_by import RecResultAdoptedBy
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instance_id: RecInstanceId = # Replace with your value
as_at_instantiated: datetime = # Replace with your value
run_number: StrictInt = # Replace with your value
run_number: StrictInt = 42
run_as_at: datetime = # Replace with your value
carried_forward_duration: StrictStr = "example_carried_forward_duration"
rec_result_adopted_by_instance = RecResultAdoptedBy(instance_id=instance_id, as_at_instantiated=as_at_instantiated, run_number=run_number, run_as_at=run_as_at, carried_forward_duration=carried_forward_duration)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

