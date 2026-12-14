# BuiltCurveReadOptions

Conventions for the zero rate and forward rate read off a rates curve. They do not change the curve.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compounding** | **str** | The compounding of the zero rate. Optional and, if omitted, Continuous.                Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual]. | [optional] 
**forward_period** | **str** | The period of the forward rate, as a tenor, for example \&quot;6M\&quot;. Optional and, if omitted, 3M. | [optional] 
**day_count** | **str** | The day count convention that turns dates into times for the zero rate and forward rate, for example  Act365F. Optional and, if omitted, the curve&#39;s own. | [optional] 
## Example

```python
from lusid.models.built_curve_read_options import BuiltCurveReadOptions
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

compounding: Optional[StrictStr] = "example_compounding"
forward_period: Optional[StrictStr] = "example_forward_period"
day_count: Optional[StrictStr] = "example_day_count"
built_curve_read_options_instance = BuiltCurveReadOptions(compounding=compounding, forward_period=forward_period, day_count=day_count)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

