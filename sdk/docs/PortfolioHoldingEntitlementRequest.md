# PortfolioHoldingEntitlementRequest

A holding entitlement to create or update, with the portfolio it belongs to.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**holding_entitlement** | [**HoldingEntitlementRequest**](HoldingEntitlementRequest.md) |  | 
## Example

```python
from lusid.models.portfolio_holding_entitlement_request import PortfolioHoldingEntitlementRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_id: ResourceId = # Replace with your value
holding_entitlement: HoldingEntitlementRequest = # Replace with your value
portfolio_holding_entitlement_request_instance = PortfolioHoldingEntitlementRequest(portfolio_id=portfolio_id, holding_entitlement=holding_entitlement)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

