# PartnerAllocationTableRequest

The request to supply a partner allocation table for a partnership fund: the amounts of one period's profit and  loss that each investor record takes exactly, bucket by bucket.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The code of the table. Together with the scope of the fund this uniquely identifies the table. | 
**period_start** | **datetime** | The start of the period the amounts belong to, exclusive. A date: midnight UTC. | 
**period_end** | **datetime** | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. | 
**complete** | **bool** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [optional] 
**complete_buckets** | **List[str]** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [optional] 
**rows** | [**List[PartnerAllocationTableRow]**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | 
## Example

```python
from lusid.models.partner_allocation_table_request import PartnerAllocationTableRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

code: StrictStr = "example_code"
period_start: datetime = # Replace with your value
period_end: datetime = # Replace with your value
complete: Optional[StrictBool] = # Replace with your value
complete:Optional[StrictBool] = None
complete_buckets: Optional[List[StrictStr]] = # Replace with your value
rows: List[PartnerAllocationTableRow] = # Replace with your value
partner_allocation_table_request_instance = PartnerAllocationTableRequest(code=code, period_start=period_start, period_end=period_end, complete=complete, complete_buckets=complete_buckets, rows=rows)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

