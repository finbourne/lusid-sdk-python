# ComplianceBreachV3Response

A post-trade compliance breach as returned by the API: one episode of a V3 compliance rule breaching for one  portfolio and one group of the rule's grouping, from the instant it was first raised, with every run that has seen it, oldest first.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**rule_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**group** | **str** |  | [optional] 
**type** | **str** | Available values: Warning, Failure. | [optional] 
**breached_limit_levels** | **List[str]** |  | [optional] 
**status** | **str** | Available values: Open, Resolved, Closed. | [optional] 
**effective_at** | **datetime** |  | [optional] 
**as_at** | **datetime** |  | [optional] 
**runs** | [**List[ComplianceBreachV3RunResponse]**](ComplianceBreachV3RunResponse.md) |  | [optional] 
**closed_at** | **datetime** |  | [optional] 
**close_reason** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**workflow_task_definition_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**workflow_task_id** | **str** |  | [optional] 
**properties** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) |  | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_breach_v3_response import ComplianceBreachV3Response
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: Optional[ResourceId] = None
rule_id: Optional[ResourceId] = # Replace with your value
portfolio_id: Optional[ResourceId] = # Replace with your value
group: Optional[StrictStr] = "example_group"
type: Optional[StrictStr] = "example_type"
breached_limit_levels: Optional[List[StrictStr]] = # Replace with your value
status: Optional[StrictStr] = "example_status"
effective_at: Optional[datetime] = # Replace with your value
as_at: Optional[datetime] = # Replace with your value
runs: Optional[List[ComplianceBreachV3RunResponse]] = None
closed_at: Optional[datetime] = # Replace with your value
close_reason: Optional[StrictStr] = "example_close_reason"
description: Optional[StrictStr] = "example_description"
workflow_task_definition_id: Optional[ResourceId] = # Replace with your value
workflow_task_id: Optional[StrictStr] = "example_workflow_task_id"
properties: Optional[Dict[str, PerpetualProperty]] = None
version: Optional[Version] = None
links: Optional[List[Link]] = None
compliance_breach_v3_response_instance = ComplianceBreachV3Response(id=id, rule_id=rule_id, portfolio_id=portfolio_id, group=group, type=type, breached_limit_levels=breached_limit_levels, status=status, effective_at=effective_at, as_at=as_at, runs=runs, closed_at=closed_at, close_reason=close_reason, description=description, workflow_task_definition_id=workflow_task_definition_id, workflow_task_id=workflow_task_id, properties=properties, version=version, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

