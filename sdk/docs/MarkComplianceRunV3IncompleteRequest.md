# MarkComplianceRunV3IncompleteRequest

Marks a stalled V3 compliance run Incomplete.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** |  | 
## Example

```python
from lusid.models.mark_compliance_run_v3_incomplete_request import MarkComplianceRunV3IncompleteRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

reason: StrictStr = "example_reason"
mark_compliance_run_v3_incomplete_request_instance = MarkComplianceRunV3IncompleteRequest(reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

