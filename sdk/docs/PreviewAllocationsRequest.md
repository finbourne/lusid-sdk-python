# PreviewAllocationsRequest

The request body for the PreviewAllocations endpoint.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**block_id** | [**ResourceId**](ResourceId.md) |  | 
**quantity** | **float** | The quantity that would be placed, which has to be greater than zero. It is allocated as though a placement  of this quantity had been executed in full. | 
**portfolio_weights** | [**List[PortfolioWeight]**](PortfolioWeight.md) | The portfolio weights that decide the allocation split between Portfolios. Give them only for a Block that  has no Orders, and leave them out for a Block that has Orders, which is allocated to those Orders.  Weights are relative to each other and are not required to sum to 1 or 100. | [optional] 
## Example

```python
from lusid.models.preview_allocations_request import PreviewAllocationsRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

block_id: ResourceId = # Replace with your value
quantity: Union[StrictFloat, StrictInt] = # Replace with your value
portfolio_weights: Optional[List[PortfolioWeight]] = # Replace with your value
preview_allocations_request_instance = PreviewAllocationsRequest(block_id=block_id, quantity=quantity, portfolio_weights=portfolio_weights)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

