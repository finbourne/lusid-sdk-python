# ComplianceRuleV3CheckBound

A single bound of a check: at most one failure limit (hard or soft) and at most one warning limit (hard or soft),  and at least one limit. Breaching a failure limit fails the group and breaching only a warning limit warns it.  Hard and soft do not change the outcome: they tag the breach.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hard_failure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**soft_failure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**hard_warning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**soft_warning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_rule_v3_check_bound import ComplianceRuleV3CheckBound
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

hard_failure: Optional[ComplianceRuleV3CheckLimit] = # Replace with your value
soft_failure: Optional[ComplianceRuleV3CheckLimit] = # Replace with your value
hard_warning: Optional[ComplianceRuleV3CheckLimit] = # Replace with your value
soft_warning: Optional[ComplianceRuleV3CheckLimit] = # Replace with your value
compliance_rule_v3_check_bound_instance = ComplianceRuleV3CheckBound(hard_failure=hard_failure, soft_failure=soft_failure, hard_warning=hard_warning, soft_warning=soft_warning)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

