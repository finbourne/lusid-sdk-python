# ComplianceRunV3BreakdownLimit

One threshold on one side of a V3 compliance rule's check, and whether a value is within it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **str** | Available values: HardFailure, SoftFailure, HardWarning, SoftWarning. | [optional] 
**side** | **str** | Available values: Upper, Lower. | [optional] 
**value** | **float** |  | [optional] 
**inclusive** | **bool** |  | [optional] 
**source** | **str** |  | [optional] 
**within_limit** | **bool** |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_breakdown_limit import ComplianceRunV3BreakdownLimit
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

level: Optional[StrictStr] = "example_level"
side: Optional[StrictStr] = "example_side"
value: Optional[Union[StrictFloat, StrictInt]] = None
inclusive: Optional[StrictBool] = None
inclusive:Optional[StrictBool] = None
source: Optional[StrictStr] = "example_source"
within_limit: Optional[StrictBool] = # Replace with your value
within_limit:Optional[StrictBool] = None
compliance_run_v3_breakdown_limit_instance = ComplianceRunV3BreakdownLimit(level=level, side=side, value=value, inclusive=inclusive, source=source, within_limit=within_limit)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

