# ComplianceRunV3BreakdownAdvancedFilterGroup

One group of a V3 compliance rule's advanced filter, its figure, and whether its items were kept.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group** | **Dict[str, Optional[str]]** |  | [optional] 
**value** | **float** |  | [optional] 
**limits** | [**List[ComplianceRunV3BreakdownLimit]**](ComplianceRunV3BreakdownLimit.md) |  | [optional] 
**kept** | **bool** |  | [optional] 
**description** | **str** |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_breakdown_advanced_filter_group import ComplianceRunV3BreakdownAdvancedFilterGroup
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

group: Optional[Dict[str, Optional[StrictStr]]] = None
value: Optional[Union[StrictFloat, StrictInt]] = None
limits: Optional[List[ComplianceRunV3BreakdownLimit]] = None
kept: Optional[StrictBool] = None
kept:Optional[StrictBool] = None
description: Optional[StrictStr] = "example_description"
compliance_run_v3_breakdown_advanced_filter_group_instance = ComplianceRunV3BreakdownAdvancedFilterGroup(group=group, value=value, limits=limits, kept=kept, description=description)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

