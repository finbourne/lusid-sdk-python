# ProcessingGroupMemberOverride

A member override of a Processing Group: for one fund and NAV type, an extra NAV point (Add) or a NAV point the  member is left out of (Remove), at a local date and optional time in the group's time zone.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund_scope** | **str** | The scope of the fund. | 
**fund_code** | **str** | The code of the fund. | 
**nav_type_code** | **str** | The code of the fund&#39;s NAV type, e.g. Official. Together with the fund it is the member. | 
**local_date** | **str** | The local date (yyyy-MM-dd) in the group&#39;s time zone. | 
**local_time** | **str** | The local time (HH:mm) in the group&#39;s time zone. Required for an Add on a group with times of day. Without it a  Remove leaves the member out at every NAV point on the local date; a group without times of day takes no time. | [optional] 
**action** | **str** | Add (the member gets an extra NAV point, at which only the members added there are due) or Remove (the member  is left out; the point must be scheduled). Available values: Add, Remove. | 
**nav_production_stage** | **str** | The NAV production stage an Add&#39;s NAV point produces: Estimate, Candidate or Final. Defaults to Estimate. Only an  Add takes one. Available values: Estimate, Candidate, Final. | [optional] 
## Example

```python
from lusid.models.processing_group_member_override import ProcessingGroupMemberOverride
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund_scope: StrictStr = "example_fund_scope"
fund_code: StrictStr = "example_fund_code"
nav_type_code: StrictStr = "example_nav_type_code"
local_date: StrictStr = "example_local_date"
local_time: Optional[StrictStr] = "example_local_time"
action: StrictStr = "example_action"
nav_production_stage: Optional[StrictStr] = "example_nav_production_stage"
processing_group_member_override_instance = ProcessingGroupMemberOverride(fund_scope=fund_scope, fund_code=fund_code, nav_type_code=nav_type_code, local_date=local_date, local_time=local_time, action=action, nav_production_stage=nav_production_stage)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

