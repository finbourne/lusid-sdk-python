# AllocationMapResolveRequest

A dry run of an Allocation Map: the event to share, and the basis values to share it by.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_type** | **str** | The kind of allocation event to resolve: CapitalCall, Distribution, FeeExpense or ValuationMove. The map must define a basis for it. Available values: CapitalCall, Distribution, FeeExpense, ValuationMove, Commitment, Equalisation, RecallExpiry, Transfer, Default, DealFunding, PartnerReallocation. | 
**amount** | **float** | The amount of the event to share between the participants, in the event currency. | 
**currency** | **str** | The currency of the amount. | 
**basis_values** | [**List[AllocationMapBasisValue]**](AllocationMapBasisValue.md) | The basis value of investor records the map weights. Optional for a register-backed basis such as Committed or PaidIn, where the members&#39; registers are read when none are supplied. Supplied values override the register value of the investor records they name rather than defining who takes part: every other open line on the map&#39;s members still takes part at its register value, so to leave an investor record out, exclude it on the map. Required for a ValueWeighted or PropertyWeighted basis. Not needed for a FixedPercentage basis. | [optional] 
## Example

```python
from lusid.models.allocation_map_resolve_request import AllocationMapResolveRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

event_type: StrictStr = "example_event_type"
amount: Union[StrictFloat, StrictInt] = # Replace with your value
currency: StrictStr = "example_currency"
basis_values: Optional[List[AllocationMapBasisValue]] = # Replace with your value
allocation_map_resolve_request_instance = AllocationMapResolveRequest(event_type=event_type, amount=amount, currency=currency, basis_values=basis_values)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

