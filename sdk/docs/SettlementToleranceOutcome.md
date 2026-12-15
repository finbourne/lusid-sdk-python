# SettlementToleranceOutcome

How a settlement instruction compared with the settlement tolerance in force on its leg.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tolerance_difference** | **float** | The instruction&#39;s amount less the leg&#39;s open balance before it, in the leg&#39;s settlement currency. For a strategy-tagged transaction, the whole instruction less the whole open balance. | [optional] 
**direction** | **str** | &#39;Shortfall&#39; when less cash moved than was owed, &#39;Excess&#39; when more did. Empty when the difference is zero. Available values: Shortfall, Excess. | [optional] 
**reason** | **str** | &#39;WithinTolerance&#39; when the instruction closed the leg, exactly or within the tolerance, &#39;AboveTolerance&#39; when the difference is above the tolerance and the leg stays open, &#39;NotApplied&#39; when the instruction does not apply the tolerance, or &#39;ZeroTolerance&#39; when the tolerance in force allows no difference. A strategy&#39;s part of an instruction that matches the whole but not its own leg, by rounding, reads &#39;NotApplied&#39; or &#39;ZeroTolerance&#39;. Available values: WithinTolerance, AboveTolerance, NotApplied, ZeroTolerance. | [optional] 
**threshold_amount** | **float** | The largest difference the tolerance allows on the leg, in the leg&#39;s settlement currency. For a percentage, the percentage of the leg&#39;s full contractual amount. When both limits are set, the lower of the two. | [optional] 
**threshold_basis** | **str** | The limit that binds, which is the lower of the two when both are set: &#39;Absolute&#39; or &#39;Percentage&#39;. Available values: Absolute, Percentage. | [optional] 
## Example

```python
from lusid.models.settlement_tolerance_outcome import SettlementToleranceOutcome
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

tolerance_difference: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
direction: Optional[StrictStr] = "example_direction"
reason: Optional[StrictStr] = "example_reason"
threshold_amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
threshold_basis: Optional[StrictStr] = "example_threshold_basis"
settlement_tolerance_outcome_instance = SettlementToleranceOutcome(tolerance_difference=tolerance_difference, direction=direction, reason=reason, threshold_amount=threshold_amount, threshold_basis=threshold_basis)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

