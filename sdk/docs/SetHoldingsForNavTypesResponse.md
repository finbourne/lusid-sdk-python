# SetHoldingsForNavTypesResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**successes** | [**Dict[str, AdjustHolding]**](AdjustHolding.md) | The NAV types for which holdings were successfully set, keyed by NAV type code. | [optional] 
**failed** | [**Dict[str, ErrorDetail]**](ErrorDetail.md) | The NAV types for which set holdings failed, keyed by NAV type code, with the reason for each failure. | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.set_holdings_for_nav_types_response import SetHoldingsForNavTypesResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

successes: Optional[Dict[str, AdjustHolding]] = # Replace with your value
failed: Optional[Dict[str, ErrorDetail]] = # Replace with your value
links: Optional[List[Link]] = None
set_holdings_for_nav_types_response_instance = SetHoldingsForNavTypesResponse(successes=successes, failed=failed, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

