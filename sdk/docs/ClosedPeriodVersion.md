# ClosedPeriodVersion

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version_as_at** | **datetime** | The asAt at which this version was published. Querying with this asAt reads the Timeline as this version left it. | [optional] 
**causes** | **List[str]** | Why this version was written. The available values are: Created, Reclosed, CloseAsAtsRaised, PredecessorReclosed, RecloseReverted, PredecessorReverted, PostCloseActivitiesChanged, Renamed, Confirmed, Unconfirmed, StatusChanged, PropertiesChanged, CloseAsAtsChanged, DeemedDisposalsChanged. All but Renamed, Confirmed, Unconfirmed, StatusChanged and PropertiesChanged change what the Closed Period contains. CloseAsAtsChanged is a change of cut-offs whose cause is not known. | [optional] 
**cut_offs** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] 
**status** | **str** | The status of the Closed Period. | [optional] 
**branch_status** | **str** | The branch status of the closed period, e.g. Confirmed/Unconfirmed. | [optional] 
**display_name** | **str** | The name of the Closed Period. | [optional] 
**root_closed_period_id** | **str** | For a version written by a re-close, the Id of the Closed Period that was re-closed. | [optional] 
**reason** | **str** | For a version written by a re-close, the reason given for it. | [optional] 
**user_id** | **str** | The Id of the user who made the change. | [optional] 
**request_id** | **str** | The Id of the request that made the change. | [optional] 
## Example

```python
from lusid.models.closed_period_version import ClosedPeriodVersion
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

version_as_at: Optional[datetime] = # Replace with your value
causes: Optional[List[StrictStr]] = # Replace with your value
cut_offs: Optional[ClosedPeriodCutOffs] = # Replace with your value
status: Optional[StrictStr] = "example_status"
branch_status: Optional[StrictStr] = "example_branch_status"
display_name: Optional[StrictStr] = "example_display_name"
root_closed_period_id: Optional[StrictStr] = "example_root_closed_period_id"
reason: Optional[StrictStr] = "example_reason"
user_id: Optional[StrictStr] = "example_user_id"
request_id: Optional[StrictStr] = "example_request_id"
closed_period_version_instance = ClosedPeriodVersion(version_as_at=version_as_at, causes=causes, cut_offs=cut_offs, status=status, branch_status=branch_status, display_name=display_name, root_closed_period_id=root_closed_period_id, reason=reason, user_id=user_id, request_id=request_id)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

