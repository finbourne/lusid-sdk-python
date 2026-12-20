# SettlementInstructionQuery

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**as_at** | **datetime** |  | [optional] 
**start_date** | **str** |  | [optional] 
**end_date** | **str** |  | [optional] 
**limit** | **int** |  | [optional] 
**page** | **str** |  | [optional] 
**filter** | **str** |  | [optional] 
**settlement_instruction_property_keys** | **List[str]** |  | [optional] 
**transaction_property_keys** | **List[str]** |  | [optional] 
**timeline_scope** | **str** |  | [optional] 
**timeline_code** | **str** |  | [optional] 
**closed_period_id** | **str** |  | [optional] 
**sort_by** | **List[str]** |  | [optional] 
## Example

```python
from lusid.models.settlement_instruction_query import SettlementInstructionQuery
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

as_at: Optional[datetime] = # Replace with your value
start_date: Optional[StrictStr] = "example_start_date"
end_date: Optional[StrictStr] = "example_end_date"
limit: Optional[StrictInt] = None
limit: Optional[StrictInt] = None
page: Optional[StrictStr] = "example_page"
filter: Optional[StrictStr] = "example_filter"
settlement_instruction_property_keys: Optional[List[StrictStr]] = # Replace with your value
transaction_property_keys: Optional[List[StrictStr]] = # Replace with your value
timeline_scope: Optional[StrictStr] = "example_timeline_scope"
timeline_code: Optional[StrictStr] = "example_timeline_code"
closed_period_id: Optional[StrictStr] = "example_closed_period_id"
sort_by: Optional[List[StrictStr]] = # Replace with your value
settlement_instruction_query_instance = SettlementInstructionQuery(as_at=as_at, start_date=start_date, end_date=end_date, limit=limit, page=page, filter=filter, settlement_instruction_property_keys=settlement_instruction_property_keys, transaction_property_keys=transaction_property_keys, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id, sort_by=sort_by)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

