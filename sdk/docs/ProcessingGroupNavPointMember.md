# ProcessingGroupNavPointMember

A member due at a NAV point: a fund and the code of one of its NAV types.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**nav_type_code** | **str** | The code of the fund&#39;s NAV type the member runs, always a concrete code. | [optional] 
## Example

```python
from lusid.models.processing_group_nav_point_member import ProcessingGroupNavPointMember
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund_id: Optional[ResourceId] = # Replace with your value
nav_type_code: Optional[StrictStr] = "example_nav_type_code"
processing_group_nav_point_member_instance = ProcessingGroupNavPointMember(fund_id=fund_id, nav_type_code=nav_type_code)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

