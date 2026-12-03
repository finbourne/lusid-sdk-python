# SetHoldingsForNavTypesRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nav_types** | [**List[NavTypeHoldingsRequest]**](NavTypeHoldingsRequest.md) | The holdings to set, one entry per NAV type. Each entry names its NAV type and contains the target holdings and optional reconciliation and movement overrides for it. A NAV type may appear only once. | 
## Example

```python
from lusid.models.set_holdings_for_nav_types_request import SetHoldingsForNavTypesRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

nav_types: List[NavTypeHoldingsRequest] = # Replace with your value
set_holdings_for_nav_types_request_instance = SetHoldingsForNavTypesRequest(nav_types=nav_types)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

