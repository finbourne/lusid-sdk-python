# SecurityOfferConstituent

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new_instrument** | [**NewInstrument**](NewInstrument.md) |  | 
**units_ratio** | [**UnitsRatio**](UnitsRatio.md) |  | 
**settlement_date** | **datetime** |  | 
**min_piece_size** | **float** |  | [optional] 
**min_increment** | **float** |  | [optional] 
**cost_allocation_factor** | **float** | Optional. The share of the cost of the old holding that is carried to this constituent, from 0 to 1. Only supported on a BankruptcyEvent. Supply it on every security constituent of the election or on none. Without a cash constituent the factors must add up to 1 (within 0.000001). With a cash constituent the cash share of the cost is 1 minus the sum of the factors. Without it the cost is split by the units each constituent delivers. | [optional] 
## Example

```python
from lusid.models.security_offer_constituent import SecurityOfferConstituent
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

new_instrument: NewInstrument = # Replace with your value
units_ratio: UnitsRatio = # Replace with your value
settlement_date: datetime = # Replace with your value
min_piece_size: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
min_increment: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
cost_allocation_factor: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
security_offer_constituent_instance = SecurityOfferConstituent(new_instrument=new_instrument, units_ratio=units_ratio, settlement_date=settlement_date, min_piece_size=min_piece_size, min_increment=min_increment, cost_allocation_factor=cost_allocation_factor)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

