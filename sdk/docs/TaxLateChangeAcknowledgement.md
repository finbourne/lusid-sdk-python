# TaxLateChangeAcknowledgement

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impact_digest** | **str** | The digest of the late changes that were acknowledged. | 
**acknowledged_at** | **datetime** | The asAt the late changes were acknowledged at. | 
**user_id** | **str** | The user who acknowledged the late changes. | 
**reason** | **str** | The reason given for the acknowledgement. | [optional] 
## Example

```python
from lusid.models.tax_late_change_acknowledgement import TaxLateChangeAcknowledgement
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

impact_digest: StrictStr = "example_impact_digest"
acknowledged_at: datetime = # Replace with your value
user_id: StrictStr = "example_user_id"
reason: Optional[StrictStr] = "example_reason"
tax_late_change_acknowledgement_instance = TaxLateChangeAcknowledgement(impact_digest=impact_digest, acknowledged_at=acknowledged_at, user_id=user_id, reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

