# PartnerAllocationTableSummary

A partner allocation table as a list of a fund's tables gives it: everything of the stored table but its rows,  with how many rows it has. The rows are read by getting the table.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | 
**fund_id** | [**ResourceId**](ResourceId.md) |  | 
**period_start** | **datetime** | The start of the period the amounts belong to, exclusive. A date: midnight UTC. | 
**period_end** | **datetime** | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. | 
**complete** | **bool** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | 
**complete_buckets** | **List[str]** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | 
**row_count** | **int** | How many rows the table has. Get the table to read them. | 
**status** | **str** | Where the table is in its life. Available values: Draft, Computed, Booked, Reversed. A table is a Draft when it is created and when its content is replaced, and Computed once a dry run of it has passed. | 
**version** | **int** | Counts the contents the table has held: 1 when it is created, and one more each time its content is replaced. A change of status alone leaves it as it is. | 
**as_at** | **datetime** | The asAt datetime at which the table reads this way. | 
## Example

```python
from lusid.models.partner_allocation_table_summary import PartnerAllocationTableSummary
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: ResourceId
fund_id: ResourceId = # Replace with your value
period_start: datetime = # Replace with your value
period_end: datetime = # Replace with your value
complete: StrictBool = # Replace with your value
complete:StrictBool = True
complete_buckets: List[StrictStr] = # Replace with your value
row_count: StrictInt = # Replace with your value
row_count: StrictInt = 42
status: StrictStr = "example_status"
version: StrictInt = # Replace with your value
version: StrictInt = 42
as_at: datetime = # Replace with your value
partner_allocation_table_summary_instance = PartnerAllocationTableSummary(id=id, fund_id=fund_id, period_start=period_start, period_end=period_end, complete=complete, complete_buckets=complete_buckets, row_count=row_count, status=status, version=version, as_at=as_at)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

