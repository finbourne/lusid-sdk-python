# SideMarketDataReadAtMid

A curve, volatility surface or yield or rate quote that the bid or offer side of a valuation point read at its mid  value, listed once for the side.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **str** | The side that read the mid value: Bid or Offer. | 
**market_data** | **str** | The curve, volatility surface or yield or rate quote the side read at its mid value. | 
**reason** | **str** | Why the side read it at mid. CurveOrSurfaceNotInStack: a curve or volatility surface that no rule in the side&#39;s market rules matches. YieldOrRateQuoteNotInStack: a yield or rate quote that no rule in the side&#39;s market rules matches. | 
**holdings** | **int** | How many of the fund&#39;s holdings depend on it on that side. | 
## Example

```python
from lusid.models.side_market_data_read_at_mid import SideMarketDataReadAtMid
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

side: StrictStr = "example_side"
market_data: StrictStr = "example_market_data"
reason: StrictStr = "example_reason"
holdings: StrictInt = # Replace with your value
holdings: StrictInt = 42
side_market_data_read_at_mid_instance = SideMarketDataReadAtMid(side=side, market_data=market_data, reason=reason, holdings=holdings)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

