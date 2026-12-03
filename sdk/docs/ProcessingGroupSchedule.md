# ProcessingGroupSchedule

A schedule line of a Processing Group: a date range plus tenor / roll / business-day conventions and holiday  calendars that generate the dates, or an explicit override set of dates, run at the line's times of day.  Modelled on the valuation schedule shape, without the bitemporal timeline fields.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **str** | The start of the date range over which the schedule is generated. | [optional] 
**effective_at** | **str** | The end of the date range over which the schedule is generated. Optional: without it the line is open-ended  and runs until it is given an end. | [optional] 
**tenor** | **str** | Tenor, e.g. \&quot;1D\&quot;, \&quot;1M\&quot;, used to generate the date schedule between EffectiveFrom and EffectiveAt. | [optional] 
**roll_convention** | **str** | When Tenor is \&quot;1M\&quot; or longer, the rule used to generate the date schedule, e.g. \&quot;EndOfMonth\&quot; or \&quot;1\&quot;. | [optional] 
**holiday_calendars** | **List[str]** | The holiday calendar(s), by name, in the scope of the Processing Group, used when determining business days  for the schedule. Combined with HolidayCalendarIds. | [optional] 
**schedule_dates** | **List[str]** | If given, the exact set of dates on which to execute. Overrides the generated schedule. On a line with  TimesOfDay a date-only entry runs at each time of day, and an entry with a time runs at that local time. | [optional] 
**business_day_convention** | **str** | When Tenor is not \&quot;1D\&quot;, the convention (e.g. \&quot;MF\&quot;) used to roll dates that land on non-business days. | [optional] 
**time_zone** | **str** | The IANA approved time zone (tzdb id, e.g. \&quot;Europe/London\&quot;) of the schedule, when given as the Processing  Group&#39;s single schedule: it is then the group&#39;s time zone. On a schedule line leave it empty and give the  time zone on the group. Optional. | [optional] 
**business_day_offset** | **int** | If given, the number of good business days (per the holiday calendars) added to each generated  date. Can be negative. For example, the 10th business day of each month is a \&quot;1M\&quot; tenor with an  \&quot;EndOfMonth\&quot; roll convention and a business day offset of 10. Not applied to explicit ScheduleDates, which run as given. | [optional] 
**date_exceptions** | **List[str]** | The date exceptions of the schedule, when given as the Processing Group&#39;s single schedule: they are then the  group&#39;s DateExceptions. On a schedule line leave them empty and give them on the group. | [optional] 
**times_of_day** | **List[str]** | The local times of day, as HH:mm in the TimeZone, at which the line runs on each of its dates, e.g.  [\&quot;13:00\&quot;, \&quot;15:00\&quot;]. Either every schedule line of a group has times of day or none does. | [optional] 
**nav_production_stage** | **str** | The NAV production stage the line&#39;s NAV points produce: Estimate, Candidate or Final. Defaults to Estimate.  Where two lines give the same NAV point, the more advanced stage applies. Available values: Estimate, Candidate, Final. | [optional] 
**holiday_calendar_ids** | [**List[ResourceId]**](ResourceId.md) | The holiday calendar(s), by scope and code, used when determining business days for the schedule. A  calendar from any scope can be given. Combined with HolidayCalendars. | [optional] 
## Example

```python
from lusid.models.processing_group_schedule import ProcessingGroupSchedule
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

effective_from: Optional[StrictStr] = "example_effective_from"
effective_at: Optional[StrictStr] = "example_effective_at"
tenor: Optional[StrictStr] = "example_tenor"
roll_convention: Optional[StrictStr] = "example_roll_convention"
holiday_calendars: Optional[List[StrictStr]] = # Replace with your value
schedule_dates: Optional[List[StrictStr]] = # Replace with your value
business_day_convention: Optional[StrictStr] = "example_business_day_convention"
time_zone: Optional[StrictStr] = "example_time_zone"
business_day_offset: Optional[StrictInt] = # Replace with your value
business_day_offset: Optional[StrictInt] = None
date_exceptions: Optional[List[StrictStr]] = # Replace with your value
times_of_day: Optional[List[StrictStr]] = # Replace with your value
nav_production_stage: Optional[StrictStr] = "example_nav_production_stage"
holiday_calendar_ids: Optional[List[ResourceId]] = # Replace with your value
processing_group_schedule_instance = ProcessingGroupSchedule(effective_from=effective_from, effective_at=effective_at, tenor=tenor, roll_convention=roll_convention, holiday_calendars=holiday_calendars, schedule_dates=schedule_dates, business_day_convention=business_day_convention, time_zone=time_zone, business_day_offset=business_day_offset, date_exceptions=date_exceptions, times_of_day=times_of_day, nav_production_stage=nav_production_stage, holiday_calendar_ids=holiday_calendar_ids)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

