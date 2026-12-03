# ComplianceRunV3PortfolioResultInfo

A saved V3 compliance run's result for one portfolio: the portfolio's outcome and the result of each rule  evaluated. It carries the run's type, schedule and evaluation datetimes so results can be searched without the run.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**run_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**run_type** | **str** | Available values: Standard, Test. | [optional] 
**schedule** | **str** | Available values: PreTrade, PostTrade. | [optional] 
**evaluation_effective_at** | **datetime** |  | [optional] 
**evaluation_as_at** | **datetime** |  | [optional] 
**instigated_at** | **datetime** |  | [optional] 
**outcome** | **str** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**error_reason** | **str** |  | [optional] 
**rule_results** | [**List[ComplianceRunV3PortfolioRuleResult]**](ComplianceRunV3PortfolioRuleResult.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_portfolio_result_info import ComplianceRunV3PortfolioResultInfo
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: Optional[ResourceId] = None
run_id: Optional[ResourceId] = # Replace with your value
portfolio_id: Optional[ResourceId] = # Replace with your value
run_type: Optional[StrictStr] = "example_run_type"
schedule: Optional[StrictStr] = "example_schedule"
evaluation_effective_at: Optional[datetime] = # Replace with your value
evaluation_as_at: Optional[datetime] = # Replace with your value
instigated_at: Optional[datetime] = # Replace with your value
outcome: Optional[StrictStr] = "example_outcome"
error_reason: Optional[StrictStr] = "example_error_reason"
rule_results: Optional[List[ComplianceRunV3PortfolioRuleResult]] = # Replace with your value
compliance_run_v3_portfolio_result_info_instance = ComplianceRunV3PortfolioResultInfo(id=id, run_id=run_id, portfolio_id=portfolio_id, run_type=run_type, schedule=schedule, evaluation_effective_at=evaluation_effective_at, evaluation_as_at=evaluation_as_at, instigated_at=instigated_at, outcome=outcome, error_reason=error_reason, rule_results=rule_results)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

