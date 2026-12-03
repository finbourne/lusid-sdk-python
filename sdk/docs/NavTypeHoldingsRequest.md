# NavTypeHoldingsRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nav_type_code** | **str** | The code of the NAV type whose holdings are set. When not provided the primary NAV type is used. | [optional] 
**holdings** | [**List[AdjustHoldingRequest]**](AdjustHoldingRequest.md) | The complete set of target holdings for the NAV type&#39;s derived portfolio. | 
**reconciliation_methods** | **List[str]** | Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward. | [optional] 
**override_movement_name** | **str** | Optional parameter to override movement name for the set holdings. | [optional] 
**override_offset_movement_name** | **str** | Optional parameter to create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl. | [optional] 
## Example

```python
from lusid.models.nav_type_holdings_request import NavTypeHoldingsRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

nav_type_code: Optional[StrictStr] = "example_nav_type_code"
holdings: List[AdjustHoldingRequest] = # Replace with your value
reconciliation_methods: Optional[List[StrictStr]] = # Replace with your value
override_movement_name: Optional[StrictStr] = "example_override_movement_name"
override_offset_movement_name: Optional[StrictStr] = "example_override_offset_movement_name"
nav_type_holdings_request_instance = NavTypeHoldingsRequest(nav_type_code=nav_type_code, holdings=holdings, reconciliation_methods=reconciliation_methods, override_movement_name=override_movement_name, override_offset_movement_name=override_offset_movement_name)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

