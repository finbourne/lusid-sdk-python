# TaxTakeOnStatusResponse

How far the chargeable gains take-on of a Fund or company has got, with the sign-off in force and the history of sign-offs and reopenings.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**state** | **str** | How far the take-on has got: NotStarted when no take-on record is loaded on or before the take-on date, Loaded when records are loaded and a check fails, Reconciled when no check fails and at least one passes, SignedOff when it has been signed off and not reopened. Available values: NotStarted, Loaded, Reconciled, SignedOff. | [optional] 
**take_on_date** | **datetime** | The take-on date the status is for: the date that was signed off when the take-on is signed off, otherwise the effectiveAt of the request. | [optional] 
**as_at** | **datetime** | The asAt the status was read at. | [optional] 
**is_company** | **bool** | True when the Fund is a company, so the checks cover each of its member funds within the return. | [optional] 
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 
**sign_off** | [**TaxTakeOnSignOffDetails**](TaxTakeOnSignOffDetails.md) |  | [optional] 
**history** | [**List[TaxTakeOnHistoryEntry]**](TaxTakeOnHistoryEntry.md) | Every sign-off and reopening of the take-on, oldest first, followed by a LockWithoutSignOff entry when portfolios are locked while no sign-off is in force. | [optional] 
## Example

```python
from lusid.models.tax_take_on_status_response import TaxTakeOnStatusResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund_id: Optional[ResourceId] = # Replace with your value
state: Optional[StrictStr] = "example_state"
take_on_date: Optional[datetime] = # Replace with your value
as_at: Optional[datetime] = # Replace with your value
is_company: Optional[StrictBool] = # Replace with your value
is_company:Optional[StrictBool] = None
summary: Optional[TaxTakeOnCheckSummary] = None
sign_off: Optional[TaxTakeOnSignOffDetails] = # Replace with your value
history: Optional[List[TaxTakeOnHistoryEntry]] = # Replace with your value
tax_take_on_status_response_instance = TaxTakeOnStatusResponse(fund_id=fund_id, state=state, take_on_date=take_on_date, as_at=as_at, is_company=is_company, summary=summary, sign_off=sign_off, history=history)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

