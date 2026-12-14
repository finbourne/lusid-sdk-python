# BuiltCurvePoint

The values of a built curve at one date.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **datetime** | The date of the point. | [optional] 
**tenor** | **str** | The tenor from the curve&#39;s base date, when the point was asked for as a tenor. | [optional] 
**is_node** | **bool** | True for one of the curve&#39;s own nodes: the date of one of the inputs it was built from.  False for a point that was asked for. | [optional] 
**values** | **Dict[str, float]** | The values at the point, by name. Which names are present depends on the curve family.  Absent when the point could not be read. | [optional] 
**failure** | **str** | Why the point could not be read, for example a point beyond the last node of a curve whose extrapolation  is None. The other points are unaffected. | [optional] 
## Example

```python
from lusid.models.built_curve_point import BuiltCurvePoint
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

var_date: Optional[datetime] = # Replace with your value
tenor: Optional[StrictStr] = "example_tenor"
is_node: Optional[StrictBool] = # Replace with your value
is_node:Optional[StrictBool] = None
values: Optional[Dict[str, Union[StrictFloat, StrictInt]]] = # Replace with your value
failure: Optional[StrictStr] = "example_failure"
built_curve_point_instance = BuiltCurvePoint(var_date=var_date, tenor=tenor, is_node=is_node, values=values, failure=failure)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

