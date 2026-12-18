# ComplianceRunV3PortfolioGroupResult

One group of a rule that did not succeed within a saved portfolio result.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_key** | **str** |  | [optional] 
**outcome** | **str** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**description** | **str** |  | [optional] 
**order_ids** | [**List[ResourceId]**](ResourceId.md) |  | [optional] 
**missing_data** | [**List[ComplianceRunV3MissingDataItem]**](ComplianceRunV3MissingDataItem.md) |  | [optional] 
**missing_data_count** | **int** |  | [optional] 
**breached_limit_levels** | **List[str]** |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_portfolio_group_result import ComplianceRunV3PortfolioGroupResult
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

group_key: Optional[StrictStr] = "example_group_key"
outcome: Optional[StrictStr] = "example_outcome"
description: Optional[StrictStr] = "example_description"
order_ids: Optional[List[ResourceId]] = # Replace with your value
missing_data: Optional[List[ComplianceRunV3MissingDataItem]] = # Replace with your value
missing_data_count: Optional[StrictInt] = # Replace with your value
missing_data_count: Optional[StrictInt] = None
breached_limit_levels: Optional[List[StrictStr]] = # Replace with your value
compliance_run_v3_portfolio_group_result_instance = ComplianceRunV3PortfolioGroupResult(group_key=group_key, outcome=outcome, description=description, order_ids=order_ids, missing_data=missing_data, missing_data_count=missing_data_count, breached_limit_levels=breached_limit_levels)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

