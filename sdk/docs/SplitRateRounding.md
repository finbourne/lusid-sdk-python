# SplitRateRounding

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**precision** | **int** |  | 
**rounding_type** | **str** | Available values: None, Down, Up, Nearest. | 
## Example

```python
from lusid.models.split_rate_rounding import SplitRateRounding
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

precision: StrictInt
precision: StrictInt = 42
rounding_type: StrictStr = "example_rounding_type"
split_rate_rounding_instance = SplitRateRounding(precision=precision, rounding_type=rounding_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

