# PricingMethodologyOverrideTier

The stored spread tier a fund manager chose to swing a valuation point's dealing price by.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier_index** | **int** | The tier&#39;s position, counted from zero, among the outflow tiers for a Bid decision or the inflow tiers for an Offer decision, on the pricing methodology in force at the valuation point. | 
**lower_bound_exclusive** | **float** | The tier&#39;s lower bound when the decision was taken. | 
**upper_bound_inclusive** | **float** | The tier&#39;s upper bound when the decision was taken. Absent for an unbounded tier. | [optional] 
**bps** | **float** | The tier&#39;s spread when the decision was taken, in basis points. | 
## Example

```python
from lusid.models.pricing_methodology_override_tier import PricingMethodologyOverrideTier
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

tier_index: StrictInt = # Replace with your value
tier_index: StrictInt = 42
lower_bound_exclusive: Union[StrictFloat, StrictInt] = # Replace with your value
upper_bound_inclusive: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
bps: Union[StrictFloat, StrictInt] = # Replace with your value
pricing_methodology_override_tier_instance = PricingMethodologyOverrideTier(tier_index=tier_index, lower_bound_exclusive=lower_bound_exclusive, upper_bound_inclusive=upper_bound_inclusive, bps=bps)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

