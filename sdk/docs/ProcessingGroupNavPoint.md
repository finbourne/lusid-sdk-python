# ProcessingGroupNavPoint

One NAV point of a Processing Group with the members due at it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nav_point** | **datetime** | The instant of the NAV point (UTC). | [optional] 
**local_date_time** | **str** | The local date-time of the NAV point in the Processing Group&#39;s time zone (yyyy-MM-ddTHH:mm), or the UTC date-time for a group without times of day. | [optional] 
**nav_production_stage** | **str** | The NAV production stage the NAV point produces: Estimate, Candidate or Final. | [optional] 
**valuation_date** | **str** | The valuation date of the NAV point: its local date in the Processing Group&#39;s time zone (yyyy-MM-dd). | [optional] 
**previous_business_date** | **str** | The business day before the valuation date (yyyy-MM-dd), by the holiday calendars of the schedule lines that give the NAV point (every line&#39;s for an extra NAV point or a member Add). Weekends are not business days. | [optional] 
**members** | [**List[ProcessingGroupNavPointMember]**](ProcessingGroupNavPointMember.md) | The members due at the NAV point: the fund list resolved at the point, less the list exception filter, less funds whose inception date is after the point, less member Removes, plus member Adds. Only funds the caller can read are returned. Can be empty. | [optional] 
## Example

```python
from lusid.models.processing_group_nav_point import ProcessingGroupNavPoint
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

nav_point: Optional[datetime] = # Replace with your value
local_date_time: Optional[StrictStr] = "example_local_date_time"
nav_production_stage: Optional[StrictStr] = "example_nav_production_stage"
valuation_date: Optional[StrictStr] = "example_valuation_date"
previous_business_date: Optional[StrictStr] = "example_previous_business_date"
members: Optional[List[ProcessingGroupNavPointMember]] = # Replace with your value
processing_group_nav_point_instance = ProcessingGroupNavPoint(nav_point=nav_point, local_date_time=local_date_time, nav_production_stage=nav_production_stage, valuation_date=valuation_date, previous_business_date=previous_business_date, members=members)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

