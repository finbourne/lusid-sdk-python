# ApplicableHoldingEntitlement

What a holding entitlement booked in a portfolio, or why it booked nothing.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holding_entitlement_id** | **str** |  | 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**holding_entitlement_portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**holding_id** | **int** |  | 
**instrument_scope** | **str** |  | 
**lusid_instrument_id** | **str** |  | 
**ex_date** | **datetime** |  | 
**status** | **str** |  | 
**transactions** | [**List[Transaction]**](Transaction.md) |  | [optional] 
**diagnostics** | [**List[TransactionDiagnostics]**](TransactionDiagnostics.md) |  | [optional] 
## Example

```python
from lusid.models.applicable_holding_entitlement import ApplicableHoldingEntitlement
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

holding_entitlement_id: StrictStr = "example_holding_entitlement_id"
portfolio_id: ResourceId = # Replace with your value
holding_entitlement_portfolio_id: ResourceId = # Replace with your value
holding_id: StrictInt = # Replace with your value
instrument_scope: StrictStr = "example_instrument_scope"
lusid_instrument_id: StrictStr = "example_lusid_instrument_id"
ex_date: datetime = # Replace with your value
status: StrictStr = "example_status"
transactions: Optional[List[Transaction]] = None
diagnostics: Optional[List[TransactionDiagnostics]] = None
applicable_holding_entitlement_instance = ApplicableHoldingEntitlement(holding_entitlement_id=holding_entitlement_id, portfolio_id=portfolio_id, holding_entitlement_portfolio_id=holding_entitlement_portfolio_id, holding_id=holding_id, instrument_scope=instrument_scope, lusid_instrument_id=lusid_instrument_id, ex_date=ex_date, status=status, transactions=transactions, diagnostics=diagnostics)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

