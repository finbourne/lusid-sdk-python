# ComplianceRunV3PortfolioRuleResult

One rule's result within a saved portfolio result.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**error_reason** | **str** |  | [optional] 
**successful_group_count** | **int** |  | [optional] 
**description** | **str** |  | [optional] 
**group_results** | [**List[ComplianceRunV3PortfolioGroupResult]**](ComplianceRunV3PortfolioGroupResult.md) |  | [optional] 
**attached_directly** | **bool** |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_portfolio_rule_result import ComplianceRunV3PortfolioRuleResult
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

rule_id: Optional[ResourceId] = # Replace with your value
error_reason: Optional[StrictStr] = "example_error_reason"
successful_group_count: Optional[StrictInt] = # Replace with your value
successful_group_count: Optional[StrictInt] = None
description: Optional[StrictStr] = "example_description"
group_results: Optional[List[ComplianceRunV3PortfolioGroupResult]] = # Replace with your value
attached_directly: Optional[StrictBool] = # Replace with your value
attached_directly:Optional[StrictBool] = None
compliance_run_v3_portfolio_rule_result_instance = ComplianceRunV3PortfolioRuleResult(rule_id=rule_id, error_reason=error_reason, successful_group_count=successful_group_count, description=description, group_results=group_results, attached_directly=attached_directly)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

