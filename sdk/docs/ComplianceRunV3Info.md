# ComplianceRunV3Info

A saved V3 compliance run: what it was asked to evaluate, where it is in its lifecycle, and the outcome of each  portfolio whose result has been saved.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**run_type** | **str** | Available values: Standard, Test. | [optional] 
**schedule** | **str** | Available values: PreTrade, PostTrade. | [optional] 
**portfolio_ids** | [**List[ResourceId]**](ResourceId.md) |  | [optional] 
**rule_ids** | [**List[ResourceId]**](ResourceId.md) |  | [optional] 
**rule_group_ids** | [**List[ResourceId]**](ResourceId.md) |  | [optional] 
**evaluation_effective_at** | **datetime** |  | [optional] 
**evaluation_as_at** | **datetime** |  | [optional] 
**default_recipe_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**instigated_at** | **datetime** |  | [optional] 
**instigated_by** | **str** |  | [optional] 
**completed_at** | **datetime** |  | [optional] 
**status** | **str** | Available values: Pending, Running, Completed, Errored, Incomplete. | [optional] 
**status_reason** | **str** |  | [optional] 
**portfolio_outcomes** | [**List[ComplianceRunV3PortfolioOutcome]**](ComplianceRunV3PortfolioOutcome.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_info import ComplianceRunV3Info
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: Optional[ResourceId] = None
run_type: Optional[StrictStr] = "example_run_type"
schedule: Optional[StrictStr] = "example_schedule"
portfolio_ids: Optional[List[ResourceId]] = # Replace with your value
rule_ids: Optional[List[ResourceId]] = # Replace with your value
rule_group_ids: Optional[List[ResourceId]] = # Replace with your value
evaluation_effective_at: Optional[datetime] = # Replace with your value
evaluation_as_at: Optional[datetime] = # Replace with your value
default_recipe_id: Optional[ResourceId] = # Replace with your value
instigated_at: Optional[datetime] = # Replace with your value
instigated_by: Optional[StrictStr] = "example_instigated_by"
completed_at: Optional[datetime] = # Replace with your value
status: Optional[StrictStr] = "example_status"
status_reason: Optional[StrictStr] = "example_status_reason"
portfolio_outcomes: Optional[List[ComplianceRunV3PortfolioOutcome]] = # Replace with your value
compliance_run_v3_info_instance = ComplianceRunV3Info(id=id, run_type=run_type, schedule=schedule, portfolio_ids=portfolio_ids, rule_ids=rule_ids, rule_group_ids=rule_group_ids, evaluation_effective_at=evaluation_effective_at, evaluation_as_at=evaluation_as_at, default_recipe_id=default_recipe_id, instigated_at=instigated_at, instigated_by=instigated_by, completed_at=completed_at, status=status, status_reason=status_reason, portfolio_outcomes=portfolio_outcomes)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

