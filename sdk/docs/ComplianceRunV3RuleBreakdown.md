# ComplianceRunV3RuleBreakdown

What one V3 compliance rule did for one portfolio in one run: every group it made with its figures and limits, every  item in each group and what it contributed, and every item it left out and why.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**rule_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**effective_at** | **datetime** |  | [optional] 
**as_at** | **datetime** |  | [optional] 
**schedule** | **str** | Available values: PreTrade, PostTrade. | [optional] 
**instigated_at** | **datetime** |  | [optional] 
**completed_at** | **datetime** |  | [optional] 
**subject** | **str** | Available values: Holdings, Orders. | [optional] 
**outcome** | **str** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**description** | **str** |  | [optional] 
**unit** | **str** | Available values: Absolute, Percentage. | [optional] 
**portfolio_denominator** | **float** |  | [optional] 
**denominator_property** | **str** |  | [optional] 
**denominator_description** | **str** |  | [optional] 
**missing_data** | **List[str]** |  | [optional] 
**affected_orders** | [**List[ResourceId]**](ResourceId.md) |  | [optional] 
**report_currency** | **str** |  | [optional] 
**groups** | [**List[ComplianceRunV3BreakdownGroup]**](ComplianceRunV3BreakdownGroup.md) |  | [optional] 
**advanced_filter_groups** | [**List[ComplianceRunV3BreakdownAdvancedFilterGroup]**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] 
**excluded_items** | [**List[ComplianceRunV3BreakdownExcludedItem]**](ComplianceRunV3BreakdownExcludedItem.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_rule_breakdown import ComplianceRunV3RuleBreakdown
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

run_id: Optional[ResourceId] = # Replace with your value
portfolio_id: Optional[ResourceId] = # Replace with your value
rule_id: Optional[ResourceId] = # Replace with your value
effective_at: Optional[datetime] = # Replace with your value
as_at: Optional[datetime] = # Replace with your value
schedule: Optional[StrictStr] = "example_schedule"
instigated_at: Optional[datetime] = # Replace with your value
completed_at: Optional[datetime] = # Replace with your value
subject: Optional[StrictStr] = "example_subject"
outcome: Optional[StrictStr] = "example_outcome"
description: Optional[StrictStr] = "example_description"
unit: Optional[StrictStr] = "example_unit"
portfolio_denominator: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
denominator_property: Optional[StrictStr] = "example_denominator_property"
denominator_description: Optional[StrictStr] = "example_denominator_description"
missing_data: Optional[List[StrictStr]] = # Replace with your value
affected_orders: Optional[List[ResourceId]] = # Replace with your value
report_currency: Optional[StrictStr] = "example_report_currency"
groups: Optional[List[ComplianceRunV3BreakdownGroup]] = None
advanced_filter_groups: Optional[List[ComplianceRunV3BreakdownAdvancedFilterGroup]] = # Replace with your value
excluded_items: Optional[List[ComplianceRunV3BreakdownExcludedItem]] = # Replace with your value
compliance_run_v3_rule_breakdown_instance = ComplianceRunV3RuleBreakdown(run_id=run_id, portfolio_id=portfolio_id, rule_id=rule_id, effective_at=effective_at, as_at=as_at, schedule=schedule, instigated_at=instigated_at, completed_at=completed_at, subject=subject, outcome=outcome, description=description, unit=unit, portfolio_denominator=portfolio_denominator, denominator_property=denominator_property, denominator_description=denominator_description, missing_data=missing_data, affected_orders=affected_orders, report_currency=report_currency, groups=groups, advanced_filter_groups=advanced_filter_groups, excluded_items=excluded_items)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

