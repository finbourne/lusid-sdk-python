# ProcessingGroup

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**id** | [**ResourceId**](ResourceId.md) |  | 
**display_name** | **str** | The name of the Processing Group. | [optional] 
**description** | **str** | A description for the Processing Group. | [optional] 
**schedule** | [**ProcessingGroupSchedule**](ProcessingGroupSchedule.md) |  | [optional] 
**schedule_lines** | [**List[ProcessingGroupSchedule]**](ProcessingGroupSchedule.md) | The schedule lines of the Processing Group, each with its own effectiveFrom / effectiveAt, dates rule, times of day and NAV production stage. Their NAV points are unioned, and the same instant from two lines counts once, at the more advanced NAV production stage. Give either this or schedule, not both. | [optional] 
**time_zone** | **str** | The IANA time zone (tzdb id, e.g. Europe/London) the times of day of every schedule line are local to. Required when the schedule lines have times of day; without them each date runs at UTC midnight. Defaults to the time zone of schedule when that is given. | [optional] 
**date_exceptions** | **List[str]** | Local dates (yyyy-MM-dd) in the time zone on which the Processing Group does not run, and, on a group with times of day, local date-times (yyyy-MM-ddTHH:mm) of single NAV points it skips. A date-time must match a scheduled NAV point. Defaults to the date exceptions of schedule when that is given. | [optional] 
**extra_nav_points** | [**List[ProcessingGroupExtraNavPoint]**](ProcessingGroupExtraNavPoint.md) | One-off NAV points the Processing Group runs at in addition to its schedule lines, e.g. 24 December also at 16:00. Each must not already be scheduled. | [optional] 
**member_overrides** | [**List[ProcessingGroupMemberOverride]**](ProcessingGroupMemberOverride.md) | Member-level changes to the NAV points, each for one fund and NAV type at a local date and optional time in the time zone. An Add gives the member an extra NAV point, at which only the members added there are due, and still adds it where a date exception removes the point for everyone. A Remove leaves the member out at that point, or at every point on the local date when no time is given. The fund and NAV type must be a member of the group on the date, a Remove must remove a scheduled NAV point, and one member and point can have only one override. | [optional] 
**reference_list_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**workflow_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**resolved_reference_list** | [**ReferenceList**](ReferenceList.md) |  | [optional] 
**run_as_user_id** | **str** | The id of the user every run the Processing Group starts executes as, typically a service user. Required while a workflow is linked, and cannot be removed while one is. | [optional] 
**list_exception_filter** | **str** | A filter selecting reference list items to exclude whenever this Processing Group resolves its reference list. Optional. | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.processing_group import ProcessingGroup
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

href: Optional[StrictStr] = "example_href"
id: ResourceId
display_name: Optional[StrictStr] = "example_display_name"
description: Optional[StrictStr] = "example_description"
schedule: Optional[ProcessingGroupSchedule] = None
schedule_lines: Optional[List[ProcessingGroupSchedule]] = # Replace with your value
time_zone: Optional[StrictStr] = "example_time_zone"
date_exceptions: Optional[List[StrictStr]] = # Replace with your value
extra_nav_points: Optional[List[ProcessingGroupExtraNavPoint]] = # Replace with your value
member_overrides: Optional[List[ProcessingGroupMemberOverride]] = # Replace with your value
reference_list_id: Optional[ResourceId] = # Replace with your value
workflow_id: Optional[ResourceId] = # Replace with your value
resolved_reference_list: Optional[ReferenceList] = # Replace with your value
run_as_user_id: Optional[StrictStr] = "example_run_as_user_id"
list_exception_filter: Optional[StrictStr] = "example_list_exception_filter"
version: Optional[Version] = None
links: Optional[List[Link]] = None
processing_group_instance = ProcessingGroup(href=href, id=id, display_name=display_name, description=description, schedule=schedule, schedule_lines=schedule_lines, time_zone=time_zone, date_exceptions=date_exceptions, extra_nav_points=extra_nav_points, member_overrides=member_overrides, reference_list_id=reference_list_id, workflow_id=workflow_id, resolved_reference_list=resolved_reference_list, run_as_user_id=run_as_user_id, list_exception_filter=list_exception_filter, version=version, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

