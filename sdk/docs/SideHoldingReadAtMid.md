# SideHoldingReadAtMid

Market data a holding depends on that the bid or offer side of a valuation point read at its mid value, and why.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **str** | The side that read the mid value: Bid or Offer. | 
**instrument** | **str** | The holding&#39;s instrument, as its LUSID instrument id. | 
**units** | **float** | The units held. | 
**market_data** | **str** | The market data the side read at its mid value. | 
**reason** | **str** | Why the side read it at mid. UseMidPolicy: an instrument price the side&#39;s market rules did not find, taken from mid because the recipe&#39;s missing price policy for the side is UseMid. StackRuleOnMid: an instrument price found by a rule in the side&#39;s market rules that itself reads the mid field; stackRule says which. SpreadDerived: an instrument price derived from the mid price and a half spread (mid to one side) that a rule of quote type Spread in the side&#39;s market rules found; spread says how much. | 
**market_value** | **float** | The holding&#39;s market value on that side, in the fund&#39;s currency. Absent when the side did not value the holding. | [optional] 
**stack_rule** | **int** | The position, counted from one, of the rule in the side&#39;s market rules that read the mid field. Absent unless the reason is StackRuleOnMid. | [optional] 
**spread** | **float** | The half spread (mid to one side) the side&#39;s price was derived with, as a fraction of the mid price: 0.005 is 0.5%, taken off the mid price on the bid side and added to it on the offer side. Absent unless the reason is SpreadDerived. | [optional] 
## Example

```python
from lusid.models.side_holding_read_at_mid import SideHoldingReadAtMid
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

side: StrictStr = "example_side"
instrument: StrictStr = "example_instrument"
units: Union[StrictFloat, StrictInt] = # Replace with your value
market_data: StrictStr = "example_market_data"
reason: StrictStr = "example_reason"
market_value: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
stack_rule: Optional[StrictInt] = # Replace with your value
stack_rule: Optional[StrictInt] = None
spread: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
side_holding_read_at_mid_instance = SideHoldingReadAtMid(side=side, instrument=instrument, units=units, market_data=market_data, reason=reason, market_value=market_value, stack_rule=stack_rule, spread=spread)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

