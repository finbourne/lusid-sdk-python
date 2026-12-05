# RecloseClosedPeriodRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**as_at_closed** | **datetime** | The new asAt closed datetime for the Closed Period. It must not be earlier than the current one, nor later than the latest asAt in LUSID. | 
**holdings_as_at_closed_override** | **datetime** | The new AsAtClosed Override to use for building holdings in the Closed Period. If not specified, holdings use the AsAtClosed. The cut-off holdings read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. | [optional] 
**valuation_as_at_closed_override** | **datetime** | The new AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, valuations use the AsAtClosed. The cut-off valuations read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. | [optional] 
**reason** | **str** | An optional reason for the re-close, stored on every version of every Closed Period it changes. | [optional] 
**preview** | **bool** | When true, returns the changes the re-close would make without making them. Defaults to false. | [optional] 
## Example

```python
from lusid.models.reclose_closed_period_request import RecloseClosedPeriodRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

as_at_closed: datetime = # Replace with your value
holdings_as_at_closed_override: Optional[datetime] = # Replace with your value
valuation_as_at_closed_override: Optional[datetime] = # Replace with your value
reason: Optional[StrictStr] = "example_reason"
preview: Optional[StrictBool] = # Replace with your value
preview:Optional[StrictBool] = None
reclose_closed_period_request_instance = RecloseClosedPeriodRequest(as_at_closed=as_at_closed, holdings_as_at_closed_override=holdings_as_at_closed_override, valuation_as_at_closed_override=valuation_as_at_closed_override, reason=reason, preview=preview)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

