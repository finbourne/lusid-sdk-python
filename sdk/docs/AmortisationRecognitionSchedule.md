# AmortisationRecognitionSchedule

The points at which a portfolio recognises the amortisation its holdings accrue. Between two of them a holding  keeps the amortised cost of the last one, and what it has accrued since is reported as unrecognised. A disposal  recognises what the units disposed of had accrued. A schedule applies from the effective date it is set at, and  a later change leaves the recognition dates before it as they were.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frequency** | **str** | Available values: Continuous, Daily, Weekly, Fortnightly, Monthly, Quarterly, SemiAnnual, Annual, DisposalOnly. | [optional] 
**reference_day** | **str** | Available values: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday. | [optional] 
**year_end_month** | **int** |  | [optional] 
## Example

```python
from lusid.models.amortisation_recognition_schedule import AmortisationRecognitionSchedule
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

frequency: Optional[StrictStr] = "example_frequency"
reference_day: Optional[StrictStr] = "example_reference_day"
year_end_month: Optional[StrictInt] = # Replace with your value
year_end_month: Optional[StrictInt] = None
amortisation_recognition_schedule_instance = AmortisationRecognitionSchedule(frequency=frequency, reference_day=reference_day, year_end_month=year_end_month)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

