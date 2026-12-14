# AllocationEventDealReset

What an Equalisation event moved of one commitment line's paid-in in one deal, or at fund level, so that after the close the line holds its paid-in share there.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investor_record_id** | **str** | The investor record that holds the line. | [optional] 
**commitment_line_id** | **str** | The commitment line whose paid-in moved. | [optional] 
**origin_member_short_code** | **str** | The deal the paid-in moved in. Absent means fund level: paid-in that no call named a deal for. | [optional] 
**amount** | **float** | What the line gained in the deal or at fund level, in the event currency; negative where it gave up. | [optional] 
**unrounded_share** | **float** | What the line holds in the deal or at fund level after the close, before rounding to the currency&#39;s minor unit. Later events that weight on paid-in for a deal use this figure. | [optional] 
## Example

```python
from lusid.models.allocation_event_deal_reset import AllocationEventDealReset
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

investor_record_id: Optional[StrictStr] = "example_investor_record_id"
commitment_line_id: Optional[StrictStr] = "example_commitment_line_id"
origin_member_short_code: Optional[StrictStr] = "example_origin_member_short_code"
amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
unrounded_share: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
allocation_event_deal_reset_instance = AllocationEventDealReset(investor_record_id=investor_record_id, commitment_line_id=commitment_line_id, origin_member_short_code=origin_member_short_code, amount=amount, unrounded_share=unrounded_share)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

