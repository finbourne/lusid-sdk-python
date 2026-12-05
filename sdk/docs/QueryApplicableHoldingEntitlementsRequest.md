# QueryApplicableHoldingEntitlementsRequest

The window of ex dates to report on the holding entitlements of a portfolio, and the optional timeline to build them under.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_start** | **datetime** | The start of the window of ex dates. Entitlements with an ex date before it are not reported. | 
**window_end** | **datetime** | The end of the window of ex dates. Entitlements with an ex date after it are not reported. Must not be before the start of the window. | 
**recipe_id** | [**ResourceId**](ResourceId.md) |  | 
**timeline_scope** | **str** | The scope of the timeline to be used when building the holding entitlements. | [optional] 
**timeline_code** | **str** | The code of the timeline to be used when building the holding entitlements. This can optionally include a colon, followed by the Closed Period Id to use at the head of the timeline, for a timeline with unconfirmed periods. | [optional] 
**closed_period_id** | **str** | The id of the closed period, on the given timeline, to be used when building the holding entitlements. | [optional] 
## Example

```python
from lusid.models.query_applicable_holding_entitlements_request import QueryApplicableHoldingEntitlementsRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

window_start: datetime = # Replace with your value
window_end: datetime = # Replace with your value
recipe_id: ResourceId = # Replace with your value
timeline_scope: Optional[StrictStr] = "example_timeline_scope"
timeline_code: Optional[StrictStr] = "example_timeline_code"
closed_period_id: Optional[StrictStr] = "example_closed_period_id"
query_applicable_holding_entitlements_request_instance = QueryApplicableHoldingEntitlementsRequest(window_start=window_start, window_end=window_end, recipe_id=recipe_id, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

