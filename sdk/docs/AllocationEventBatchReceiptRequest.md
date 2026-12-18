# AllocationEventBatchReceiptRequest

The request used to record cash received from several investors against one booked capital call.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**receipts** | [**List[AllocationEventReceiptRequest]**](AllocationEventReceiptRequest.md) | The receipts to record, between 1 and 500. Each carries a reference, and each is from a different investor record. | 
## Example

```python
from lusid.models.allocation_event_batch_receipt_request import AllocationEventBatchReceiptRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

receipts: List[AllocationEventReceiptRequest] = # Replace with your value
allocation_event_batch_receipt_request_instance = AllocationEventBatchReceiptRequest(receipts=receipts)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

