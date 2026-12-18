# ComplianceRuleV3ComputedFilterCheck

The limits a computed filter's measure is checked against: an optional upper limit, an optional lower limit, and the  unit both are expressed in.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **str** | Available values: Absolute, Percentage. | 
**upper** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**lower** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_rule_v3_computed_filter_check import ComplianceRuleV3ComputedFilterCheck
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

unit: StrictStr = "example_unit"
upper: Optional[ComplianceRuleV3CheckLimit] = None
lower: Optional[ComplianceRuleV3CheckLimit] = None
compliance_rule_v3_computed_filter_check_instance = ComplianceRuleV3ComputedFilterCheck(unit=unit, upper=upper, lower=lower)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

