# TaxTakeOnHistoryEntry

One entry in the history of a chargeable gains take-on: a sign-off, a reopening, or a sign-off withdrawn as it was made.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** | SignOff, Reopen, Void for a sign-off that was withdrawn as it was made because the take-on records changed underneath it, or LockWithoutSignOff. A LockWithoutSignOff entry is always the last one and is not a recorded step: it reports that portfolios are locked while no sign-off is in force, as a sign-off or a reopening that failed part way leaves them. Sign the take-on off again to complete it, or reopen it to release them. | [optional] 
**by** | **str** | The identifier of the user who took the action. Absent on a LockWithoutSignOff entry. | [optional] 
**at** | **datetime** | The datetime the action was taken. On a LockWithoutSignOff entry, the asAt the status was read at. | [optional] 
**take_on_date** | **datetime** | The take-on date the action applied to. On a LockWithoutSignOff entry, the date the portfolios are locked up to. | [optional] 
**reconciliation_as_at** | **datetime** | The asAt of the reconciliation that was signed off. Absent on a reopening. | [optional] 
**reason** | **str** | The reason given for a reopening. On a LockWithoutSignOff entry, the portfolios that are locked and what to do. Absent on a sign-off. | [optional] 
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 
## Example

```python
from lusid.models.tax_take_on_history_entry import TaxTakeOnHistoryEntry
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

action: Optional[StrictStr] = "example_action"
by: Optional[StrictStr] = "example_by"
at: Optional[datetime] = # Replace with your value
take_on_date: Optional[datetime] = # Replace with your value
reconciliation_as_at: Optional[datetime] = # Replace with your value
reason: Optional[StrictStr] = "example_reason"
summary: Optional[TaxTakeOnCheckSummary] = None
tax_take_on_history_entry_instance = TaxTakeOnHistoryEntry(action=action, by=by, at=at, take_on_date=take_on_date, reconciliation_as_at=reconciliation_as_at, reason=reason, summary=summary)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

