# ProcessingGroupNavPoints

The NAV points of a Processing Group in a window, each with the members due at it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processing_group_id** | **str** | The internal identifier of the Processing Group, which does not change while the group exists and is not reused by a group deleted and created again with the same scope and code. Runs and history are keyed on it. | [optional] 
**values** | [**List[ProcessingGroupNavPoint]**](ProcessingGroupNavPoint.md) | The NAV points in the window, in order, each with the members due at it. | [optional] 
**runs_from** | **datetime** | The instant the Processing Group runs from: when it was created, or when its schedule, time zone, date exceptions, extra NAV points, member overrides, fund list, list exception filter, workflow or run-as user last changed. A scheduled run starts no NAV point before it. The read still returns earlier NAV points, which can be started by hand. | [optional] 
## Example

```python
from lusid.models.processing_group_nav_points import ProcessingGroupNavPoints
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

processing_group_id: Optional[StrictStr] = "example_processing_group_id"
values: Optional[List[ProcessingGroupNavPoint]] = # Replace with your value
runs_from: Optional[datetime] = # Replace with your value
processing_group_nav_points_instance = ProcessingGroupNavPoints(processing_group_id=processing_group_id, values=values, runs_from=runs_from)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

