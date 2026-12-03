# ProcessingGroupExtraNavPoint

A one-off NAV point of a Processing Group, in addition to its schedule lines.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**local_date_time** | **str** | The local date-time of the NAV point, as yyyy-MM-ddTHH:mm in the group&#39;s time zone on a group with  TimesOfDay, or the date (yyyy-MM-dd, run at UTC midnight) on a group without. | 
**nav_production_stage** | **str** | The NAV production stage the point produces: Estimate, Candidate or Final. Defaults to Estimate. Available values: Estimate, Candidate, Final. | [optional] 
## Example

```python
from lusid.models.processing_group_extra_nav_point import ProcessingGroupExtraNavPoint
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

local_date_time: StrictStr = "example_local_date_time"
nav_production_stage: Optional[StrictStr] = "example_nav_production_stage"
processing_group_extra_nav_point_instance = ProcessingGroupExtraNavPoint(local_date_time=local_date_time, nav_production_stage=nav_production_stage)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

