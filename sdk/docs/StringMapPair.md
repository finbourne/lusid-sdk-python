# StringMapPair

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_value** | **str** | The value to map from. Must be unique within the list (case-sensitive). May be an empty string. | 
**target_value** | **str** | The value the sourceValue maps to. May be an empty string. | 
## Example

```python
from lusid.models.string_map_pair import StringMapPair
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

source_value: StrictStr = "example_source_value"
target_value: StrictStr = "example_target_value"
string_map_pair_instance = StringMapPair(source_value=source_value, target_value=target_value)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

