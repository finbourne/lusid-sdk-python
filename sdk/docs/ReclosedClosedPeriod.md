# ReclosedClosedPeriod

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**closed_period_id** | **str** | The unique Id of the Closed Period. The ClosedPeriodId, together with the Timeline Scope and Code, uniquely identifies a Closed Period | [optional] 
**cause** | **str** | Why the Closed Period is versioned. The available values are: Reclosed, CloseAsAtsRaised, PredecessorReclosed. | [optional] 
**before** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] 
**after** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] 
## Example

```python
from lusid.models.reclosed_closed_period import ReclosedClosedPeriod
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

closed_period_id: Optional[StrictStr] = "example_closed_period_id"
cause: Optional[StrictStr] = "example_cause"
before: Optional[ClosedPeriodCutOffs] = None
after: Optional[ClosedPeriodCutOffs] = None
reclosed_closed_period_instance = ReclosedClosedPeriod(closed_period_id=closed_period_id, cause=cause, before=before, after=after)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

