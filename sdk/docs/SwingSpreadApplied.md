# SwingSpreadApplied

The stored spread applied to a share class's baseline price and the tier it came from.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bps** | **float** | The spread applied, in basis points. | 
**tier_matched** | [**SwingSpreadTierBounds**](SwingSpreadTierBounds.md) |  | 
**measure** | **float** | For a DilutionOfNav basis, the dilution of NAV the tier was matched on, as a percentage of the previous valuation point&#39;s NAV. Absent for the other bases, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav, and under an override that chose its tier. | [optional] 
## Example

```python
from lusid.models.swing_spread_applied import SwingSpreadApplied
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

bps: Union[StrictFloat, StrictInt] = # Replace with your value
tier_matched: SwingSpreadTierBounds = # Replace with your value
measure: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
swing_spread_applied_instance = SwingSpreadApplied(bps=bps, tier_matched=tier_matched, measure=measure)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

