# AllocationEventDefaulter

One line that defaulted on the call a Default names: what the request asked for and what moved to the defaulted state.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commitment_line_id** | **str** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | [optional] 
**amount** | **float** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] 
**investor_record_id** | **str** | The investor record that holds the line, as the call shared it. | [optional] 
**defaulted_amount** | **float** | What moved to the defaulted state on the call&#39;s receivables: still owed by the investor, but no longer counted as capital the fund expects. | [optional] 
## Example

```python
from lusid.models.allocation_event_defaulter import AllocationEventDefaulter
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

commitment_line_id: Optional[StrictStr] = "example_commitment_line_id"
amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
investor_record_id: Optional[StrictStr] = "example_investor_record_id"
defaulted_amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
allocation_event_defaulter_instance = AllocationEventDefaulter(commitment_line_id=commitment_line_id, amount=amount, investor_record_id=investor_record_id, defaulted_amount=defaulted_amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

