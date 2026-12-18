# ComplianceRuleV3CheckLimit

A limit the measured value must not pass: its value, whether a value landing exactly on it satisfies it, and an  optional property to read the value from.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **float** |  | 
**inclusive** | **bool** |  | 
**var_property** | **str** |  | [optional] 
## Example

```python
from lusid.models.compliance_rule_v3_check_limit import ComplianceRuleV3CheckLimit
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

value: Union[StrictFloat, StrictInt]
inclusive: StrictBool
inclusive:StrictBool = True
var_property: Optional[StrictStr] = "example_var_property"
compliance_rule_v3_check_limit_instance = ComplianceRuleV3CheckLimit(value=value, inclusive=inclusive, var_property=var_property)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

