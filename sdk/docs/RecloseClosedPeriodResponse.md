# RecloseClosedPeriodResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version_as_at** | **datetime** | The asAt at which every version the re-close wrote was published. Null for a preview, or when nothing changed. | [optional] 
**changes** | [**List[ReclosedClosedPeriod]**](ReclosedClosedPeriod.md) | Every Closed Period the re-close versions, in effective order: the one re-closed, each later one whose cut-offs it raised, and the first one after those, whose cut-offs are unchanged but whose activity moves back into the re-closed periods. | [optional] 
## Example

```python
from lusid.models.reclose_closed_period_response import RecloseClosedPeriodResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

version_as_at: Optional[datetime] = # Replace with your value
changes: Optional[List[ReclosedClosedPeriod]] = # Replace with your value
reclose_closed_period_response_instance = RecloseClosedPeriodResponse(version_as_at=version_as_at, changes=changes)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

