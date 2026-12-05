# RunComplianceV3Request

A request for a Test run: the given V3 compliance rules evaluated against each of the given portfolios on its own,  valuing holdings with the supplied recipe, and each portfolio's result saved. A PreTrade run also includes each  portfolio's live order flow.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | [**List[ResourceId]**](ResourceId.md) |  | 
**portfolio_ids** | [**List[ResourceId]**](ResourceId.md) |  | 
**recipe_id** | [**ResourceId**](ResourceId.md) |  | 
**evaluation_effective_at** | **datetime** |  | [optional] 
**evaluation_as_at** | **datetime** |  | [optional] 
**schedule** | **str** | Available values: PreTrade, PostTrade. | 
**run_scope** | **str** |  | [optional] 
## Example

```python
from lusid.models.run_compliance_v3_request import RunComplianceV3Request
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

rule_ids: List[ResourceId] = # Replace with your value
portfolio_ids: List[ResourceId] = # Replace with your value
recipe_id: ResourceId = # Replace with your value
evaluation_effective_at: Optional[datetime] = # Replace with your value
evaluation_as_at: Optional[datetime] = # Replace with your value
schedule: StrictStr = "example_schedule"
run_scope: Optional[StrictStr] = "example_run_scope"
run_compliance_v3_request_instance = RunComplianceV3Request(rule_ids=rule_ids, portfolio_ids=portfolio_ids, recipe_id=recipe_id, evaluation_effective_at=evaluation_effective_at, evaluation_as_at=evaluation_as_at, schedule=schedule, run_scope=run_scope)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

