# PartnerAllocationTableContentRequest

The request to replace the content of a partner allocation table: its declarations of completeness and its rows.  The table keeps its fund and its period.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**complete** | **bool** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [optional] 
**complete_buckets** | **List[str]** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [optional] 
**rows** | [**List[PartnerAllocationTableRow]**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | 
## Example

```python
from lusid.models.partner_allocation_table_content_request import PartnerAllocationTableContentRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

complete: Optional[StrictBool] = # Replace with your value
complete:Optional[StrictBool] = None
complete_buckets: Optional[List[StrictStr]] = # Replace with your value
rows: List[PartnerAllocationTableRow] = # Replace with your value
partner_allocation_table_content_request_instance = PartnerAllocationTableContentRequest(complete=complete, complete_buckets=complete_buckets, rows=rows)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

