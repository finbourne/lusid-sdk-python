# SideHoldingNotPriced

A holding that the bid or offer side of a valuation point could not price, and why.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **str** | The side that could not be priced for the holding: Bid or Offer. | 
**instrument** | **str** | The holding&#39;s instrument, as its LUSID instrument id. | 
**units** | **float** | The units held. | 
**rule_stack** | **str** | The recipe&#39;s market rules the side&#39;s price was looked for in: bidMarketRules or offerMarketRules. | 
**reason** | **str** | Why the side could not be priced for the holding, naming the market data that was missing. | 
## Example

```python
from lusid.models.side_holding_not_priced import SideHoldingNotPriced
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

side: StrictStr = "example_side"
instrument: StrictStr = "example_instrument"
units: Union[StrictFloat, StrictInt] = # Replace with your value
rule_stack: StrictStr = "example_rule_stack"
reason: StrictStr = "example_reason"
side_holding_not_priced_instance = SideHoldingNotPriced(side=side, instrument=instrument, units=units, rule_stack=rule_stack, reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

