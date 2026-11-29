# FeeHoldingContribution

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lusid_instrument_id** | **str** | The LUSID instrument identifier of the holding. | 
**sub_holding_key** | **str** | The holding&#39;s sub-holding keys as comma-separated key&#x3D;value pairs, or null when it has none. | [optional] 
**measure** | **str** | The measure read from the holding, MarketValue or NotionalExposure, prefixed with &#39;Previous.&#39; when read at the previous valuation point. | 
**amount** | **float** | What the holding contributed to the calculation base, in the fund currency. For a share class fee this is the class&#39;s capital-ratio share of the holding&#39;s value. | [optional] 
## Example

```python
from lusid.models.fee_holding_contribution import FeeHoldingContribution
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

lusid_instrument_id: StrictStr = "example_lusid_instrument_id"
sub_holding_key: Optional[StrictStr] = "example_sub_holding_key"
measure: StrictStr = "example_measure"
amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
fee_holding_contribution_instance = FeeHoldingContribution(lusid_instrument_id=lusid_instrument_id, sub_holding_key=sub_holding_key, measure=measure, amount=amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

