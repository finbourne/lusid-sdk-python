# RecCapability

One operation that the calling user can try on a rec entity, with each of its two gates reported separately.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permitted_by_status** | **bool** | True if the state of the rec permits the operation. The state can change before the caller tries the operation. | 
**permitted_by_entitlement** | **bool** | True if the calling user holds the entitlement action for the operation. | 
## Example

```python
from lusid.models.rec_capability import RecCapability
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

permitted_by_status: StrictBool = # Replace with your value
permitted_by_status:StrictBool = True
permitted_by_entitlement: StrictBool = # Replace with your value
permitted_by_entitlement:StrictBool = True
rec_capability_instance = RecCapability(permitted_by_status=permitted_by_status, permitted_by_entitlement=permitted_by_entitlement)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

