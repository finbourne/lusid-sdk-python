# ComplianceRunV3BreakdownGroup

One group of a V3 compliance rule breakdown, its figures, its limits and its items.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_key** | **str** |  | [optional] 
**group** | **Dict[str, Optional[str]]** |  | [optional] 
**outcome** | **str** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**description** | **str** |  | [optional] 
**value** | **float** |  | [optional] 
**numerator** | **float** |  | [optional] 
**denominator** | **float** |  | [optional] 
**limits** | [**List[ComplianceRunV3BreakdownLimit]**](ComplianceRunV3BreakdownLimit.md) |  | [optional] 
**missing_data** | **List[str]** |  | [optional] 
**items** | [**List[ComplianceRunV3BreakdownItem]**](ComplianceRunV3BreakdownItem.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_breakdown_group import ComplianceRunV3BreakdownGroup
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

group_key: Optional[StrictStr] = "example_group_key"
group: Optional[Dict[str, Optional[StrictStr]]] = None
outcome: Optional[StrictStr] = "example_outcome"
description: Optional[StrictStr] = "example_description"
value: Optional[Union[StrictFloat, StrictInt]] = None
numerator: Optional[Union[StrictFloat, StrictInt]] = None
denominator: Optional[Union[StrictFloat, StrictInt]] = None
limits: Optional[List[ComplianceRunV3BreakdownLimit]] = None
missing_data: Optional[List[StrictStr]] = # Replace with your value
items: Optional[List[ComplianceRunV3BreakdownItem]] = None
compliance_run_v3_breakdown_group_instance = ComplianceRunV3BreakdownGroup(group_key=group_key, group=group, outcome=outcome, description=description, value=value, numerator=numerator, denominator=denominator, limits=limits, missing_data=missing_data, items=items)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

