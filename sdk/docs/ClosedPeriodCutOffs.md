# ClosedPeriodCutOffs

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**as_at_closed** | **datetime** | The asAt closed datetime for the Closed Period | [optional] 
**holdings_as_at_closed_override** | **datetime** | The optional AsAtClosed Override to use for building holdings in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] 
**valuation_as_at_closed_override** | **datetime** | The optional AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] 
## Example

```python
from lusid.models.closed_period_cut_offs import ClosedPeriodCutOffs
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

as_at_closed: Optional[datetime] = # Replace with your value
holdings_as_at_closed_override: Optional[datetime] = # Replace with your value
valuation_as_at_closed_override: Optional[datetime] = # Replace with your value
closed_period_cut_offs_instance = ClosedPeriodCutOffs(as_at_closed=as_at_closed, holdings_as_at_closed_override=holdings_as_at_closed_override, valuation_as_at_closed_override=valuation_as_at_closed_override)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

