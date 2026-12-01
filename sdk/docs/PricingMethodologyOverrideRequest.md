# PricingMethodologyOverrideRequest

A fund manager's choice of basis for a valuation point's dealing price, in place of the pricing methodology's  decision. The spread still comes from the methodology.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**decision** | **str** | The basis the dealing price is published on: Mid, Bid or Offer. Under a Stored spread source the spread for Bid or Offer is the stored tier the override chooses or, for an approval, the tier the engine&#39;s proposal to that side matched, whatever the net cashflow is afterwards. Under a Market spread source Bid or Offer reads that side&#39;s price including notional dealing costs, which every active NAV type&#39;s valuation recipe must publish. Available values: Mid, Bid, Offer. | 
**reason** | **str** | Defaults to null. Why the fund manager overrode the methodology&#39;s decision. Required unless the swing policy approves manually and the decision approves the engine&#39;s proposal, which needs no reason; one given with an approval is kept. | [optional] 
**tier_index** | **int** | Defaults to null. The position, counted from zero, of the stored spread tier to swing by, for a Bid or Offer decision under a Stored spread source: among the methodology&#39;s outflow tiers for Bid and its inflow tiers for Offer, whatever the net cashflow. Null approves the engine&#39;s proposal to that side and records the tier it matched, so it is refused unless the engine proposes a swing to it, including when the proposal was withheld. Must be null for a Mid decision and under a Market spread source. | [optional] 
## Example

```python
from lusid.models.pricing_methodology_override_request import PricingMethodologyOverrideRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

decision: StrictStr = "example_decision"
reason: Optional[StrictStr] = "example_reason"
tier_index: Optional[StrictInt] = # Replace with your value
tier_index: Optional[StrictInt] = None
pricing_methodology_override_request_instance = PricingMethodologyOverrideRequest(decision=decision, reason=reason, tier_index=tier_index)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

